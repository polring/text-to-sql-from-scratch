# Text-to-SQL from Scratch

영어 질문을 SQLite SQL로 바꾸는 언어 모델입니다. **사전학습 가중치 없이** 토크나이저, Transformer, 학습 루프, C 추론 엔진을 직접 구현했고, 외부 LLM API 없이 PC에서 실행됩니다.

> **4인 팀 캡스톤 프로젝트** · 2026.09 ~ 2026.12
> 저는 팀장으로 참여해 Transformer 핵심 블록, Python–C 연동 검증, 4단계 앞모델과 학습 데이터를 맡았습니다.
> 이 저장소는 프로젝트를 제 관점에서 정리한 문서이며, 코드는 아래 [저장소 3개](#저장소)에 있습니다.

![질문을 입력하면 SQL을 생성하고 DB 조회 결과를 보여 주는 데스크톱 앱 시연](assets/demo.gif)

<sub>2.5배속. 앞부분은 단일 모델, 뒷부분은 앞·뒤 이중 모델입니다.</sub>

## 핵심 결과

팀 전체의 성과입니다. 수치는 생성한 SQL이 정답과 정확히 일치한 비율(Exact Match, EM)입니다.

| 문제 | 시도 | 결과 |
|---|---|---|
| 처음 보는 고객 이름을 SQL에 옮기지 못함 | 학습 중 40% 확률로 이름 교체 | **0.3% → 88.1%** |
| 학습에 없던 고급 SQL 구조 조합에 약함 | 모델 확대 (5.8M → 15.7M) | **86.9% → 97.1%** (1,000문항) |
| 같은 뜻의 낯선 표현에 약함 | 재학습 없이 입력 전처리 추가 | **52.1% → 76.1%** (991문항, 개발용 평가셋) |

근거: [1단계 보고서](https://github.com/polring/capstone-design-1/blob/main/docs/text-to-sql-stage1-report.md) · [3단계 보고서](https://github.com/polring/capstone-design-1/blob/main/docs/text-to-sql-stage3-report.md)

## 내가 한 일

### 1. 부족한 데이터를 만들고, 그 점수를 검증하기

직접 만든 데이터는 표현이 단조로워지기 쉽고, 평가 점수도 실제보다 높게 나올 수 있습니다. 앞모델용 질문 생성기로 **약 10만 건을 30만 건으로** 늘리고, 비슷한 질문이 학습과 평가에 함께 들어가지 않도록 **원본 SQL 단위로 데이터를 나눴습니다.**

→ [자세히: 데이터 다양성과 성능 검증](docs/synthetic-data.md)

### 2. Python과 C의 계산 결과를 CI로 맞추기

학습은 PyTorch, 추론은 C로 하기 때문에 한쪽의 계산 규칙이 바뀌면 오류 없이 틀린 SQL이 나올 수 있었습니다. 두 저장소가 공유할 규칙을 **GGUF 계약 문서, 버전, 기대값 fixture**로 고정하고, 어긋나면 양쪽 CI가 실패하게 했습니다. 이후 앱이 GUI 중심으로 개편되면서 C 쪽 fixture 테스트는 제거됐고, 지금은 학습 저장소의 검증만 남아 있습니다.

→ [자세히: Python–C 계약](docs/python-c-contract.md)

### 3. 앞모델을 문장 생성에서 토큰 라벨링으로 바꾸기

질문 속 표현을 DB 스키마에 연결하는 앞모델이 출력의 대부분을 질문 베끼기에 쓰고 있었습니다. 이를 **토큰별 BIO 라벨링**으로 다시 정의했고, 학습 데이터 **300,421건 모두** 라벨로 바꿨다가 원래 문장으로 복원되는 것을 확인했습니다.

→ [자세히: BIO 앞모델](docs/front-model-bio.md)

### 4. Transformer 블록 구현하기

RMSNorm, Causal Self-Attention, SwiGLU FFN과 이를 합친 디코더 블록을 구현했습니다. 제 테스트가 놓친 **위치 정보(RoPE) 누락**을 팀원 @issildh가 코드 리뷰에서 찾아 주었고, 병합 전에 구현과 테스트를 고쳤습니다.

→ [자세히: Transformer 블록](docs/transformer-block.md)

### 5. 그 밖의 작업

- **데이터 관리:** 4만 3천 쌍 데이터셋 설정, 생성 단계 간 정합성 검증 ([PR #14](https://github.com/polring/capstone-sql-mapper/pull/14))
- **협업 환경:** 협업 규칙과 PR 템플릿 작성, pytest CI 구성 ([PR #27](https://github.com/polring/capstone-design-1/pull/27))

### 팀원이 맡은 주요 작업

| 팀원 | 주요 작업 |
|---|---|
| [@jkh0515](https://github.com/jkh0515) | 데이터 파이프라인, BPE 토크나이저, 모델 조립·학습·평가, 1~3단계 배포 모델, 4단계 스키마 매핑 데이터 |
| [@issildh](https://github.com/issildh) | 임베딩·RoPE, SQL 후처리기, 4단계 질문·SQL 쌍 생성, 뒷모델, 데스크톱 앱 |
| [@Kimseongmmine](https://github.com/Kimseongmmine) | GGUF exporter와 C 추론 엔진의 첫 구현, Python 매퍼(PR 진행 중) |

## 구조

```mermaid
flowchart LR
    subgraph PY["학습 · Python / PyTorch"]
        D["데이터 생성"] --> T["모델 학습"] --> E["GGUF 내보내기"]
    end
    subgraph APP["실행 · C11 / C#"]
        C["C 추론 엔진"] --> G["데스크톱 앱"]
        DB[("SQLite")] <--> G
    end
    E -->|"가중치 + 토크나이저"| C
    K["GGUF 계약<br/>문서 · 버전 · fixture"] -.->|검증| E
    K -.->|"검증 (저장소 분리 당시)"| C
```

SQL 범위를 네 단계로 넓혔습니다.

| 단계 | 처리 범위 | 모델 |
|---|---|---|
| 1 | 단일 조건 조회 | 5.0M |
| 2 | AND/OR, IN, BETWEEN, LIKE, ORDER BY, LIMIT | 15M |
| 3 | 날짜, 집계, GROUP BY, HAVING, 서브쿼리 | **15.7M** (8층, 384차원) |
| 4 | 스키마 연결과 SQL 생성을 두 모델로 분리 | 앞 6.2M + 뒤 17.3M |

3단계까지는 모델 하나가 스키마 연결과 SQL 문법을 함께 배웁니다. 4단계에서는 DB가 바뀌어도 뒷모델을 재사용하는 것을 목표로 역할을 나눴습니다.

```text
질문      Show the names of products where the category is kitchen.
앞모델    Show the {items.item_name} of <items> where the <items.category> is [#1].
매퍼      Show the {TABLE1.COL1} of <TABLE1> where the <TABLE1.COL2> is [#1].
뒷모델    SELECT {TABLE1.COL1} FROM <TABLE1> WHERE <TABLE1.COL2> = '[#1]'
후처리기  SELECT item_name FROM items WHERE category = 'kitchen'
```

<sub>태그 표기는 줄였습니다. 실제 태그에는 타입이 함께 들어갑니다.</sub>

## 한계

- **서브쿼리와 약어:** 사람 말투를 반영한 평가에서 전처리 후에도 서브쿼리는 42.9%, 기호·약어 질문은 50.5%에 그쳤습니다.
- **4단계 효과 미검증:** 전체 과정이 동작하는 것은 확인했지만, 3단계와 같은 질문으로 최종 SQL 정답률을 비교하지 못했습니다.
- **새 DB 미검증:** 고객·상품·주문 테이블로 된 DB 하나에서만 평가했습니다. JOIN은 지원하지 않습니다.

다시 한다면 4단계를 시작하기 전에 두 구조에 공통으로 쓸 **최종 SQL 평가셋**부터 만들겠습니다.

## 저장소

| 저장소 | 내용 | 내가 한 일 |
|---|---|---|
| [capstone-design-1](https://github.com/polring/capstone-design-1) | 데이터, 모델 학습·평가 (1~3단계) | Transformer 블록, GGUF 계약, CI·릴리스 |
| [capstone-sql-mapper](https://github.com/polring/capstone-sql-mapper) | 앞·뒤 모델 학습 (4단계) | 질문 데이터 생성, 앞모델 |
| [capstone-sql-cli](https://github.com/polring/capstone-sql-cli) | C 추론 엔진, 데스크톱 앱 | 저장소 분리, 계약 fixture, 오류 경로 테스트의 C 이식, 초기 CI |

직접 실행하려면 [학습 저장소의 안내](https://github.com/polring/capstone-design-1#readme)를 참고하세요. 학습된 모델이 포함되어 있어 CPU에서도 바로 실행할 수 있습니다.

**기술 스택:** Python, PyTorch, C11, C# / .NET 10, Uno Platform, SQLite, GGUF, GitHub Actions
