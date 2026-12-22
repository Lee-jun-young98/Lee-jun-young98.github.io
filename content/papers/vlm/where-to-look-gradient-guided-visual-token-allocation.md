---
title: "Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models"
date: 2026-12-22
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요 (arXiv:2612.35462)"
authors: "Roy Abel, Shimon Ullman"
paper: "https://arxiv.org/abs/2612.35462"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/where-to-look-gradient-guided-visual-token-allocation/gradient-guided-allocation-pipeline.svg"
---

# 한 줄 요약

고정된 visual-token 예산에서 답변에 쓰지 않을 1024-token 보조 시야의 gradient로 한 곳을 고른 뒤, 저해상도 전체 이미지와 고해상도 crop에 예산을 반씩 배분하면 uniform resize나 같은 시야의 attention보다 작은 시각 단서를 더 잘 찾는다는 연구다.

# 논문 정보

- 제목: Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models
- 저자: Roy Abel, Shimon Ullman (Weizmann Institute of Science)
- 발표: arXiv:2612.35462v1, 2026-12-21 제출; venue 확인 필요
- 링크: [arXiv](https://arxiv.org/abs/2612.35462), [HTML](https://arxiv.org/html/2612.35462), [PDF](https://arxiv.org/pdf/2612.35462)
- 코드/프로젝트: 원문과 arXiv 메타데이터에서 공식 공개 링크를 확인하지 못함
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: visual token allocation, high-resolution VLM, gradient localization, test-time foveation, token budget, Qwen-VL

# 핵심 아이디어

고해상도 이미지의 세부 정보를 보려면 visual token을 늘리는 대신 **어디를 다시 인코딩할지** 정할 수 있다. 이 논문은 답변이 사용할 최대 예산을 (T)로 고정하고, (T/2) token의 전체 이미지와 (T/2) token의 정사각형 crop만 최종 답변에 넣는다. crop 위치는 더 촘촘한 1024-token 보조 시야에서 구하지만, 이 보조 시야 자체는 위치를 정한 뒤 폐기한다.

위치 점수의 핵심은 모델이 현재 가장 선호하는 선택지의 log-odds $J$다. language model 입력의 visual embedding $e$마다 $\left|e \cdot \partial J/\partial e\right|$를 계산하고, 원본 이미지 좌표로 올린 뒤 합이 가장 큰 정사각형을 선택한다. 이 gradient는 정답을 보증하거나 모델을 설명하려는 것이 아니라, 제한된 고해상도 예산을 배치하는 localizer다. 다음 token entropy $H$의 gradient norm $\|\partial H/\partial e\|$도 대조군으로 시험했으며 V\*에서는 choice log-odds와 통계적으로 구분되지 않았다.

# VLM 관점에서 중요한 이유

이 논문은 token pruning과 다른 질문을 던진다. 이미 만들어진 token을 버리거나 합치는 방법은 원래 encoding이 잃은 작은 글자·속성을 복구할 수 없다. 반면 여기서는 질문 조건부 신호로 원본의 한 영역을 다시 고해상도로 읽는다. 따라서 핵심 병목을 “어떤 token을 남길까”가 아니라 **“고정 예산으로 어느 영역을 재관측할까”** 로 바꾼다.

또한 attention이 곧 좋은 시각적 배분 신호라는 가정을 통제 실험으로 흔든다. 같은 discarded 1024-token view와 같은 한 개 crop 규칙을 쓸 때, Qwen2.5-VL-7B의 V\* (T=256)에서 fine gradient는 76.8%, fine relative attention은 63.2%다. Qwen3-VL-8B에서도 fine attention은 uniform resize와 같은 57.9%에 머물지만 fine gradient는 75.8%다. 다만 이득은 연산 절감이 아니라 **답변 token의 위치 품질**이며, gradient map 계산은 매우 비싸다.

# Method

1. **Global view 생성:** 원본 전체를 최대 (T/2) visual token으로 resize한다. 이것은 최종 답변이 실제로 보는 첫 번째 이미지다.
2. **Fine map용 보조 시야:** fine 변형은 같은 이미지를 1024 visual token으로 인코딩한다. merger 뒤 language-model 입력 embedding에서만 gradient를 구하며 vision encoder까지 역전파하지 않는다.
3. **스칼라 선택과 역전파:** 현재 top choice의 logit에서 나머지 choice logit의 log-sum-exp를 뺀 $J$를 만들고, token별 $\left|e \cdot \partial J/\partial e\right|$를 channel 방향으로 합한다. entropy 변형은 다음-token 분포의 Shannon entropy $H$에 대한 gradient norm을 쓴다.
4. **한 개 crop 배치:** score map을 원본 해상도로 bilinear upsample하고, 총 질량이 가장 큰 정사각형 window 하나를 고른다. crop의 크기는 (T/2) token이 native token size에서 덮을 범위로 정한다.
5. **재인코딩과 답변:** 원본에서 crop을 잘라 (T/2) token으로 인코딩한다. 모델은 `global view → crop` 순서의 두 이미지와 질문으로 답한다. map을 만든 1024-token view는 폐기되며 최종 answer context에는 들어가지 않는다.

# 핵심 그림

원문의 Figure 1은 한 사례의 gradient/attention crop 비교이고 전체 구조도는 아니다. 이 논문의 기여를 이해하려면 **map 계산용 흐름과 실제 답변용 흐름이 분리되고, discarded view가 답변에는 들어가지 않는다는 점**이 핵심이므로 원문 Method §3의 다섯 단계를 재구성했다.

![원본 이미지와 질문에서 저해상도 전체 시야와 폐기되는 1024-token 보조 시야를 만들고, top-choice log-odds gradient map으로 최고 질량 crop을 선택해 전체 시야와 crop의 고정 token 예산으로 답하는 파이프라인](/papers/assets/vlm/where-to-look-gradient-guided-visual-token-allocation/gradient-guided-allocation-pipeline.svg)

_Gradient-guided visual-token allocation 파이프라인. [원문 Method §3](https://arxiv.org/html/2612.35462#S3)을 바탕으로 재구성했다._

입력은 원본 이미지와 질문·선택지다. 위쪽의 allocation 경로는 1024-token 보조 시야를 Qwen-VL에 넣고, merger 출력에서 top-choice log-odds를 한 번 역전파해 공간 score map을 만든다. 이 경로의 출력은 오직 crop 좌표이며 보조 시야 token은 폐기된다. 아래쪽 answer 경로는 (T/2) token의 전체 이미지와 선택된 (T/2) token crop만 일반 forward로 처리한다. 학습이나 parameter update는 없고 모두 inference-time 연산이다. 기존 relative attention 비교군과 달라진 부분은 crop 규칙이나 answer 예산이 아니라 위치 map을 gradient로 만든다는 점이다.

# Experiments / Results

## 주요 실험 결과

아래 표는 원문 **Table 1**의 held-out V\* (n=95), Qwen2.5-VL-7B 정확도를 그대로 옮긴 것이다. 모든 방법의 최종 답변 visual-token 예산 (T)는 같고, fine map 방법만 별도의 1024-token view를 위치 계산에 사용한 뒤 폐기한다.

| 방법                      | (T=256) 정확도 (%) ↑ | (T=576) 정확도 (%) ↑ | (T=1024) 정확도 (%) ↑ | (T=2048) 정확도 (%) ↑ |
| ------------------------- | -------------------: | -------------------: | --------------------: | --------------------: |
| Uniform resize            |                 44.2 |                 58.9 |                  68.4 |                  72.6 |
| Coarse relative attention |                 52.6 |                 63.2 |                  70.5 |                  80.0 |
| Coarse gradient           |                 56.8 |                 71.6 |                  78.9 |                  77.9 |
| Fine relative attention   |                 63.2 |                 67.4 |                     — |                     — |
| Fine entropy gradient     |                 73.7 |                 76.8 |                     — |                     — |
| **Fine gradient**         |             **76.8** |             **80.0** |              **77.9** |              **77.9** |

출처: [원문 Table 1](https://arxiv.org/html/2612.35462#S4.SS2). (T=256)에서 fine gradient는 uniform resize보다 **+32.6%p**, 같은 1024-token view를 쓰는 fine relative attention보다 **+13.6%p** 높다. paired exact test에서 gradient가 attention을 이긴 불일치는 21개, 반대는 8개로 (p=0.024)다. fine entropy gradient와의 3.1%p 차이는 6/9, (p=0.607)이라 유의한 우위로 해석하면 안 된다.

HR-Bench 8K의 원문 **Table 5**는 효과가 질문 유형에 따라 달라짐을 보여 준다. 괄호는 `cross-object / single-object` 정확도다.

| 방법                    | (T=256) 전체 (cross/single) 정확도 (%) ↑ | (T=576) 전체 (cross/single) 정확도 (%) ↑ |
| ----------------------- | ---------------------------------------: | ---------------------------------------: |
| Uniform resize          |                         37.0 (39.0/35.0) |                         42.5 (42.0/43.0) |
| Fine relative attention |                         48.0 (42.0/54.0) |                         49.0 (40.0/58.0) |
| **Fine gradient**       |                     **61.0 (45.0/77.0)** |                     **60.5 (46.0/75.0)** |

출처: [원문 Table 5](https://arxiv.org/html/2612.35462#S4.SS4). (T=256)에서 fine gradient는 전체 기준 uniform보다 +24.0%p, fine attention보다 +13.0%p 높다. 그러나 이득은 single-object에서 uniform 대비 **+42.0%p**인 반면 cross-object에서는 +6.0%p이고 유의하지 않다((p=0.34)). 한 개 crop이라는 설계와 정확히 맞는 결과다.

- Qwen3-VL-8B의 V\* (T=256)에서는 fine gradient 75.8%, uniform과 fine attention은 각각 57.9%로, 둘 모두보다 **+17.9%p** 높다. fine gradient 대 fine attention의 paired 결과는 22/5, (p=0.001514)다.
- V\* (T=256)에서 ground-truth center가 crop 안에 든 비율은 fine gradient 0.779, fine attention 0.474다. 정확도 상승과 실제 crop placement 개선이 함께 나타난다.
- 직접 속성 질문에서 fine gradient는 85.5%, uniform은 38.2%로 +47.3%p지만, 상대 위치 질문은 65.0% 대 52.5%로 +12.5%p다.
- 연산량은 원문 Table 6 기준 V\* (T=256)에서 fine gradient 53.3 analytic TFLOP, fine attention 39.3 TFLOP, uniform resize 5.3 TFLOP다. fine gradient는 uniform의 약 10.1배이며 이 연구는 FLOP 절감을 주장하지 않는다.
- POPE (T=1024)에서는 uniform 89.3%에 비해 gradient crop 85.0%, random crop 85.0%, center crop 85.3%로 모두 약 4%p 하락한다. 전체 시야에서 token 절반을 떼어 crop에 쓰는 것 자체가 손해인 과제다.

# Limitations / Discussion

- Fine map은 Qwen2.5-VL-7B, (T=256)에서 53.3 TFLOP로 uniform resize의 5.3 TFLOP보다 훨씬 비싸다. 결과는 효율 개선이 아니라 고정 answer-token 예산의 배치 개선이다.
- Gradient는 모델이 현재 선호하는 선택지의 근거를 국소화한다. 처음부터 확신 있게 틀린 모델은 잘못된 답을 뒷받침하는 영역에 crop을 쓸 수 있다.
- 고해상도 예산을 정사각형 하나에 모두 쓰므로 서로 떨어진 두 물체의 관계를 묻는 질문에 불리하다. HR-Bench cross-object 결과가 이 제한을 뒷받침한다.
- 이미지가 이미 (T) 안에 충분히 들어오는 TextVQA에서는 유의한 개선이 없고, POPE에서는 예산 분할 때문에 성능이 하락한다. 따라서 입력 해상도나 질문 유형을 보고 crop 사용 여부를 결정하는 router가 필요하다.
- 실험 구현은 Qwen2.5-VL과 Qwen3-VL에 한정된다. 다른 encoder–projector–LLM 결합, 생성형 자유 응답, 여러 crop이나 반복 탐색으로 일반화되는지는 검증되지 않았다.
- 주 결과의 V\* held-out은 95문항으로 작다. 여러 숫자 차이에 paired test를 함께 보고한 점은 좋지만, 큰 benchmark와 더 다양한 질문 형식의 재현이 필요하다.

# 내가 이해한 핵심

이 논문의 가장 중요한 통제는 **fine attention과 fine gradient가 같은 1024-token 시야, 같은 crop 모양, 같은 최종 answer budget을 공유한다는 것**이다. 따라서 차이는 고해상도 정보를 더 본 데서만 오지 않고, 어느 위치에 예산을 쓸지 정하는 신호의 질에서 온다. Attention은 모델 내부의 정보 흐름을 보여 줄 수 있어도 제한된 재관측 예산의 최적 배치와 일치하지 않을 수 있다.

동시에 “token-efficient”라는 표현을 조심해야 한다. 최종 context의 visual token 수는 엄격히 제한되지만, 위치를 찾는 계산까지 포함하면 싸지 않다. 실용화 방향은 이 gradient allocator를 모든 질문에 쓰는 것이 아니라, 작은 단일 대상의 세부 정보가 필요하고 global view가 정보 손실을 일으킬 때만 호출하도록 routing하거나, gradient map을 더 싼 predictor로 distill하는 쪽에 가깝다.

# 다음에 연결해서 읽을 논문

- [V\*: Guided Visual Search as a Core Mechanism in Multimodal LLMs](https://arxiv.org/abs/2312.14135): 이 논문의 핵심 평가인 작은 시각 단서 탐색 문제와 V\* benchmark의 출발점이다.
- [MLLMs Know Where to Look: Training-free Perception of Small Visual Details with Multimodal LLMs](https://arxiv.org/abs/2502.17422): 같은 discarded view에서 비교한 relative-attention crop 신호의 직접적인 선행 연구다.
- [Entropy-Guided Grounding for Training-Free Evidence Retrieval in Vision-Language Models](https://arxiv.org/abs/2604.08456): 다음-token entropy gradient로 반복 crop을 고르는 인접 접근이다.
- [Divide, Conquer and Combine: A Training-Free Framework for High-Resolution Image Perception in Multimodal Large Language Models](https://arxiv.org/abs/2408.15556): single-object와 cross-object를 분리해 보는 HR-Bench를 제안했다.
