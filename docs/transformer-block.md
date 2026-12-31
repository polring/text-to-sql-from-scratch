# Transformer 블록 구현: 테스트가 놓친 RoPE 누락

[← 프로젝트 소개](../README.md)

## 맡은 부분

모델의 본체인 디코더 블록을 PyTorch로 구현했습니다. 배포된 3단계 모델은 이 블록을 8층 쌓은 것으로, **전체 파라미터 1,573만 개 중 약 90%** 가 여기에 있습니다.

```mermaid
flowchart LR
    X["입력"] --> N1["RMSNorm"] --> A["Causal<br/>Self-Attention"] --> P1(("+"))
    X --> P1
    P1 --> N2["RMSNorm"] --> F["SwiGLU FFN"] --> P2(("+"))
    P1 --> P2
    P2 --> Y["출력"]
    R["RoPE<br/>위치 정보"] -.-> A
```

| 구성 | 하는 일 |
|---|---|
| RMSNorm | 벡터의 크기를 일정하게 맞춤. 평균을 빼지 않아 LayerNorm보다 계산이 단순함 |
| Causal Self-Attention | 각 토큰이 자신과 앞쪽 토큰만 참고하게 함 |
| SwiGLU FFN | 두 갈래로 계산한 값을 곱해, 통과시킬 정보를 조절함 |
| 디코더 블록 | 정규화를 먼저 하고(Pre-Norm), 결과를 입력에 더함 |

Attention의 Q·K·V 분할, 헤드 분리, RoPE 적용 순서는 직접 작성했고, 마지막 내적 계산에는 PyTorch의 `scaled_dot_product_attention`을 사용했습니다. RoPE 함수는 [@issildh](https://github.com/issildh)가 구현했습니다.

## 문제: 테스트는 통과했지만 위치 정보가 빠져 있었다

디코더 블록은 RoPE 값(`freqs_cis`)을 인자로 받아 놓고, 어텐션에는 넘기지 않았습니다.

```diff
  def forward(self, x, freqs_cis=None):
-     x = x + self.attn(self.attn_norm(x))
+     x = x + self.attn(self.attn_norm(x), freqs_cis=freqs_cis)
```

어텐션은 이 값이 없으면 RoPE를 건너뛰도록 되어 있어서 **오류가 나지 않았습니다.** 그대로 합쳤다면 모델은 토큰의 위치 정보를 받지 못한 채 학습됐을 것입니다.

테스트도 이 실수를 잡지 못했습니다. 디코더 블록 테스트가 RoPE 값 없이 블록을 호출하고 있었기 때문입니다. 코드 리뷰에서 [@issildh](https://github.com/issildh)가 누락과 테스트의 빈틈을 함께 찾아 주었습니다.

## 해결

병합하기 전에 `freqs_cis`를 어텐션에 전달하도록 고치고, 통합 테스트도 RoPE 값을 넣어 순전파와 역전파를 확인하도록 바꿨습니다.

| 테스트 | 확인하는 것 |
|---|---|
| RMSNorm | 출력의 RMS가 1인지, 입력이 모두 0일 때 NaN이 나오지 않는지 |
| Causal Attention | 뒤쪽 토큰을 바꿔도 앞쪽 출력이 그대로인지 |
| 디코더 블록 | 길이 1·16·128을 처리하는지, 모든 파라미터에 기울기가 전달되는지 |

## 돌아보며

**고친 테스트에도 빈틈이 남아 있었습니다.** 통합 테스트는 RoPE 값을 넣기는 하지만 출력의 크기와 기울기만 확인합니다. 같은 누락이 다시 생겨도 이 테스트는 통과합니다. 다음 확인이 있어야 했습니다.

```python
# RoPE를 넣은 결과와 넣지 않은 결과는 달라야 한다
assert not torch.allclose(block(x, freqs_cis), block(x))
```

모양이 맞는지만 보는 테스트로는 계산이 맞는지 알 수 없습니다. 이후 만든 [Python–C 계약](python-c-contract.md)에서는 모델의 출력값을 저장된 기대값과 직접 비교하게 했습니다.

## 관련 코드

- [PR #14: 구현과 리뷰](https://github.com/polring/capstone-design-1/pull/14)
- [Transformer 블록](https://github.com/polring/capstone-design-1/blob/main/src/models/transformer.py)
- [테스트](https://github.com/polring/capstone-design-1/blob/main/tests/models/test_transformer.py)
