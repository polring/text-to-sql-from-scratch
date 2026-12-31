# Python–C 계약: 두 저장소의 계산을 CI로 맞추기

[← 프로젝트 소개](../README.md)

## 문제

모델은 PyTorch로 학습하지만, 사용자 PC에서는 Python 없이 C 엔진으로 실행합니다. 가중치와 토크나이저는 GGUF 파일 하나로 전달됩니다.

그런데 **계산 규칙은 파일에 담기지 않습니다.** RoPE가 어떤 차원끼리 짝을 짓는지, BPE가 문자열을 어떻게 자르는지 같은 규칙은 Python과 C에 각각 구현되어 있습니다. 한쪽만 바뀌면 파일은 정상적으로 열리는데 SQL만 틀리게 나옵니다.

기존에는 테스트가 Python과 C를 함께 실행해 결과를 비교했습니다. 이 방식은 두 코드가 한 저장소에 있어야 하고, C 엔진만 고칠 때도 PyTorch가 필요했습니다.

## 해결

두 저장소가 공유하는 것을 **GGUF 파일과 계약**으로 한정했습니다. 계약은 세 가지로 이루어집니다.

| 구성 | 역할 |
|---|---|
| 문서 (`CONTRACT.md`) | 텐서 이름과 shape, 정규화 순서, RoPE, BPE, 입력 형식, 디코딩 규칙 |
| 버전 (`CONTRACT_VERSION`) | 규칙이 바뀌면 올림. C 엔진은 지원하지 않는 버전을 거부 |
| fixture | 작은 무작위 모델과 Python이 계산한 기대값 |

```mermaid
flowchart LR
    M["fixture 모델<br/>+ 기대값"]
    M --> P["학습 저장소 CI<br/>Python으로 다시 계산해 비교"]
    M --> C["엔진 저장소 CI<br/>C로 계산해 비교"]
```

양쪽 CI가 **같은 기대값**을 각자 확인하므로, 서로의 코드를 실행하지 않고도 어긋남을 찾을 수 있었습니다. (현재 상태는 [남은 과제](#배운-점과-남은-과제) 참고)

### 버전을 올리지 않은 실수도 잡기

버전 번호는 사람이 올려야 해서 잊기 쉽습니다. 그래서 학습 저장소의 테스트가 커밋된 fixture 모델로 기대값을 매번 다시 계산합니다. 계산이 바뀌었는데 버전이 그대로면 실패하고, 해야 할 일을 메시지로 알려 줍니다.

모델 크기나 어휘처럼 **값만 바뀌는 경우에는 버전을 올리지 않습니다.** 이 정보는 GGUF 메타데이터로 전달되기 때문입니다. 덕분에 1단계에서 2단계 모델로 바꿀 때 계약 버전은 그대로 2였습니다.

### 비교 기준

- 토큰 ID와 생성된 바이트는 **정확히 일치**
- logits는 `atol = rtol = 2e-5` 이내

부동소수점 연산 순서가 달라 logits까지 완전히 같을 수는 없습니다. 대신 사용자에게 보이는 결과인 토큰과 문자열에는 오차를 허용하지 않았습니다.

### 릴리스 자동화

`stage<N>-contract<V>` 태그를 push하면 GitHub Actions가 다음을 차례로 실행하도록 했습니다.

1. 태그와 코드의 계약 버전이 같은지 확인
2. 체크포인트를 GGUF로 변환
3. **C 엔진으로 실제 SQL을 생성해 확인**
4. 모델, DB, SHA-256 체크섬을 GitHub Release에 업로드

## 검증

저장소를 분리하기 전에 테스트 자체가 제 역할을 하는지 확인했습니다.

- 일부러 틀리게 만든 기대값 3개를 C 테스트가 모두 검출
- RoPE 계산을 바꾸자 버전 누락 방지 테스트가 실패

기존 Python 테스트는 C 엔진 저장소에서 Python 없이 실행되도록 옮겼습니다. 원래 테스트의 대부분은 [@Kimseongmmine](https://github.com/Kimseongmmine)이 작성했습니다.

- 손상된 GGUF, 잘못된 토크나이저 배치 등을 확인하는 C 테스트 39개
- 토큰 배치가 다른 경우까지 담은 fixture 4세트

## 배운 점과 남은 과제

**잘된 점:** C 엔진 저장소의 CI가 Python 없이 독립적으로 실행됐고, 엔진 담당자가 PyTorch 환경 없이 작업할 수 있게 됐습니다.

**남은 과제:** 이후 앱 저장소가 GUI 중심으로 개편되면서 `sql-cli` 실행 파일, `CONTRACT.md`, C fixture 테스트가 main에서 제거됐습니다. 릴리스 워크플로의 3번 과정은 아직 이전 `sql-cli`를 호출하므로 새 구조에 맞게 고쳐야 합니다. 계약을 바꾸는 규칙은 정했지만, **상대 저장소의 구조 변경을 감지하는 장치**까지는 만들지 못했습니다.

## 관련 코드

- [PR #36: C 엔진 저장소 분리](https://github.com/polring/capstone-design-1/pull/36)
- [계약 문서](https://github.com/polring/capstone-sql-cli/blob/2cf1ad1/CONTRACT.md) (개편 전 시점)
- [버전 누락 방지 테스트](https://github.com/polring/capstone-design-1/blob/main/tests/test_contract_fixtures.py)
- [fixture 생성기](https://github.com/polring/capstone-design-1/blob/main/src/export_fixtures.py)
- [C 오류 경로 테스트](https://github.com/polring/capstone-sql-cli/blob/2cf1ad1/tests/error_test.c) (개편 전 시점)
- [릴리스 워크플로](https://github.com/polring/capstone-design-1/blob/main/.github/workflows/release.yml)

GGUF exporter와 C 추론 엔진의 첫 버전은 [@Kimseongmmine](https://github.com/Kimseongmmine)이 구현했습니다([PR #18](https://github.com/polring/capstone-design-1/pull/18)). 저는 그 위에 계약, 검증, 배포 과정을 만들었습니다.
