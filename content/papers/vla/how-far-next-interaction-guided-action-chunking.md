---
title: "How Far Next: Interaction-Guided Adaptive Action Chunking"
date: 2026-12-12
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Ruoyu Wang, Mingyu Ma, Xintong Liu, Shengyao Zhou, Ying Wang, Rui Qian, Dawen Tian, Wenqi Ren"
paper: "https://arxiv.org/abs/2612.16123"
code: ""
project: ""
thumbnail: "/papers/assets/vla/how-far-next-interaction-guided-action-chunking/architecture.svg"
---

# 한 줄 요약

IGAC는 VLA가 낸 여러 action chunk의 불일치뿐 아니라 gripper·wrist-view에서 추정한 실제 상호작용 상태까지 이용해 실행 길이를 바꾸며, frozen GR00T N1.5의 실제 3-task 평균 성공률을 65.0%에서 80.0%로 높인다.

# 논문 정보

- 제목: How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies
- 저자: Ruoyu Wang, Mingyu Ma, Xintong Liu, Shengyao Zhou, Ying Wang, Rui Qian, Dawen Tian, Wenqi Ren
- 발표: 확인 필요 (arXiv v1, 2026-12-10; 코드와 checkpoint는 논문에 “acceptance 후 공개”로만 기재)
- 링크: [arXiv](https://arxiv.org/abs/2612.16123) · [HTML](https://arxiv.org/html/2612.16123)
- 코드/프로젝트: 공개 확인 필요
- 키워드: adaptive action chunking, interaction feedback, HSMM, execution horizon, GR00T N1.5, pi0.5

# 핵심 아이디어

action chunk를 길게 실행하면 동작은 매끄럽지만 새 관측에 늦게 반응하고, 짧게 실행하면 자주 replan하는 대신 mode switching과 미세 동작 반복이 생긴다. IGAC는 이 trade-off를 고정 horizon 하나로 풀지 않는다. 같은 관측에서 $N$개 candidate chunk를 뽑아 step별 translation·rotation·gripper 불일치를 비용으로 만들고, 실행 중에는 gripper width, end-effector motion, wrist image를 hidden semi-Markov model(HSMM)에 넣어 approach, newly closed, holding, empty grasp, release 상태와 지속 시간을 추론한다. 상호작용 mismatch evidence가 커지면 다음 prefix를 짧게 실행해 더 일찍 관측한다.

# VLA 관점에서 중요한 이유

기존 adaptive chunking은 대체로 모델의 prediction uncertainty만 본다. 그러나 candidate들이 서로 동의해도 실제로는 빈 grasp일 수 있다. IGAC는 **모델이 무엇을 예측했는가**와 **로봇-환경 상호작용이 실제로 어떻게 진행됐는가**를 같은 horizon 결정에 결합한다. policy weight와 선택한 candidate의 action 값은 바꾸지 않고, 언제 다시 볼지만 바꾼다는 점도 plug-in execution policy로서 중요하다.

# Robot / Embodied Setting

simulation은 frozen GR00T N1.5로 LIBERO 40 tasks(각 50 episode), RoboCasa 24 tasks(각 100 episode), LIBERO-Pro position perturbation을 평가한다. backbone 전이성은 공식 pi0.5 LIBERO checkpoint로 확인한다. 실제 환경은 AgileX PiPER arm, 고정 RGB camera, wrist view이며 cup stacking, banana placement, cube stacking에 task당 45 demonstration으로 GR00T를 fine-tune한 뒤 method당 20회 평가한다. IGAC 자체는 별도 neural network를 학습하지 않는다.

# Method

1. **Parallel action candidates:** flow-matching head에서 독립 noise로 $N=10$개, 길이 $H=16$의 chunk를 만든다. 실제로는 candidate 0의 action만 실행한다.
2. **Calibrated disagreement:** translation·rotation Gaussian entropy와 gripper binary entropy를 성공한 development rollout의 empirical CDF로 정규화하고, channel 최대값 $u_j$를 step 비용으로 쓴다.
3. **Event weighting:** gripper switch 주변과 작은 translation에는 가중치 $w_j$를 더해 grasp·release와 정밀 조작 구간에서 더 보수적으로 replan한다.
4. **Interaction HSMM:** gripper width, end-effector vertical motion·velocity, wrist token similarity와 stage duration으로 holding/empty-grasp를 포함한 posterior를 갱신하고 unresolved mismatch evidence $e_t$를 계산한다.
5. **Budgeted horizon:** $R(h;e_t)=\sum_{j=1}^{h}(w_ju_j+\lambda e_tm_j)$가 budget $B$ 안인 가장 긴 prefix를 택하되, 너무 작은 motion을 반복하지 않도록 motion-based lower bound를 둔다. evidence가 커지면 lower bound를 완화해 빠르게 다시 본다.

아래 그림을 고른 이유는 candidate disagreement만 계산하는 경로와 실제 상호작용 feedback을 추적하는 경로가 마지막 horizon budget에서 어떻게 합쳐지는지 한눈에 보여 주기 때문이다.

# 핵심 그림

![RGB와 언어에서 여러 action chunk를 생성하고 candidate 불일치와 HSMM 상호작용 evidence를 결합해 실행 horizon을 고르는 IGAC 구조](/papers/assets/vla/how-far-next-interaction-guided-action-chunking/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.5, Algorithm 1](https://arxiv.org/html/2612.16123#S3). 캡션: frozen VLA가 만든 parallel candidate의 step별 uncertainty와, gripper·proprioception·wrist-view를 누적한 interaction evidence가 budgeted prefix selector에서 만나 실행 길이 $h^*$를 결정한다.
>
> 입력은 RGB·instruction·proprioception이다. 위 경로는 후보 사이 entropy를 calibration하고 grasp event 주변에 가중치를 주며, 아래 경로는 HSMM stage와 duration으로 empty-grasp 같은 mismatch를 추적한다. selector는 candidate 0의 action 값을 수정하지 않고 앞 $h^*$개만 실행한다. 실행 결과가 다음 HSMM posterior와 replanning 시점을 바꾸는 feedback loop가, prediction signal만 쓰는 기존 adaptive horizon과의 핵심 차이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)     |         IGAC |            비교 기준 |    차이 | 출처    |
| ---------------------------------- | -----------: | -------------------: | ------: | ------- |
| GR00T N1.5, LIBERO 4-suite 평균    |         93.2 |  default $h=16$ 90.9 |  +2.3%p | Table 1 |
| GR00T N1.5, RoboCasa weighted 평균 |         61.9 |  default $h=16$ 57.6 |  +4.3%p | Table 1 |
| pi0.5, LIBERO 4-suite 평균         |         97.0 |   vanilla $h=5$ 96.3 |  +0.7%p | Table 3 |
| 실제 PiPER 3-task 평균, 60회       | 80.0 (48/60) | vanilla 65.0 (39/60) | +15.0%p | Table 4 |
| LIBERO-Pro x0.4, pi0.5             |         11.0 |          vanilla 9.5 |  +1.5%p | Table 2 |

실제 평균에서 AutoHorizon은 78.3%(47/60)로 IGAC와 한 번의 성공 차이뿐이다. simulation에서도 AutoHorizon의 RoboCasa 평균 62.1%가 IGAC 61.9%보다 0.2%p 높고, AAC는 LIBERO-Long에서 90.0%로 IGAC 89.8%를 앞선다. 따라서 모든 task group에서 일관된 우위라기보다, interaction feedback이 필요한 grasp·object manipulation 구간에서 이득이 집중된다. 계산 비용도 H100 기준 GR00T 한 번 69.0 ms에서 IGAC 177.5 ms로 2.57배 늘어난다.

# Limitations / Discussion

HSMM emission과 duration은 성공한 development episode에 의존하며, empty-grasp visual prior·slip probability·threshold 일부는 수동 설정이다. 실제 실험은 3 tasks, 20 trials씩이며 AutoHorizon과 차이가 한 번의 성공뿐이다. $N=10$ parallel sampling과 별도 wrist encoding은 per-call latency를 늘리므로 더 적은 inference call이 곧 더 빠른 end-to-end 실행을 뜻하지 않는다. candidate가 모두 잘못됐을 때 IGAC는 action 값을 고치지 못하고, 언제 다시 계획할지만 조절한다.

# 내가 이해한 핵심

chunk 길이는 policy의 고정 hyperparameter가 아니라 **관측을 다시 사야 하는 시점**이다. IGAC의 핵심은 uncertainty가 낮다는 사실을 성공의 증거로 착각하지 않고, 실제 grasp와 holding이 진행됐는지를 별도 state estimator로 확인한 뒤 그 관측 비용을 결정하는 데 있다.

# 다음에 연결해서 읽을 논문

- [GeoAAC](https://arxiv.org/abs/2609.20776): denoising trajectory geometry로 horizon을 정하는 adaptive chunking
- [AAC](https://arxiv.org/search/?query=Adaptive+Action+Chunking&searchtype=all): candidate entropy 기반 adaptive horizon
- [AutoHorizon](https://arxiv.org/search/?query=AutoHorizon+Vision-Language-Action&searchtype=all): action self-attention 기반 horizon 선택
- [RTC](https://arxiv.org/search/?query=Real-Time+Execution+of+Action+Chunking+Flow+Policies&searchtype=all): action 생성과 실행을 겹치는 asynchronous chunking
