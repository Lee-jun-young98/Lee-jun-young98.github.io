---
title: "HWM-0: Unified World Modeling for Scalable Robot Learning"
date: 2026-12-16
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Horizon Robotics World Model Team"
paper: "https://arxiv.org/abs/2612.24933"
code: "https://github.com/HorizonRobotics/HWM"
project: "https://horizonrobotics.github.io/HWM"
thumbnail: "/papers/assets/vla/hwm-0-unified-world-modeling/architecture.svg"
---

# 한 줄 요약

HWM-0는 10.8만 시간의 인간·로봇·시뮬레이션 경험에서 의미 이해, 미래 비디오, 공유 task-space action을 한 모델로 학습해 RoboDojo 평균 성공률 40.89%와 Mind2Act World 17.26%를 달성한다.

# 논문 정보

- 제목: HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling
- 저자: Horizon Robotics World Model Team
- 발표: 확인 필요 (arXiv v1, 2026-12-15)
- 링크: [arXiv](https://arxiv.org/abs/2612.24933) · [HTML](https://arxiv.org/html/2612.24933v1)
- 코드/프로젝트: [GitHub](https://github.com/HorizonRobotics/HWM) · [프로젝트 페이지](https://horizonrobotics.github.io/HWM)
- 키워드: unified world model, world-action model, cross-embodiment, video prediction, flow matching

# 핵심 아이디어

HWM-0는 VLM 이해 branch가 만든 scene-grounded semantic representation을 video DiT와 action transformer에 함께 공급한다. video branch는 미래 관측을 latent flow matching으로 예측하고, action branch는 48-step action chunk를 예측하면서 중간 video feature를 비대칭 attention으로 읽는다. 인간 손과 서로 다른 로봇의 움직임은 wrist-centered EEF pose와 opening으로 이루어진 20차원 shared action에 맞추고, native joint·hand·base control은 embodiment별 adapter로 보존한다.

# VLA 관점에서 중요한 이유

로봇 demonstration만 늘리는 대신 action label이 없는 인간 비디오도 미래 예측 supervision으로 쓰고, 가능한 경우 추정 손 궤적을 robot action과 같은 task space에 놓는다. 의미·동역학·제어를 별도 model cascade가 아니라 공동 표현으로 학습하므로, 같은 checkpoint가 instruction grounding과 world prediction, action generation을 연결한다. 특히 video branch가 action branch를 보되 반대 방향은 강제하지 않는 비대칭 결합은 대규모 비디오 pretraining과 action-labeled joint training을 함께 수용한다.

# Robot / Embodied Setting

학습 corpus는 인간 98,904.64시간, 실제 로봇 7,029.42시간, simulation 2,221.34시간으로 총 108,155.40시간·568만 episode다. 16,306 tasks와 1.198억 QA, 2,684만 subtask span을 포함한다. 평가는 RoboDojo 42 tasks, Mind2Act World 30 tasks·policy당 9,000 episodes를 비롯한 simulation benchmark와 실제 manipulation, dexterous adaptation, agent-guided execution을 다룬다.

# Method

1. **Embodied VLM:** instruction과 관측을 함께 encoding해 object·공간 관계·현재 subtask·과정 변화를 grounding한다.
2. **Video branch:** causal video VAE latent에서 미래 관측을 flow matching으로 예측한다. 과거 관측은 시간 거리에 따라 다중 해상도로 packing한다.
3. **Action branch:** proprioception token 뒤에 30 Hz의 noisy action token 48개를 두고 action flow velocity를 예측한다. semantic state와 video branch의 predictive feature를 모두 읽는다.
4. **Cross-embodiment action:** 양손 EEF position·6D rotation·opening을 합친 20차원 shared action과 embodiment-specific native action을 병렬 head로 학습한다.
5. **Modality-aligned RoPE:** video timestamp를 action-step 축으로 변환해 visual key와 action query의 시간 좌표를 맞춘다.

아래 그림을 고른 이유는 HWM-0의 핵심이 단순한 video auxiliary loss가 아니라 **이해→미래→행동의 세 branch와 비대칭 정보 흐름**에 있기 때문이다.

# 핵심 그림

![언어·관측을 이해하는 VLM, 미래 latent video를 예측하는 video DiT, shared task-space action을 내는 action transformer로 구성된 HWM-0 아키텍처](/papers/assets/vla/hwm-0-unified-world-modeling/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 §2.1–2.4](https://arxiv.org/html/2612.24933v1#S2.SS1). 캡션: VLM의 semantic representation은 video와 action branch를 모두 조건화하고, action branch만 video의 predictive feature를 추가로 읽는다.
>
> 입력은 task instruction, 현재·과거 관측, proprioception이다. VLM은 scene-grounded task semantics를 만들고, video DiT는 future latent를, action transformer는 48-step chunk를 같은 flow-matching 틀에서 예측한다. 학습 때는 비디오만 있는 sample도 video loss로 기여하며 action label이 있을 때 joint loss를 쓴다. 추론에서는 shared EEF action 또는 embodiment별 native head가 robot command를 낸다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)             |      HWM-0 |              비교 기준 |         차이 | 출처    |
| --------------------------------------------- | ---------: | ---------------------: | -----------: | ------- |
| RoboDojo 42 tasks, 평균 terminal SR (%, ↑)    |      40.89 |             Era0 38.58 |      +2.31%p | Table 2 |
| RoboDojo Memory category SR (%, ↑)            |      66.78 |           차상위 56.89 |      +9.89%p | Table 2 |
| Mind2Act World 9,000 episodes, 전체 SR (%, ↑) |      17.26 | InternW0-$\Delta$ 8.67 |      +8.59%p | Table 3 |
| Mind2Act World, Mind2Act 구성 SR (%, ↑)       |       9.73 |       $\pi_{0.5}$ 3.63 |      +6.10%p | Table 3 |
| 물리 상호작용 학습량 (시간)                   | 108,155.40 | 인간 비디오 비중 91.4% | 16,306 tasks | Table 1 |

RoboDojo 평균에서는 HWM-0가 최고지만 Generalization과 Precision category는 선두가 아니다. Mind2Act World에서는 모든 view에서 최고이나 reasoning과 motor control을 한 task 안에서 결합하는 Mind2Act 성공률 자체는 9.73%로 낮다. 따라서 상대 개선과 절대 난도를 함께 봐야 한다.

# Limitations / Discussion

51쪽 technical report지만 arXiv v1 시점에 목표 학회 채택은 확인되지 않았다. 10만 시간 규모의 corpus와 5B급 video backbone, 다단계 annotation pipeline은 재현 비용이 매우 크고 data 구성의 세부 license·편향 검토가 중요하다. 일부 benchmark에서 category별 선두가 아니며, Mind2Act 결합 성공률 9.73%는 의미 이해와 정밀 실행을 동시에 요구할 때 여전히 큰 간극이 있음을 보여 준다. 실제 환경 결과는 폭넓은 정성 사례가 중심이므로 동일 조건의 반복 수와 통계 불확실성을 더 명시할 필요가 있다.

# 내가 이해한 핵심

HWM-0의 스케일링 단위는 robot trajectory만이 아니라 **의미가 붙은 물리적 변화**다. 인간 비디오의 미래 변화, VLM의 subtask semantics, robot의 task-space motion을 같은 시간축과 attention 구조에 놓아 action label이 희소한 data도 control representation 형성에 쓰는 것이 핵심이다.

# 다음에 연결해서 읽을 논문

- [Cosmos-Latent-Policy](https://arxiv.org/abs/2612.23913): video generator를 제거하고 latent gateway만 control에 남기는 대조축
- [WAX](https://arxiv.org/search/?query=WAX+world+action+model&searchtype=all): shared task-space action 표현
- [π₀.₅](https://arxiv.org/search/?query=pi+0.5+robot&searchtype=all): open-world VLA baseline
- [Mind2Act World](https://arxiv.org/search/?query=Mind2Act+World&searchtype=all): reasoning과 physical execution을 분리·결합해 평가하는 benchmark
