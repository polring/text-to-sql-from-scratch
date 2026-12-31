# BIO 앞모델: 문장 생성을 토큰 라벨링으로 바꾸기

[← 프로젝트 소개](../README.md)

## 배경

4단계에서는 Text-to-SQL을 두 모델로 나눴습니다. 앞모델은 질문 속 표현을 실제 테이블과 열에 연결하고, 뒷모델은 SQL 구조를 만듭니다. 저는 앞모델과 학습 데이터 생성을 맡았습니다.

처음 만든 앞모델은 질문을 받아 태그가 들어간 문장 전체를 생성했습니다.

```text
입력  show me the membership level of each buyer.
출력  show me the {customers.membership, string} of each <customers>.
```

## 문제

생성 데이터를 분석해 보니, 태그 부분만 실제 단어로 바꾸면 원래 질문과 똑같아지는 경우가 **14,049건 중 13,963건(99.4%)** 이었습니다.

앞모델에 필요한 일은 "어느 구간이 어떤 태그인가"를 고르는 것인데, 출력의 대부분을 질문을 베껴 쓰는 데 쓰고 있었던 것입니다. 문장을 생성하는 방식이라 단어를 빠뜨리거나 지어낼 여지도 있었습니다.

## 해결

질문의 토큰마다 라벨을 하나씩 붙이는 문제로 바꿨습니다.

| 라벨 | BIO | 의미 |
|---|---|---|
| `KEEP` | O | 태그가 아닌 토큰 |
| `<customers>` 등 | B | 태그 구간의 첫 토큰 |
| `CONTINUE` | I | 같은 구간이 이어지는 토큰 |

```text
show  me    the   membership                      level     of    each  buyer        .
KEEP  KEEP  KEEP  {customers.membership, string}  CONTINUE  KEEP  KEEP  <customers>  KEEP
```

<sub>이해하기 쉽게 단어 단위로 적었습니다. 실제로는 BPE 토큰 단위이고 공백도 토큰입니다.</sub>

### 설계에서 고민한 점

**디코더로 어떻게 라벨을 붙일까?** 앞모델은 뒷모델의 디코더를 재사용합니다. 디코더의 각 토큰은 앞쪽만 볼 수 있어서, 질문을 한 번만 넣으면 뒤에 나오는 단어를 참고하지 못합니다. 그래서 `BOS + 질문 + SEP + 질문`으로 두 번 넣고 두 번째 질문에서 라벨을 읽었습니다. 모델 구조를 바꾸지 않고도 모든 라벨이 질문 전체를 참고합니다.

**데이터 형식은 그대로 두기.** 토크나이저를 다시 학습하면 토큰 경계가 달라지므로 라벨을 파일에 저장하지 않았습니다. 기존 데이터의 태그 문장에서 학습할 때 라벨을 계산합니다. 다른 팀원의 데이터 생성 코드와 뒷모델은 바꿀 필요가 없었습니다.

**잘못된 출력 막기.** `KEEP` 바로 뒤에는 `CONTINUE`가 나오지 못하게 제한했습니다. 값의 번호(`#1`, `#2`)는 모델이 맞히지 않고 등장 순서에 따라 규칙으로 붙입니다.

## 결과

| | 문장 생성 | BIO 라벨링 |
|---|---|---|
| 추론 | 토큰을 하나씩 반복 생성 | 순전파 한 번 |
| 평균 출력 토큰 | 119.7개 | 80.3개 |
| 출력 길이 | 모델이 결정 | 항상 질문과 같음 |
| 질문 단어 누락·추가 | 가능 | 구조적으로 불가능 |

- **변환 검증:** 4만 3천 쌍에서 만든 질문 **300,421건 전부** 라벨로 바꿨다가 원래 태그 문장으로 정확히 복원됐습니다.
- **출력 종류:** 값 번호를 규칙으로 처리해 라벨이 82종에서 52종으로 줄었습니다.
- **통합:** 팀의 [데스크톱 앱](https://github.com/polring/capstone-sql-cli)이 이 방식을 이중 모델에 적용했습니다.

<details>
<summary>변환 검증 재현 방법</summary>

`capstone-sql-mapper`의 커밋 `236e1dc`에서 실행합니다. 생성 코드가 다른 커밋에서는 건수가 달라질 수 있습니다.

```bash
mkdir -p out
python back.py generate --count 43000 --seed 42 --sql-types data/v2/sql_types.json --output out/pairs.json
python -m src.data_generation.schema_mapping.generate --input out/pairs.json --output out/schema_mapping.json
python -m src.data_generation.natural_questions.generate --input out/schema_mapping.json --output out/natural_questions.json
python -m src.front.bio --data out/natural_questions.json
```

평균 토큰 수는 이 데이터에 학습시킨 어휘 2,048개 토크나이저로 계산한 값입니다.

</details>

## 한계

- **정확도 비교가 남아 있습니다.** 위 결과는 표현 방식이 데이터를 손실 없이 담는다는 뜻이지, 모델의 정답률이 아닙니다. 같은 테스트셋으로 두 방식의 정답률을 비교해야 합니다.
- **입력은 길어졌습니다.** 질문을 두 번 넣으므로 질문이 N토큰이면 문맥이 2N + 2토큰 필요합니다.
- **질문에 없는 태그는 표현할 수 없습니다.** `cheapest`처럼 한 단어가 열과 정렬을 함께 뜻하는 경우가 그렇습니다.

## 관련 코드

BIO 코드는 `feat/#16-bio-labels` 브랜치에 있으며 아직 `main`에 병합되지 않았습니다.

- [이슈 #16: 문제 분석과 제안](https://github.com/polring/capstone-sql-mapper/issues/16)
- [라벨 변환과 왕복 검증](https://github.com/polring/capstone-sql-mapper/blob/236e1dc/src/front/bio.py)
- [라벨 추론](https://github.com/polring/capstone-sql-mapper/blob/236e1dc/src/front/predict.py)
- [PR #8: 질문 생성과 첫 앞모델](https://github.com/polring/capstone-sql-mapper/pull/8)
