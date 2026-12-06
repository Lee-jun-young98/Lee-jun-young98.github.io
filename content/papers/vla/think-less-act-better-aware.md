---
title: "Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models"
date: 2026-12-06
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Šimon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer, Reuben Tan, Marc Pollefeys, Oier Mees"
paper: "https://arxiv.org/abs/2612.05733"
code: ""
project: "https://adaptive-vla-reasoning.github.io/"
thumbnail: "/papers/assets/vla/think-less-act-better-aware/architecture.svg"
---

# 한 줄 요약

AWARE는 full-reasoning VLA의 추론 primitive를 현재 행동 예측에 실제로 필요한 만큼만 남기고 self-distillation해, 성공률을 유지하면서 실제 WidowX에서 primitive 40.85%와 reasoning decoding latency 17.8%를 줄인다.

# 논문 정보

- 제목: Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models
- 저자: Šimon Sukup, Albert Wilcox, Giuliano Albanese, Carl Brander, Isar Meijer, Reuben Tan, Marc Pollefeys, Oier Mees
- 발표: 확인 필요 (arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.05733) · [HTML](https://arxiv.org/html/2612.05733)
- 코드/프로젝트: [프로젝트](https://adaptive-vla-reasoning.github.io/) · 코드 공개 여부 확인 필요
- 키워드: adaptive embodied reasoning, VLA, self-distillation, action-grounded selection, inference efficiency

# 핵심 아이디어

모든 제어 step에서 고정된 긴 chain-of-thought를 생성하지 않는다. 먼저 frozen full-reasoning policy에 reasoning primitive의 여러 부분집합을 조건으로 주고, demonstration action과의 L1 오차가 가장 작은 trace를 고른다. 오차가 정확히 같을 때만 더 짧은 trace를 선택한다. 이후 같은 checkpoint에서 시작한 teacher와 student 사이의 action-token KL 및 hidden-state 정합을 사용해, student가 reasoning 내용과 길이는 바꾸되 full trace가 만들던 행동은 보존하도록 학습한다.

# VLA 관점에서 중요한 이유

이 논문은 "reasoning을 할 것인가"라는 이진 router 문제를 **어떤 semantic primitive를 어느 제어 상태에서 남길 것인가**로 확장한다. 선택 신호가 언어 품질이나 외부 judge가 아니라 실제 action error이므로 reasoning 비용을 control relevance에 직접 연결한다. 추론 때 후보 search나 외부 verifier가 필요 없고, 단일 autoregressive policy call 안에서 `<skip>` 또는 primitive 내용을 생성한다는 점도 폐루프 제어에 중요하다.

# Robot / Embodied Setting

시뮬레이션에서는 Franka Panda의 LIBERO-90 90개 task와 LIBERO-PRO perturbation, Kinova Jaco의 RoboCasa pick-and-place 2개 task를 평가한다. 실제 평가는 OpenVLA-ECoT 7B를 WidowX에 적용해 네 가지 pick-and-place task, task당 3개 layout×8 rollout으로 총 96 episode를 수행한다. LIBERO/RoboCasa는 MiniVLA 0.5B, 실제 로봇은 OpenVLA-ECoT 7B라 서로 다른 backbone·embodiment에서도 같은 선택 원리가 작동하는지 본다.

# Method

1. **Full-reasoning 시작점:** observation·instruction 뒤에 $K$개의 semantic reasoning primitive와 action을 생성하는 기존 policy를 준비한다.
2. **Action-grounded mask search:** 각 offline sample에서 empty/full mask를 포함한 primitive 부분집합을 만들고, frozen policy의 decoded action과 demonstration action 사이 $e_t(m)=\lVert\operatorname{Decode}(\pi_0(a\mid x_t,y_t^m))-a_t^*\rVert_1$을 계산한다.
3. **행동 우선 선택:** $(e_t(m), n_{\mathrm{tok}}(y_t^m))$를 사전식으로 최소화해 action error를 먼저 보존하고 동률일 때만 짧은 trace를 선택한다.
4. **Consistency distillation:** student는 선택 trace와 action을 학습하면서, full trace를 받은 frozen teacher의 action-token logit(KL)과 마지막 hidden state를 맞춘다.
5. **단일-call 추론:** 생략 primitive의 경계는 유지하되 내용을 원자적 `<skip>` token으로 대체한다. 배포 시 mask search 없이 student가 현재 상태에 맞는 trace와 action을 연속 생성한다.

아래 그림은 원 논문 Figure 2의 **학습 파이프라인**을 골랐다. AWARE의 핵심은 새 backbone보다 `candidate trace 선택 → full-trace teacher와 consistency distillation → adaptive single-call policy`라는 학습 흐름에 있기 때문이다.

# 핵심 그림

![오프라인 demonstration에서 reasoning primitive 부분집합을 행동 오차로 선택하고 full-reasoning teacher의 행동 표현을 student에 증류하는 AWARE 구조](/papers/assets/vla/think-less-act-better-aware/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §III-A–B, Equations 1–3](https://arxiv.org/html/2612.05733#S3). 캡션: frozen full-reasoning policy가 candidate mask를 action error로 평가하고, 선택된 짧은 trace를 student가 학습하되 teacher의 action-token distribution과 hidden state를 함께 맞춘다.
>
> 입력은 offline observation·instruction·demonstration action·full reasoning trace다. 학습 시 mask scorer가 control-relevant primitive를 고르고 consistency distillation이 행동 보존을 강제한다. 추론 시에는 teacher와 후보 search를 버리고 student 하나가 state-dependent reasoning과 action을 출력한다. 기존 fixed/full reasoning과 달리 reasoning의 양뿐 아니라 내용도 manipulation phase마다 달라진다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (↑, latency는 ↓)         |   AWARE |              비교 기준 |               차이 | 출처     |
| ---------------------------------------------- | ------: | ---------------------: | -----------------: | -------- |
| LIBERO-90 success (%)                          |    88.2 |    Full-Reasoning 87.6 |             +0.6%p | Figure 3 |
| RoboCasa success (%)                           |    32.0 |      No Reasoning 11.5 |            +20.5%p | Figure 3 |
| LIBERO-90 다른 phase trace 주입 success (%)    |    46.2 |  native reasoning 88.0 |            -41.8%p | Figure 6 |
| WidowX reasoning decoding latency (ms/call, ↓) | 1,104.1 | Full-Reasoning 1,343.5 | -239.4 ms (-17.8%) | Table II |
| WidowX primitive skip rate (%)                 |   40.85 |       Full-Reasoning 0 |      +40.85%p 생략 | Table II |

LIBERO-90은 같은 MiniVLA 0.5B architecture에서 AWARE와 full-reasoning을 비교한다. RoboCasa의 32.0% 대 11.5%는 명시적 reasoning의 가치까지 보여 주는 no-reasoning 비교이고, full-reasoning은 28.5%다. 실제 WidowX에서는 총 output token도 281→229.1(-18.5%)로 줄며, 논문은 네 task의 성공률이 full-reasoning과 comparable하다고 보고하지만 Figure 8의 정확한 수치를 본문 표로 제시하지 않아 임의 숫자를 옮기지 않았다.

# Limitations / Discussion

현재 action error는 **즉시 다음 행동**의 유용성을 측정하므로 장기 계획에만 필요한 reasoning을 버릴 수 있다. reasoning schema 자체는 ECoT/ECoT-Lite/BAR-X의 사전 정의 primitive에 의존하며 새 embodiment에 어떤 primitive가 필요한지는 찾지 않는다. 7개 primitive에서는 전체 $2^7$을 열거하지 않고 30개 random mask와 empty/full만 평가하므로 offline target도 전역 최적이라는 보장이 없다. 또한 latency를 직접 목적함수로 최적화하지 않고, 데이터셋 생성 단계에는 candidate별 action decode 비용이 든다.

# 내가 이해한 핵심

핵심은 reasoning compression이 아니라 **행동에 대한 반사실적 제거 실험**이다. 어떤 reasoning 조각을 뺐을 때 행동 오차가 커지는지를 측정해 relevance label을 만들고, 그 label을 policy 안으로 다시 증류한다. 그래서 평균 token을 줄이는 데 그치지 않고 transport·alignment·release 단계마다 다른 내용을 남길 수 있다.

# 다음에 연결해서 읽을 논문

- [Embodied Chain-of-Thought](https://arxiv.org/abs/2407.08693): full structured reasoning을 생성하는 출발점
- [ECoT-Lite](https://arxiv.org/search/?query=ECoT-Lite&searchtype=all): explicit reasoning 생략을 학습하는 효율화 계열
- [MiniVLA](https://arxiv.org/search/?query=MiniVLA&searchtype=all): LIBERO·RoboCasa 실험의 0.5B backbone
- [SageVLA-A2](https://arxiv.org/abs/2612.06090): reasoning·미래 이미지·행동을 통합하고 선택적으로 decoding하는 비교 계열
