---
title: "TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs"
date: 2026-12-08
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "video-language-model"
  - "temporal-reasoning"
venue: "확인 필요 (arXiv preprint)"
authors: "Keanu Nichols et al."
paper: "https://arxiv.org/abs/2612.11552"
code: ""
project: "https://kmn5409.github.io/tempura/"
thumbnail: "/papers/assets/vlm/tempura-temporal-understanding-rerouting-activations/tempura-architecture.svg"
---

# 한 줄 요약

TEMPURA는 Video-MLLM의 중간 비전 인코더 층에 남아 있지만 마지막 층에서 약해지는 시간 방향 신호를 소수의 relay token으로 우회 전달해, backbone을 동결한 채 약 1.1M 파라미터만 학습하고 시간 추론을 크게 높인다.

# 논문 정보

- 제목: TEMPURA: TEMPoral Understanding via Rerouting of Activations to Deeper Layers in Video MLLMs
- 저자: Keanu Nichols, Dahye Kim, Zhuoqi Chen, Bryan A. Plummer, Deepti Ghadiyaram
- 발표: **확인 필요**; arXiv:2612.11552v1, 2026-12-07 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.11552), [공식 HTML](https://arxiv.org/html/2612.11552), [공식 PDF](https://arxiv.org/pdf/2612.11552)
- 코드/프로젝트: [공식 프로젝트 페이지](https://kmn5409.github.io/tempura/) — 이번 확인 시점에는 `Code soon`으로 표시
- 라이선스: 논문은 [arXiv perpetual non-exclusive license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html); 아래 그림은 원문을 복제하지 않고 직접 재구성
- 키워드: Video-MLLM, temporal reasoning, intermediate feature routing, relay token, arrow of time

# 핵심 아이디어

Video-MLLM이 시간 정보를 애초에 못 배우는지, connector에서 잃는지, decoder에서 활용하지 못하는지를 구분하기 위해 저자들은 비전 인코더의 모든 층에 arrow-of-time linear probe를 붙인다. InternVideo2-Chat-8B에서는 중간 layer 11의 검증 정확도가 81.5%인데 마지막 layer 38은 56.5%에 그친다. 즉 시간 단서가 없기보다 **깊은 층으로 가며 접근하기 어려워진다**.

TEMPURA는 probe가 고른 중간 층의 patch feature를 경량 router에 넣어 relay token을 만들고, 원래 connector가 마지막 층에서 만든 native visual token 뒤에 붙인다. 기존 시각 경로를 대체하지 않고 보완하며, vision encoder·native connector·language decoder는 모두 동결한다.

# VLM 관점에서 중요한 이유

이 연구는 성능 부족을 곧바로 더 큰 비디오 encoder나 전체 fine-tuning 문제로 보지 않고, **어느 층의 표현을 decoder에 보여 주느냐**라는 information-routing 문제로 바꾼다. 특히 layer-wise probing을 단순 진단으로 끝내지 않고 실제 architecture 선택으로 연결한다. 같은 약 1M 파라미터 예산에서 decoder LoRA보다 Avg-8이 높고, native visual token을 그대로 유지하므로 기존 정적·의미 단서와 중간 층의 시간 단서를 함께 쓸 수 있다.

# Method

1. **시간 정보가 풍부한 층 선택:** SSv2 영상의 정방향/역방향을 맞히는 linear probe를 각 vision-encoder 층에 학습한다. probe 정확도가 가장 높은 층 $\ell^*$를 router 입력으로 고른다.
2. **native 경로 보존:** 마지막 층 표현 $H^{(L)}$은 기존 connector $C$를 지나 $Z_{native}=C(H^{(L)})$가 된다. 이 경로의 가중치는 바꾸지 않는다.
3. **relay 경로 추가:** 중간 표현 $H^{(\ell^*)}$을 trainable router $R_\theta$에 넣어 $Z_{temp}=R_\theta(H^{(\ell^*)})$를 만든다. 두 token sequence를 이어 붙여 동결된 language decoder에 입력한다.
4. **세 가지 router:** Frame-MLP는 frame별 spatial mean 뒤 shared MLP를 적용하고, Attn-Pool은 frame 안 patch를 learned attention으로 모은다. LQCA는 여러 learned query가 모든 frame의 patch에 cross-attention해 영상 전체 relay token을 만든다.
5. **router만 학습:** SSv2 arrow-of-time, NEXT-QA, STAR, NExT-GQA, PerceptionTest-MC 혼합 데이터로 router만 학습한다. 표준 설정은 8개의 relay token을 사용하며, 약 1.06–1.09M 추가 파라미터로도 효과가 난다.

# 핵심 그림

![영상이 동결된 비전 인코더를 통과할 때 마지막 층의 native token 경로와 probe로 고른 중간 층의 TEMPURA relay-token 경로가 language decoder 앞에서 합쳐지는 구조](/papers/assets/vlm/tempura-temporal-understanding-rerouting-activations/tempura-architecture.svg)

> 그림 1. TEMPURA의 중간 층 routing 구조와 세 router 선택지. [공식 논문 Figure 1·Figure 3 및 Equations 1–5](https://arxiv.org/html/2612.11552#S3)를 바탕으로 한국어로 재구성했다. 원본 그림의 픽셀이나 배치를 복제하지 않았다.

정성 예시보다 architecture를 고른 이유는 이 논문의 핵심이 특정 영상 답변이 아니라 **동일한 중간 표현을 어떻게 우회해 decoder까지 보존하는가**에 있기 때문이다. 입력 영상은 동결된 video-centric encoder를 끝까지 지나 native token을 만들고, 동시에 probe-selected layer의 patch feature가 Frame-MLP·Attn-Pool·LQCA 중 하나를 거쳐 relay token이 된다. 학습 때는 router $\theta$만 갱신하고, 추론 때는 `[native; relay; text]`가 함께 decoder attention에 들어간다. 기존 방법과 달리 깊은 층을 건너뛰거나 native token을 버리지 않는 것이 핵심이다.

# Experiments / Results

주 실험은 AoT-PsyPhyBench(AoT-PPB), VCR-Bench MC, TVBench, PhysicalAI, TOMATO, MotionBench, AoTBench, Vinoground의 정확도와 이들의 단순 평균 Avg-8을 사용한다. 아래 표는 논문 Table 1에서 동일한 InternVideo2-Chat-8B backbone과 약 1M 추가 파라미터 조건을 옮긴 것이다. 모든 수치는 정확도(%, ↑)이며 backbone·connector·decoder는 동결되어 있다.

## 주요 실험 결과

| 방법 | 추가 학습 파라미터 (M) | AoT-PPB (%) ↑ | VCR-MC (%) ↑ | TVB (%) ↑ | PhysicalAI (%) ↑ | AoTBench (%) ↑ | Avg-8 (%) ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Native (frozen) | 0.00 | 48.49 | 30.98 | 32.24 | 37.15 | 7.53 | 30.23 |
| + Frame-MLP | 1.06 | 75.13 | 33.73 | 36.73 | **43.16** | 14.96 | 37.10 |
| + LQCA | 1.09 | **85.68** | 34.51 | **37.08** | 39.21 | **15.46** | 38.15 |
| + AttnPool | 1.08 | 84.20 | **35.29** | 36.90 | 42.26 | 13.96 | **38.38** |

출처: [공식 논문 Table 1과 Section 4.2](https://arxiv.org/html/2612.11552#S4.SS2). LQCA는 native 대비 AoT-PPB를 **+37.19%p**, Avg-8을 **+7.92%p** 높인다. AttnPool은 Avg-8에서 **+8.15%p**로 가장 크다. 이 표는 표준 supervision mixture만 비교하며, 추가 directional augmentation을 쓴 AttnPool의 39.26 Avg-8과 직접 섞지 않았다.

layer 선택 ablation도 주장을 지지한다. 같은 LQCA 4.26M 설정에서 layer 11은 AoT-PPB 76.13%로 final layer 38의 51.76%보다 **24.37%p** 높고, Avg-8도 37.55% 대 33.01%로 **4.54%p** 높다(Table 3). relay token을 정방향과 역방향 영상 사이에서 바꾸면 LQCA 정확도가 85.68%에서 13.82%로 **71.86%p 하락**해, decoder가 relay evidence를 실제로 사용한다는 causal intervention 결과도 제시한다.

# Limitations / Discussion

- primary 실험은 video-centric encoder 두 종에 집중한다. frame-centric Qwen2.5-VL에서도 이득은 있지만 고정 layer 15를 써 probe 기반 선택의 일반성이 완전히 검증된 것은 아니다.
- 가장 좋은 router가 backbone과 benchmark에 따라 다르다. VideoChat2에서는 Frame-MLP가 LQCA보다 낫고, relay token 수나 router 용량을 늘린다고 일관되게 좋아지지 않는다.
- probe 학습과 router 학습에 시간 방향·video QA supervision이 필요하므로 완전한 training-free 방법은 아니다. 선택한 층이 다른 데이터 분포나 더 긴 영상에서도 그대로 최적이라는 보장도 없다.
- long-form video benchmark는 아직 평가하지 않았고, 모든 frame의 patch에 cross-attention하는 LQCA는 영상 길이가 커질 때 비용이 늘 수 있다.
- 논문은 깊은 층에서 시간 정보가 약해진다는 현상을 보이지만, language alignment가 그 원인이라고 확정하지 않는다. encoder architecture별 보존 방식의 차이를 더 분리해야 한다.

# 내가 이해한 핵심

TEMPURA의 가장 중요한 메시지는 “시간 정보를 새로 넣자”보다 **이미 배운 시간 정보를 마지막 층만 보느라 버리지 말자**에 가깝다. 중간 층 probe는 어디에 신호가 남았는지를 찾고, relay token은 그 신호에 decoder가 접근할 짧은 우회로를 만든다. native token을 유지하면서 relay를 덧붙였기 때문에 semantic abstraction과 fine-grained temporal cue 사이의 선택을 강요하지 않는 점이 설계의 장점이다.

# 다음에 연결해서 읽을 논문

- [Tracing the Arrow of Time: Diagnosing Temporal Information Flow in Video-LLMs](https://arxiv.org/abs/2605.07568): TEMPURA의 layer-wise AoT probing에 직접적인 동기를 준 진단 연구다.
- [Lost in Adaptation: Layer-Selective Recovery of Temporal Reasoning in Video-Language Models](https://arxiv.org/abs/2604.11399): MERIT의 layer-selective merge와 relay routing을 비교할 수 있다.
- [ForestPrune](https://arxiv.org/abs/2603.22911): 중간 token 선택과 TEMPURA의 learned aggregation 차이를 논문 Table 2가 통제 비교한다.
