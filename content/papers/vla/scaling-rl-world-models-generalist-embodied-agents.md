---
title: "Scaling RL in World Models for Generalist Embodied Agents"
date: 2026-12-23
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng, Yucheng Wang, Guanghao Li, Juncheng Mu, Heyuan Yao, Yang Yu, Ceyuan Yang, Qian Wang"
paper: "https://arxiv.org/abs/2612.35592"
code: ""
project: "https://mbrl-scaling.org/"
thumbnail: "/papers/assets/vla/scaling-rl-world-models-generalist-embodied-agents/architecture.svg"
---

# 한 줄 요약

Omni 기반 세계모델, 에이전트가 만든 1,024개 manipulation task, VLM reward와 PPO를 결합해 실제 로봇을 매 업데이트마다 쓰지 않고도 228개 미학습 실제 task 성공률을 41.58%에서 70.70%로 높였다.

# 논문 정보

- 제목: Scaling Reinforcement Learning in World Models for Generalist Embodied Agents
- 저자: Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng, Yucheng Wang, Guanghao Li, Juncheng Mu, Heyuan Yao, Yang Yu, Ceyuan Yang, Qian Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-21)
- 링크: [arXiv](https://arxiv.org/abs/2612.35592) · [PDF](https://arxiv.org/pdf/2612.35592)
- 코드/프로젝트: [공식 프로젝트](https://mbrl-scaling.org/) · 코드 공개 확인 필요
- 키워드: model-based reinforcement learning, world model, VLA, PPO, task scaling, real-robot generalization

# 핵심 아이디어

핵심 질문은 세계모델 안의 RL task 수를 늘리면 보지 못한 실제 로봇 task까지 좋아지는가이다. 저자들은 사람 egocentric video, UMI, 실제 양팔 로봇 trajectory로 통합 멀티모달 모델 Omni를 action-conditioned multi-view 세계모델로 맞춘다. 이어 VLM agent가 로봇 영상에서 task를 쓰고 초기 장면을 image editing으로 늘린 뒤, 장면과 rollout을 검증한다. VLA는 이 고정된 세계모델에서 병렬 rollout을 모으고 VLM rubric reward로 PPO 학습된다.

# VLA 관점에서 중요한 이유

기존 VLA RL은 실제 로봇 rollout 비용 때문에 task 수가 작거나, simulator의 시각·물리 간극을 감수한다. 이 논문은 **생성 세계모델을 1,024-task 상호작용 환경으로 쓰고 실제 로봇은 unseen 평가에만 사용**해 task diversity의 scaling 효과를 직접 측정한다. 같은 SFT에서 시작한 채 16→64→256→1,024 task로 늘릴 때 실제 성공률이 단조 증가한 결과는 VLA post-training에서 모델 크기뿐 아니라 상호작용 task의 폭이 중요한 scaling axis임을 보여준다.

# Robot / Embodied Setting

관측은 head camera 한 장과 양쪽 wrist camera 두 장이며, action chunk는 양팔 delta end-effector pose와 gripper command다. 세계모델은 세 view를 하나의 canvas로 함께 생성한다. RL pool은 최대 1,024 task와 task당 16개 초기 장면, 총 16,384 scene이며 grasp, handover, place, insert, stack, push 등 18개 skill을 포함한다. 최종 평가는 학습 pool과 겹치지 않는 228개 실제 양팔 manipulation task를 policy당 task별 5회 수행한다.

# Method

1. **Action-conditioned Omni world model:** robot action을 기존 vocabulary의 discrete token으로 바꾸고, interleaved observation-action history에서 다음 세 camera view를 autoregressive하게 예측한다. 사람 영상은 물체·동작 범위를, UMI와 실패 trajectory는 장면·failure 범위를, 실제 로봇 데이터는 embodiment를 맞춘다.
2. **Agent-driven task construction:** VLM agent가 기록된 robot video에서 가능한 task를 grounding하고, image editing으로 초기 물체·배경·배치를 다양화하며 설명도 함께 갱신한다. 별도 agent가 장면 유효성과 세계모델 rollout 가능성을 검사한다.
3. **Closed-loop imagination:** frozen world model $p_\phi$가 현재 history와 VLA action chunk에서 다음 관측을 생성한다. policy와 세계모델을 번갈아 호출해 물리 로봇 없이 다수 task의 closed-loop trajectory를 병렬 수집한다.
4. **Rubric reward + PPO:** task별 completion criterion을 VLM reward model이 판정하고, autoregressive VLA $\pi_\theta$를 PPO로 갱신한다. task pool이 커질수록 round당 rollout도 256, 1,024, 4,096, 16,384로 비례시켜 task당 budget은 유지한다.
5. **고정 세계모델:** RL 동안 세계모델은 업데이트하지 않는다. 따라서 성능 향상은 더 큰 task/scene pool에서 policy가 얻은 경험에 귀속되지만, 동시에 model exploitation 위험도 남는다.

# 핵심 그림

![세 종류의 데이터로 Omni 세계모델을 학습하고 에이전트가 task와 장면을 만든 뒤 VLA를 세계모델 rollout과 VLM reward로 PPO 학습하는 전체 구조](/papers/assets/vla/scaling-rl-world-models-generalist-embodied-agents/architecture.svg)

> Figure 1과 §3–5를 바탕으로 재구성. 출처: [논문 PDF Figure 1](https://arxiv.org/pdf/2612.35592#page=2). 캡션: 세계모델 학습 → task/scene 구축 → imagination rollout과 PPO로 이어지는 대규모 model-based VLA RL 파이프라인.
>
> 실제 장면보다 **데이터·task 생성·RL이 어떻게 닫힌 학습 파이프라인을 이루는지**가 기여를 가장 잘 설명하므로 전체 구조를 골랐다. 학습 단계에서는 세 데이터원이 Omni를 실제 embodiment에 맞추고, agent가 1,024개 task와 16,384개 초기 장면을 만든다. RL 단계에서는 frozen 세계모델이 VLA action 뒤의 세 view를 생성하고 VLM rubric이 reward를 주며 PPO만 policy를 갱신한다. 실제 로봇은 이 루프 밖에서 unseen generalization을 평가한다.

# Experiments / Results

## 주요 실험 결과

| 평가 설정 / 지표 (단위, ↑/↓)                     |               제안 설정 |          비교 기준 |            차이 | 출처              |
| ------------------------------------------------ | ----------------------: | -----------------: | --------------: | ----------------- |
| 228개 unseen 실제 task 평균 성공률 (%, ↑)        | 1,024-task RL **70.70** |          SFT 41.58 |        +29.12%p | Figure 8(a)       |
| 228개 unseen 실제 task 평균 성공률 (%, ↑)        | 1,024-task RL **70.70** |  256-task RL 66.23 |         +4.47%p | Figure 8(a)       |
| shared 105-task WM validation 성공률 (%, ↑)      | 1,024-task RL **64.82** |  256-task RL 58.41 |         +6.41%p | Figure 8(c), §6.3 |
| 실제 task 성공 완료 시간 감소 (%, ↓)             | 1,024-task RL **-40.5** |                SFT | 40.5% 상대 감소 | §6.4              |
| 세계모델–실제 전체 policy 성공률 Pearson $r$ (↑) |                **0.99** |                  - |               - | Figure 6(a)       |
| world model chunk inference time (s, ↓)          |           Omni **3.97** | Cosmos3 Nano 11.06 | -7.09 s (2.79×) | Table 1           |

Figure 8의 실제 성공률은 다섯 policy 모두 같은 228개 unseen task에서 task당 5회 평가한 값이라 직접 비교할 수 있다. task pool을 늘릴 때 rollout 수를 비례 확대한 점 때문에 이것은 동일 총 compute 비교가 아니라 **동일 task당 rollout budget에서 diversity와 전체 compute를 함께 확장한 결과**다. skill별 상관은 insertion에서 $r=-0.651$, straightening에서 $r=0.342$로 낮아 전체 $r=0.99$만으로 물리 fidelity를 과대평가하면 안 된다.

# Limitations / Discussion

세계모델은 미세 contact, reachability, 안정성, object persistence를 틀릴 수 있고 긴 rollout에서 오차가 누적된다. 실제로 insertion과 straightening은 세계모델–실제 상관이 약하며, 고정된 모델 안에서만 PPO를 하면 policy가 이런 오류를 이용할 가능성이 있다. agent rollout 검사는 명백한 artifact를 거르지만 모든 transition의 물리 타당성을 보장하지 않는다. 또한 pool 크기와 총 rollout compute가 함께 커져 task diversity만의 순수 효과를 완전히 분리하지는 못한다. 저자들이 제안하듯 실제 on-policy 실패·성공 trajectory로 세계모델을 반복 보정하는 폐루프가 다음 단계다.

# 내가 이해한 핵심

이 논문의 scaling law는 파라미터가 아니라 **세계모델 안에서 서로 다른 실패와 목표를 얼마나 많이 경험하는가**에 있다. 좋은 생성 모델 하나만으로 끝나는 것이 아니라, task를 만들고 장면을 다양화하고 보상을 판정하는 agentic data engine이 있어야 상상 rollout이 실제 VLA 일반화로 이어진다.

# 다음에 연결해서 읽을 논문

- [Genie Envisioner](https://arxiv.org/abs/2508.05635): visual world model 안에서 robot policy를 학습하는 선행 계열
- [World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922): 영상과 action을 함께 생성하는 WAM 관점
- [Find Something You Can't Do](https://arxiv.org/abs/2610.10702): agent가 실제 로봇의 학습 task를 발굴하는 self-improvement
- [Dyna](https://doi.org/10.1007/BF00992696): learned model의 simulated experience로 policy를 개선하는 고전적 출발점
