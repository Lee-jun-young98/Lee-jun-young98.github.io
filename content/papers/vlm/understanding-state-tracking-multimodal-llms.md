---
title: "Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning"
date: 2027-01-01
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ICLR 2027 확인 필요"
authors: "Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao"
paper: "https://arxiv.org/abs/2612.51117"
code: "https://github.com/xzx34/State-Tracking-MLLM"
project: "https://xzx34.github.io/state-tracking-mllm/"
thumbnail: "/papers/assets/vlm/understanding-state-tracking-multimodal-llms/matched-history.svg"
---

# 한 줄 요약

두 업데이트 순서가 같은 그래프를 만들고 모델이 모두 정답을 맞혀도, 정답과 가장 유력한 오답 사이의 로그우도 격차는 달라질 수 있다.

# 논문 정보

- 제목 — Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning
- 저자 — Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
- 공개 — arXiv:2612.51117v1, 2026년 12월 31일 UTC 제출, 2027년 1월 1일 목록 게재
- 학회 — 저자 프로젝트와 arXiv는 ICLR 2027 채택을 명시한다. OpenReview가 브라우저 검증을 요구해 공식 결정은 확인 필요로 표시했다.
- 원문 — [arXiv](https://arxiv.org/abs/2612.51117), [HTML](https://arxiv.org/html/2612.51117v1), [PDF](https://arxiv.org/pdf/2612.51117), [OpenReview](https://openreview.net/forum?id=Dz5eZ0Kjjg)
- 재현 자료 — [저자 프로젝트](https://xzx34.github.io/state-tracking-mllm/), [코드와 평가 샘플](https://github.com/xzx34/State-Tracking-MLLM)
- 키워드 — 멀티모달 LLM, 상태 추적, 그래프 추론, 로그우도, activation patching

# 핵심 아이디어

최종 상태 충분성은 최종 그래프와 질문이 같으면 모든 후보 답의 우도가 도달 경로와 무관해야 한다는 조건이다. 논문은 순서를 바꿔도 같은 상태에 도달하는 업데이트 쌍을 만들고, 정답이 계속 1위인 경우에도 가장 유력한 오답과의 간격이 유지되는지 본다.

# VLM 관점에서 중요한 이유

시각 입력을 읽은 뒤 텍스트 명령을 적용하는 모델은 관측과 업데이트를 함께 해석해야 한다. 초기 그래프를 이미지 또는 텍스트로 제시하면 같은 상태 추적 문제에서 입력 표현이 순서 효과에 어떤 차이를 만드는지 확인할 수 있다. 이미지 조건에서도 업데이트와 질문은 텍스트이므로, 시각적 변화 감지와 구분되는 평가다.

# Method

## 평가 흐름

1. 완전 그래프 $K_4$에서 한 노드를 공유하는 두 간선 $e_1,e_2$를 제거한다. 초기 그래프를 이미지 또는 인접 행렬로 제시하고, 간선을 $H_{12}$와 $H_{21}$ 순으로 복원한다. 같은 쌍 안에서는 입력 모달리티, 질문, 답 후보를 고정한다.
2. 사전학습된 MLLM에 각 프롬프트와 완성 답 후보를 넣어 자연로그 우도를 구한다. 응답을 샘플링하거나 모델을 추가 학습하는 절차는 없다. 식 (2)의 마진 $m$은 정답 로그우도에서 가장 높은 오답 로그우도를 뺀 값이다.
3. 차수와 최단 경로 각각에 대해 업데이트로 달라지는 속성과 유지되는 속성을 짝짓는다. 식 (3)은 두 순서 간 마진 변화 $\Delta=m(H_{21})-m(H_{12})$를 구하고, 변화 속성의 $\Delta$에서 유지 속성의 $\Delta$를 빼 $E$를 얻는다. 식 (4)는 차수와 최단 경로의 $E$ 차이가 텍스트와 이미지에서 얼마나 달라지는지 검정한다.

# 핵심 그림

![초기 그래프의 두 간선을 서로 반대 순서로 복원한 프롬프트를 같은 MLLM으로 채점하고, 변화 속성과 유지 속성의 정답 마진 차이를 비교하는 흐름](/papers/assets/vlm/understanding-state-tracking-multimodal-llms/matched-history.svg)

_그림 1. 논문 내용을 바탕으로 재구성._ 초기 그래프에서 두 업데이트 이력을 만들고, 같은 모델로 후보 답을 채점해 순서 효과를 측정한다. 이 연구의 핵심인 입력 통제와 후보 채점 절차를 한눈에 볼 수 있도록 평가 흐름을 골랐다. [원문 Figure 1](https://arxiv.org/html/2612.51117v1#S1.F1), [원문 §3](https://arxiv.org/html/2612.51117v1#S3)

위쪽 두 행은 같은 초기 그래프에서 간선을 복원하는 순서만 바꾸고 최종 그래프를 고정하는 과정이다. 아래쪽에서 MLLM은 각 후보의 우도를 계산하고, 평가기는 식 (2)의 정답 마진을 만든다. 마지막 단계는 유지 속성 질문의 순서 효과를 빼 식 (3)의 $E$를 구한다. 일반적인 정확도 집계에서는 두 순서에서 모두 정답이 1위면 같은 결과가 나오지만, 이 흐름은 1위 정답이 오답보다 얼마나 앞서는지도 비교한다.

# Experiments / Results

핵심 실험은 held-out 그래프 24개를 사용한다. 모달리티 2개, 질문 유형 2개, 질문 역할 2개를 교차하고 두 업데이트 순서를 평가해 모델당 192쌍, 384프롬프트를 얻는다. 조사한 7개 모델 모두에서 $E$ 네 조건이 동시에 0이라는 귀무가설이 Holm 보정 후 기각됐다. 가장 큰 보정 $p$값은 약 0.027이었다. Gemma-4-12B는 별도 역량 선별을 통과한 6·8노드 비완전 그래프 7개 조건에서도 순서 의존성이 관찰됐다.

## 주요 실험 결과

[Table 1](https://arxiv.org/html/2612.51117v1#S4.T1)과 [Table 9(b)](https://arxiv.org/html/2612.51117v1#A6.T9)의 핵심 그래프 결과다. 각 행에서 동일 질문과 모달리티의 $H_{21}$을 $H_{12}$와 비교하고, 유지 속성의 순서 효과를 차감했다. 기준값 0은 조정 후 순서 효과가 없다는 가설이다. 95% 구간은 매칭된 그래프 인스턴스 24개를 단위로 부트스트랩했다.

| 모델과 평가 조건              | 두 순서의 정답률 | 기준 E (nat) | 관측 E (nat) | 95% 구간 (nat)   |
| ----------------------------- | ---------------: | -----------: | -----------: | ---------------- |
| Qwen3-VL-8B, 텍스트 차수      |      100% / 100% |            0 |       +1.573 | [0.510, 2.729]   |
| Qwen3-VL-8B, 이미지 차수      |      100% / 100% |            0 |       −0.208 | [−1.146, 0.708]  |
| Gemma-4-12B, 텍스트 차수      |      100% / 100% |            0 |       +0.609 | [0.414, 0.827]   |
| Gemma-4-12B, 텍스트 최단 경로 |      100% / 100% |            0 |       −3.623 | [−4.131, −3.123] |

네 행 모두 순서 간 정확도 차이는 0%p다. Gemma의 텍스트 최단 경로에서는 $E$가 −3.623 nat로, 유지 속성 질문의 효과를 뺀 뒤에도 $H_{21}$에서 정답의 상대적 우위가 줄었다. Qwen3-VL의 이미지 차수 조건에서는 구간에 0이 포함된다.

# Limitations / Discussion

- 단일 마진이 같아도 다른 오답 후보들의 우도는 달라질 수 있다. 마진 차이로 최종 상태 충분성을 반증할 수 있으며, 충분성을 확인하려면 후보 전체를 비교해야 한다.
- 통제된 그래프에서 얻은 결과가 동영상, 실제 GUI 또는 서로 다른 최종 상태를 만드는 작업에도 적용되는지는 별도 검증이 필요하다.
- 답 직전 은닉 상태를 다른 이력에서 가져오는 activation patching은 순서 효과를 크게 옮겼다. 다른 질문이나 다른 인스턴스의 상태를 가져오는 대조 개입도 효과를 바꿔, 해당 위치에 순서 정보만 선택적으로 담긴다고 단정하기 어렵다. [원문 §4.5](https://arxiv.org/html/2612.51117v1#S4.SS5)

# 내가 이해한 핵심

상태 추적 벤치마크를 만들 때는 일부 이력 쌍을 의도적으로 같은 상태에 도달하도록 구성할 수 있다. 모델이 같은 정답을 내면 정답률과 함께 두 이력에서 정답을 지지하는 정도가 얼마나 일관적인지 볼 수 있다. 반대로 순서 변화가 결과 상태까지 바꾸는 과제에서는 그 차이를 답에 반영하는 능력이 필요하다.

# 다음에 연결해서 읽을 논문

- [Visual Graph Arena](https://proceedings.mlr.press/v267/babaiee25a.html) — 이미지로 표현된 그래프를 읽는 능력부터 살펴볼 수 있다.
- [V-JEPA-LM](/papers/vlm/v-jepa-lm-video-language-models-read-dynamics) — 영상의 순서 변화가 정답을 바꿔야 하는 경우를 대비해 읽기 좋다.
