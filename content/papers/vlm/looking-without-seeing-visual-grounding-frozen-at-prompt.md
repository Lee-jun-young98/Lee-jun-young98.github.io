---
title: "Looking Without Seeing: Visual Grounding Is Frozen at the Prompt in Vision-Language Models"
date: 2026-12-14
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "AAAI 2027 (arXiv 저자 표기, 공식 프로시딩 확인 필요)"
authors: "Mahyar Ghazanfari, Milad Heidari Sorkhehdizaj, Peng Wei"
paper: "https://arxiv.org/abs/2612.18988"
code: "https://github.com/Mahyar-GH79/looking-without-seeing"
project: ""
thumbnail: "/papers/assets/vlm/looking-without-seeing-visual-grounding-frozen-at-prompt/phase-resolved-grounding.svg"
---

# 한 줄 요약

선택지형 VQA에서는 이미지가 주는 정확도 이득의 **87%가 프롬프트를 읽는 동안 이미 질문 토큰에 고정**되지만, 설명 생성에서는 디코딩 중 이미지 접근을 끊으면 환각이 크게 늘어난다는 인과 분석이다.

# 논문 정보

- 제목: Looking Without Seeing: Visual Grounding Is Frozen at the Prompt in Vision-Language Models
- 저자: Mahyar Ghazanfari, Milad Heidari Sorkhehdizaj, Peng Wei
- 발표: AAAI 2027 accepted라는 저자 표기가 있으나 공식 프로시딩은 확인 필요, arXiv:2612.18988v1 (2026-12-11)
- 링크: [arXiv](https://arxiv.org/abs/2612.18988) · [HTML](https://arxiv.org/html/2612.18988v1) · [PDF](https://arxiv.org/pdf/2612.18988)
- 코드/프로젝트: [Mahyar-GH79/looking-without-seeing](https://github.com/Mahyar-GH79/looking-without-seeing) (MIT)
- 키워드: phase-resolved attention knockout, prompt-time grounding, generation blinding, causal tracing, KV-cache eviction, visual hallucination

# 핵심 아이디어

VLM이 답을 생성할 때 이미지 토큰을 계속 attend한다는 사실만으로는 그 읽기가 **새로운 시각 증거**를 공급한다고 결론 내릴 수 없다. 이 논문은 이미지→텍스트 attention을 시점별로 차단해 두 역할을 분리한다.

1. **Prompt-blind**: 질문 토큰부터 이미지 key를 보지 못하게 해 프롬프트 단계의 시각 통합을 제거한다.
2. **Generation-blind**: 이미지와 질문은 정상 인코딩하되 생성 토큰만 이미지 key를 보지 못하게 한다. 디코딩 관점에서는 프롬프트 직후 이미지 KV를 캐시에서 제거하는 것과 같다.
3. **대조군**: 다른 이미지의 KV로 교체, value zeroing, 평균 value, 강도를 맞춘 무작위 프롬프트 텍스트 knockout으로 단순 attention 재정규화와 일반적 교란 효과를 분리한다.
4. **상태 추적**: 중간 깊이의 질문 토큰 hidden state를 blind 상태로 덮거나 다른 이미지에서 이식해 시각 정보가 어디에 저장되는지 확인한다.

핵심은 “생성 중 이미지를 읽지 않는다”가 아니라, **선택형 답변에 필요한 시각 정보가 이미 질문 토큰 상태로 옮겨져 생성 중의 추가 읽기가 대부분 중복**이라는 것이다.

# VLM 관점에서 중요한 이유

- 생성 단계 attention을 곧바로 grounding의 증거로 해석하면 안 된다는 인과적 반례를 제시한다. attention은 실제로 읽히지만, 선택형 VQA에서 그 내용은 프롬프트 상태에 이미 저장된 경우가 많다.
- visual-token pruning과 KV-cache 압축은 “어느 토큰을 남길까”뿐 아니라 **언제 이미지 KV를 버려도 되는가**라는 시간축 설계 문제가 된다.
- multiple-choice 정확도와 caption hallucination이 같은 intervention에 정반대로 반응한다. 따라서 VQA에서 안전한 압축 정책을 서술 생성에 그대로 적용할 수 없다.
- CoT가 길어져도 답의 lock-in 깊이가 크게 이동하지 않아, 생성된 설명을 실제 시각 근거 갱신 과정으로 간주하기 어렵다는 근거를 보탠다.

# Method

프롬프트 길이를 \(P\), 이미지 토큰 위치를 \(\mathcal{I}\)라 하면 모든 layer/head에서 다음 mask를 softmax 전에 적용한다.

$$
\tilde{s}_{q,k}=\begin{cases}
-\infty & q\in\mathcal{Q},\; k\in\mathcal{I}\\
s_{q,k} & \text{otherwise.}
\end{cases}
$$

- Generation-blind는 \(\mathcal{Q}=\{q:q>P\}\)로 생성 query만 이미지 key를 차단한다.
- Prompt-blind는 \(\mathcal{Q}=\{q:q>\max\mathcal{I}\}\)로 이미지 뒤의 모든 텍스트 query를 차단한다.
- Base·generation-blind·prompt-blind는 teacher forcing 없이 각각 free-running하므로, 같은 문항에서 답이 어떻게 flip하는지 직접 비교할 수 있다.

Core 비교는 Qwen2.5-VL, InternVL3, LLaVA-OneVision, Idefics2, Gemma3 계열의 8개 2B–12B 모델과 MMStar·MathVista·MMMU에서 수행한다. 14B·32B 모델을 추가 scale check에 쓰며, mechanism/caption 분석은 정렬된 6개 모델을 사용한다. 모든 주 실험은 greedy decoding이라 intervention 간 비교가 결정적이다.

# 핵심 그림

![이미지와 질문 프롬프트를 정상 인코딩한 뒤 생성 단계만 이미지 KV를 제거하는 조건, 질문 단계부터 이미지 접근을 막는 조건, 중간 질문 상태를 교란하는 인과 추적을 비교한 실험 파이프라인](/papers/assets/vlm/looking-without-seeing-visual-grounding-frozen-at-prompt/phase-resolved-grounding.svg)

> 그림 1 재구성. Phase-resolved attention knockout과 causal tracing 흐름. 원문 [Figure 1](https://arxiv.org/html/2612.18988v1#S3.F1), Equation 1, Sections 3–4를 바탕으로 직접 재구성했다.

구조 그림을 선택한 이유는 이 논문의 기여가 새 VLM backbone보다 **동일한 모델에서 시각 정보 흐름을 어느 시점에 끊는가**에 있기 때문이다. 왼쪽의 image tokens와 question tokens는 prompt 단계에서 정상 결합되고, 가운데 두 갈래가 prompt-blind와 generation-blind를 분리한다. Generation-blind에서는 질문 토큰에 옮겨진 시각 상태를 유지한 채 이미지 KV만 제거하므로, 출력 변화가 생성 중 추가 시각 읽기의 기여를 나타낸다. 아래 causal tracing은 중간 깊이 질문 상태를 교란·이식해 이 정보가 이미지 토큰 자체가 아니라 질문 토큰의 residual stream에 자리 잡는지 검사한다.

# Experiments / Results

## 주요 실험 결과

원문 Table 1의 8개 소형 모델 pooled row다. 차이는 base 정확도에 대한 percentage-point 변화이며, 같은 benchmark 안에서만 비교했다.

| 벤치마크 / 정확도 (%, ↑) | Base | 생성 단계 차단 | 프롬프트 단계 차단 | 두 차단 비용의 격차 | 출처 |
| --- | ---: | ---: | ---: | ---: | --- |
| MMStar | 52.1 | -2.9%p | -25.0%p | 22.1%p | Table 1 |
| MathVista | 62.6 | -3.3%p | -16.1%p | 12.8%p | Table 1 |
| MMMU | 46.9 | -0.3%p | -9.5%p | 9.2%p | Table 1 |

생성 중 이미지 접근을 끊었을 때 정확도 손실은 각 benchmark에서 prompt 단계 차단의 **11.6%, 20.5%, 3.2%**에 불과하다. paired population 24,410개를 사용한 Table S2에서는 이미지 정확도 이득의 87% (95% bootstrap CI 84–91%)가 prompt-only 조건에 남는다.

답 flip을 분해하면 순정확도보다 강한 대비가 보인다.

| 차단 시점 (3개 benchmark pooled) | 답 flip률 | Break:Fix | 방향성 | 틀린 답이 정답으로 이동 | permutation chance | 출처 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 생성 단계 | 34% | 54:46 | +0.05 | 48% | 33% | Table 2 |
| 프롬프트 단계 | 61% | 73:27 | +0.32 | 37% | 32% | Table 2 |

Generation-blind는 답의 34%를 바꾸지만 decisive flip의 fix가 46%라 break와 거의 균형이다. 반면 prompt-blind는 break가 73%다. 즉 생성 중 image read는 출력에 영향을 주지만, 그 영향이 새로운 정답 증거와 같은 방향으로 안정적으로 작동하지 않는다.

출력 형식이 더 많은 시각 세부를 요구하면 중복성은 빠르게 줄어든다.

| A-OKVQA 동일 이미지/질문, prompt에 남은 이미지 이득 (%) | 2–3B | 7–8B | 14B | 32B | 출처 |
| --- | ---: | ---: | ---: | ---: | --- |
| 객관식 직접 답변 | 100 | 100 | 101 | 101 | Table 3 |
| 선택지 없는 직접 답변 | 45 | 83 | 95 | 85 | Table 3 |
| 한 문장 캡션 | 4 | 58 | 89 | 64 | Table 3 |
| 상세 설명 | 20 | 36 | 32 | 55 | Table 3 |

캡셔닝에서는 양상이 반대다. LLaVA-OneVision-7B의 CIDEr는 정상 1.51에서 생성 시작 즉시 차단할 때 0.50으로 **1.01 감소(66.9%)**하고, hallucinated-object caption 비율은 7.8%에서 56.6%로 **48.8%p 증가(7.3배)**한다. 여섯 모델 전체에서 object hallucination은 1.3–8.6배 늘었다.

효율 관점에서는 MMStar에서 이미지 토큰이 decode-time KV cache의 평균 69%를 차지한다. 프롬프트 뒤 이미지 KV를 제거하면 평균 69%를 비우면서 정확도 비용은 2.1%p였다(Table S26). 다만 이는 선택형 VQA 조건의 결과이며 캡셔닝으로 일반화하면 안 된다.

# Limitations / Discussion

- 평가 범위는 multiple-choice, A-OKVQA short answer, 한 문장/상세 caption이다. multi-image, video, yes/no, 반복적인 재관찰이 필요한 질의는 검증하지 않았다.
- 모든 모델이 image-before-question이며 시각 feature를 prompt에서만 주입한다. 디코딩 중 vision feature를 재주입하는 구조나 reinforcement-tuned reasoning model에는 결론이 달라질 수 있다.
- 모든 intervention은 greedy decoding을 사용한다. sampling에서 시각 접근 제거가 분포의 다양성과 안정성에 미치는 영향은 별도 확인이 필요하다.
- mechanism·caption·uncertainty 분석은 주로 두 LM family의 2B–8B 여섯 모델에 의존하고, 14B·32B 언어모델은 4-bit NF4 양자화다.
- 저자들은 실제 pruning·compression·attention amplification 방법을 직접 평가하지 않았다. 이 논문은 그 방법들이 개입하는 read channel의 정보성을 측정한다.
- AAAI 2027 채택은 arXiv comments의 저자 표기이며, 이번 조사에서는 AAAI 공식 프로시딩 항목을 확인하지 못했다.

# 내가 이해한 핵심

이 논문은 “이미지를 계속 본다”와 “계속해서 새 시각 증거를 얻는다”를 분리한다. 선택형 VQA에서 question tokens는 프롬프트를 처리하면서 이미 충분한 시각 요약을 품고 있고, autoregressive generation은 그 상태에서 답을 펼친다. 생성 중 이미지 attention을 없애도 많은 답이 바뀌는 것은 사실이지만, 바뀐 방향이 정답과 오답 사이에서 거의 대칭이라는 점이 중요하다. 따라서 attention 양이나 token survival만으로 grounding quality를 판단하기보다, **phase별 causal intervention과 per-example flip 방향**을 함께 봐야 한다.

실용적으로는 task-adaptive KV 정책이 자연스럽다. 선택지형·짧은 답변은 prompt 직후 image KV eviction 후보가 될 수 있지만, description으로 넘어가면 생성 길이에 따라 image KV를 유지하거나 다시 불러야 한다. “VQA 평균 정확도” 하나로 압축 정책을 정하면 가장 시각적인 출력인 캡션에서 큰 환각 비용을 숨길 수 있다.

# 다음에 연결해서 읽을 논문

- [FastV: An Efficient Vision Encoder for Vision Language Models](https://arxiv.org/abs/2403.06764) — layer 방향의 visual-token redundancy와 이번 논문의 generation-phase redundancy를 비교할 수 있다.
- [DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models](https://arxiv.org/abs/2309.03883) — logit-lens 기반 answer lock-in과 decoding-time intervention의 연결점이 있다.
- [Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922) — generation-time visual signal을 증폭해 환각을 줄이는 계열이 왜 captioning에는 유효하고 객관식에는 제한적일 수 있는지 대조하기 좋다.
