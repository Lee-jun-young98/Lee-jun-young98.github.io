---
title: "DOLA: Latent Action Representation Learning from Delta Observations"
date: 2026-12-07
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Zichen Jeff Cui, Gaoyue Zhou, Pierrick Rugery, Hengkai Pan, Bowen Tan, Yann LeCun, Lerrel Pinto"
paper: "https://arxiv.org/abs/2612.06391"
code: ""
project: "https://dola-ssl.github.io/"
thumbnail: "/papers/assets/vla/dola-delta-observation-latent-actions/architecture.svg"
---

# 한 줄 요약

DOLA는 연속 관측 임베딩의 차이를 latent action으로 직접 만들고 소량의 action label로 grounding해, 47M 규모에서 DreamDojo(710M)보다 높은 세 manipulation benchmark의 action decodability와 실제 Franka video-plan 실행 84%를 달성한다.

# 논문 정보

- 제목: DOLA: Latent Action Representation Learning from Delta Observations
- 저자: Zichen Jeff Cui, Gaoyue Zhou, Pierrick Rugery, Hengkai Pan, Bowen Tan, Yann LeCun, Lerrel Pinto
- 발표: 확인 필요 (arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.06391) · [HTML](https://arxiv.org/html/2612.06391)
- 코드/프로젝트: [프로젝트](https://dola-ssl.github.io/) · 논문은 데이터·학습·평가 코드 공개 예정이라고 명시
- 키워드: latent action model, delta observation, inverse dynamics, JEPA, cross-embodiment transfer, video planning

# 핵심 아이디어

기존 latent action model은 두 관측을 bottleneck에 넣고 다음 관측을 복원하면서 action-like representation이 자연히 생기기를 기대한다. DOLA는 더 강한 귀납 편향을 둔다. 학습 가능한 visual encoder가 만든 $s_t$와 $s_{t+1}$의 차이 $\Delta s_t$만 bidirectional inverse dynamics model(IDM)에 넣어 $z_t$를 만들고, causal forward dynamics model(FDM)이 이를 사용해 미래 임베딩을 autoregressive하게 예측한다. 일부 구간의 실제 action label은 action head를 통해 latent space를 로봇 action space에 정렬한다.

# VLA 관점에서 중요한 이유

VLA의 대규모 pretraining을 action label이 없는 인터넷·egocentric video까지 확장하려면, 영상 변화에서 **실행 가능한 action representation**을 얻어야 한다. DOLA는 latent action의 의미를 pixel reconstruction이 아니라 representation delta에 고정하고, frozen representation의 linear probe와 downstream policy를 함께 평가한다. 또한 unpaired Panda/UR5e 영상에서 shared latent를 학습하고 embodiment별 decoder만 바꾸는 결과는 cross-embodiment VLA의 action interface를 분리할 가능성을 보여 준다.

# Robot / Embodied Setting

시뮬레이션은 Push-T, LIBERO 90/10, MimicGen Stack, VizDoom 네 환경이다. cross-embodiment 실험은 7-DoF Franka Panda와 6-DoF UR5e의 서로 짝지어지지 않은 demonstration을 함께 사용한다. 실제 Franka는 task-agnostic random calibration data로 action head를 학습한 뒤 Seedance 2.5가 만든 video plan에서 latent를 추출해 open-loop end-effector command를 실행한다.

# Method

1. **관측 인코딩:** randomly initialized ResNet-34가 $o_t\mapsto s_t$를 학습한다.
2. **Delta-conditioned IDM:** $\Delta s_t=s_{t+1}-s_t$를 bidirectional transformer에 넣어 $z_t=q(\Delta s_t)$를 만든다. 절대 상태보다 시각적 변화가 latent에 남도록 구조적으로 제한한다.
3. **Causal FDM:** $p(s,z)$가 미래 embedding을 autoregressive하게 예측하고 stop-gradient target에 대한 $\mathcal L_{dyn}$으로 학습한다.
4. **Action grounding:** label이 있는 transition에서는 $g(z_t)$와 실제 action 사이 $\mathcal L_{act}$를 적용한다. 0% label에서는 representation이 실제 action 좌표계와 정렬되지 않는다는 점도 실험으로 확인한다.
5. **전체 목적:** $\mathcal L=\mathcal L_{dyn}+\mathcal L_{act}+0.01\mathcal L_{cov}$이며 기본 context window는 $h=8$이다.
6. **전이와 배포:** 학습 후 encoder와 IDM을 freeze하고 latent policy를 학습하거나, shared latent에 embodiment별 action head를 연결해 다른 로봇과 실제 video plan을 실행한다.

아래 그림은 원 논문 Figure 2의 **핵심 학습 구조**를 골랐다. DOLA의 차별점은 결과 예시보다 `관측 임베딩 차이 → IDM latent → FDM/action head의 공동 supervision`이라는 정보 흐름에 있기 때문이다.

# 핵심 그림

![연속 관측을 공유 visual encoder로 인코딩하고 임베딩 차이를 bidirectional IDM에 넣어 latent action을 만든 뒤 causal FDM과 action head로 학습하는 DOLA 구조](/papers/assets/vla/dola-delta-observation-latent-actions/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §2.1–2.2, Equations 1–4](https://arxiv.org/html/2612.06391#S2). 캡션: 관측 임베딩의 temporal difference가 latent action의 유일한 IDM 입력이며, 미래 embedding prediction·소량의 action grounding·covariance regularization이 encoder와 latent space를 함께 학습한다.
>
> 입력은 $o_t,\ldots,o_{t+h}$이고 visual encoder는 각 frame을 $s_t$로 바꾼다. 차분 모듈과 bidirectional IDM이 $z_t$를 만들며, 학습 시 causal FDM은 미래 embedding을 예측하고 action head는 label이 있는 구간만 robot action에 정렬한다. 추론 시에는 학습된 encoder·IDM을 freeze해 latent policy target을 만들거나 embodiment별 decoder로 실제 action을 복원한다. 기존 raw-pair bottleneck과 달리 absolute state가 아니라 변화량을 구조적으로 우선한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (↑)            |        DOLA |                      비교 기준 |           차이 | 출처    |
| ------------------------------------ | ----------: | -----------------------------: | -------------: | ------- |
| LIBERO 90/10 latent-policy success   |         84% |                  DreamDojo 71% |          +13%p | Table 3 |
| MimicGen Stack latent-policy success |         90% |                  DreamDojo 82% |           +8%p | Table 3 |
| Push-T final target coverage         |         56% |                  DreamDojo 57% |           -1%p | Table 3 |
| 실제 Franka video-plan push success  | 84% (21/25) | task-specific fine-tuning 없음 | 단일 방법 결과 | Table 5 |

Table 3은 모든 방법이 같은 frozen DynaMo visual feature와 같은 downstream policy 설정을 쓰고, 세 seed의 최종 성능을 보고한다. DOLA는 LIBERO에서 0.84 대 0.71로 DreamDojo보다 +13%p, MimicGen에서 +8%p 높다. 다만 VizDoom은 0.98로 CoMo 1.00보다 낮고, Push-T는 DreamDojo와 사실상 동률이다. 모델 크기는 47M 대 DreamDojo 710M으로 약 6.6%다. 실제 84%는 사전에 생성·검수된 plan을 open-loop 실행한 결과라 폐루프 정책 성공률과 같은 행에서 직접 비교하지 않았다.

# Limitations / Discussion

Delta conditioning만으로 latent가 실제 robot action 좌표계와 식별되지는 않아 소량의 label grounding이 필요하다. 실제 실행은 depth·contact error에 민감하고 open-loop라 누적 오차를 고치지 못한다. video generator의 물리적으로 불가능한 motion과 multi-view inconsistency 때문에 Claude 기반 자동 검수 또는 수동 screening을 거쳤으므로 완전 자율 계획 결과가 아니다. 또한 실제 로봇은 단일 Franka와 제한된 calibration distribution이며, 더 다양한 video·embodiment와 closed-loop control이 필요하다.

# 내가 이해한 핵심

DOLA의 핵심은 "action은 상태가 아니라 상태 변화에 들어 있다"는 가정을 loss가 아니라 **입력 표현 자체**에 넣은 것이다. 이 간단한 제약이 작은 모델에서도 latent action을 선형적으로 읽기 쉽게 만들지만, 어떤 변화가 로봇이 만든 것인지는 관측만으로 결정할 수 없으므로 action grounding을 완전히 제거하지는 못한다.

# 다음에 연결해서 읽을 논문

- [LAPA](https://arxiv.org/abs/2410.11758): discrete latent action pretraining의 대표 기준
- [DreamDojo](https://arxiv.org/search/?query=DreamDojo&searchtype=all): DOLA가 크기와 성능을 직접 비교한 대규모 LAM
- [V-JEPA 2](https://arxiv.org/abs/2506.09985): embedding-space video prediction과 robot planning의 연결
- [GALA](https://arxiv.org/abs/2609.21948): geometry-aware latent action을 통한 cross-embodiment VLA pretraining
