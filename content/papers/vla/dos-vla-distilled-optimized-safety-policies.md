---
title: "DoS-VLA: Distilling Optimized Safety Policies into VLA Models"
date: 2026-12-12
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin, Jiabin Lou, Jie Luo, Zhaoxin Fan, Wenjun Wu"
paper: "https://arxiv.org/abs/2612.17024"
code: ""
project: ""
thumbnail: "/papers/assets/vla/dos-vla-distilled-optimized-safety-policies/architecture.svg"
---

# 한 줄 요약

DoS-VLA는 privileged geometry와 CBF-QP로 안전하면서 task를 진전시키는 teacher를 만든 뒤 그 실행 action을 pi0.5 student에 증류해, SafeLIBERO safe success를 강한 외부 baseline SafeDojo의 51.44%에서 66.94%로 높인다.

# 논문 정보

- 제목: DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models
- 저자: Diyuan Hou, Yifan Tang, Zhicheng Li, MingMing Yu, Yuxin Lin, Jiabin Lou, Jie Luo, Zhaoxin Fan, Wenjun Wu
- 발표: 확인 필요 (arXiv v1, 2026-12-10)
- 링크: [arXiv](https://arxiv.org/abs/2612.17024) · [HTML](https://arxiv.org/html/2612.17024)
- 코드/프로젝트: 공개 확인 필요
- 키워드: safe VLA, control barrier function, privileged teacher, policy distillation, event-aware flow matching, SafeLIBERO

# 핵심 아이디어

runtime safety filter가 nominal VLA action을 가장 조금 바꾸는 데만 집중하면 obstacle 앞에서 안전하게 멈출 수는 있어도 task를 계속 진전시킬 방향은 주지 못한다. DoS-VLA의 teacher는 approach/grasp, lift, transport, place 단계별 geometric goal을 만들고, SAC policy가 task context에 따라 goal guidance strength $\lambda_t$를 조절한다. CBF-QP는 nominal action과 goal direction을 따르되 collision constraint를 만족하는 action을 낸다. 성공하고 collision이 없었던 teacher rollout만 모아 safety intervention과 stage transition을 더 자주 sampling하고, 실행된 prefix를 flow-matching VLA에 증류한다.

# VLA 관점에서 중요한 이유

안전을 deployment-time shield 하나로 남겨 두지 않고 **안전 제약 아래에서도 task를 진전시키는 행동 분포**를 student 내부로 옮긴다. teacher는 object pose, contact, explicit stage, online QP를 사용하지만 student는 RGB, language, proprioception만으로 바로 action chunk를 낸다. 특히 collision avoidance rate(CAR)만 높이는 것과 task를 collision 없이 끝내는 safe success rate(SSR)를 구분해, 보수적인 정지가 곧 유용한 안전이 아님을 보여 준다.

# Robot / Embodied Setting

주 평가는 SafeLIBERO의 7-DoF Franka Emika Panda simulation이다. LIBERO Spatial, Goal, Object, Long에서 각 4 tasks를 뽑고 obstacle이 target 근처인 Level I과 경로상에 있는 Level II를 구성해 총 32 task-level configuration을 만든다. configuration마다 별도 policy를 학습하며 Table 1은 총 1,600 closed-loop episodes를 포함한다. 실제 AgileX Cobot Magic의 weighing-boat placement와 solution pouring은 정성 비교만 제공한다.

# Method

1. **Stage-conditioned task guide:** privileged object pose와 grasp contact로 approach/grasp→lift→transport→place 단계를 추적하고 end-effector goal displacement를 만든다.
2. **Adaptive guidance:** SAC actor가 5 control step마다 $\lambda_t\in[0,1]$을 고른다. reward는 첫 collision -10, safe success +10, 매 step -0.01이며 nominal VLA는 freeze한다.
3. **CBF-QP teacher:** nominal action 보존과 $\lambda_t$로 가중한 goal progress를 objective에 넣고, geometric CBF constraint 안에서 매 control step action을 projection한다.
4. **Filtered demonstrations:** 6,249 teacher rollout 중 task를 성공하고 기록된 safety violation이 없는 3,201개만 유지하며 실제 실행 prefix와 event score를 저장한다.
5. **Event-aware flow matching:** CBF correction이 크거나 stage가 바뀌는 query를 더 자주 뽑는다. pi0.5 Gemma 300M action expert에 rank-32 LoRA만 3,000 update하고, 실행되지 않은 step은 loss에서 mask한다.
6. **Deployment:** student는 workspace/wrist RGB, instruction, proprioception으로 10-action chunk를 예측하고 최대 5 action을 실행한다. privileged geometry, stage tracker, SAC guide, QP는 필요 없다.

아래 그림을 고른 이유는 privileged teacher가 데이터를 만드는 학습 경로와, geometry·QP 없이 동작하는 student 배포 경로를 명확히 분리해 보여 주기 때문이다.

# 핵심 그림

![Privileged stage goal과 adaptive guidance를 CBF-QP에 넣어 안전 teacher action을 만들고 event-aware flow matching으로 VLA student에 증류하는 DoS-VLA 구조](/papers/assets/vla/dos-vla-distilled-optimized-safety-policies/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1, §3.1–3.3, Algorithm 1](https://arxiv.org/html/2612.17024#S3). 캡션: frozen pi0.5 action, stage-conditioned geometric goal, SAC guidance weight를 CBF-QP가 결합해 teacher trajectory를 만들고, 성공·무충돌 episode의 안전 개입 구간을 강조해 deployable student를 학습한다.
>
> 학습 때는 RGB·language·proprioception 외에 object geometry와 contact를 사용해 stage goal과 safety constraint를 만든다. $\lambda_t$는 task-directed motion의 세기를 조절하고 CBF는 candidate를 feasible set에 projection한다. student는 teacher가 실제 실행한 prefix만 모방한다. 추론 때는 왼쪽 privileged branch 전체를 버리고 RGB·language·proprioception→student VLA→action chunk 경로만 남는 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 SafeLIBERO 설정 / 지표 (%, ↑)     |   DoS-VLA student |                      비교 기준 |     차이 | 출처     |
| -------------------------------------- | ----------------: | -----------------------------: | -------: | -------- |
| 32 configuration, SSR                  |             66.94 |                 SafeDojo 51.44 | +15.50%p | Table 1  |
| 32 configuration, TSR                  |             81.00 |                 SafeDojo 60.75 | +20.25%p | Table 1  |
| Object suite, SSR                      |             81.00 |                 SafeDojo 52.25 | +28.75%p | §4.2     |
| distillation ablation, SSR             | event-aware 66.94 |                  uniform 64.50 |  +2.44%p | Figure 6 |
| guidance ablation, Level I Spatial SSR |    adaptive 62.50 | best fixed $\lambda=0.1$ 57.50 |  +5.00%p | Figure 3 |

student는 1,600회 중 1,071회를 collision 없이 성공했다. 다만 AEGIS의 CAR은 85.00%로 student 72.94%보다 높다. AEGIS의 TSR은 32.75%, SSR은 29.50%에 그쳐, 충돌을 피하는 비율만 높이고 task progress를 막는 보수성이 드러난다. event-aware student도 adaptive teacher보다 SSR은 +2.69%p, TSR은 +8.00%p 높지만 CAR은 teacher 81.06%보다 8.12%p 낮다. 즉 safe completion 향상이 모든 collision avoidance 지표의 향상을 뜻하지는 않는다.

# Limitations / Discussion

SafeLIBERO의 known geometry와 contact로 teacher를 만들고 32 configuration마다 별도 SAC teacher와 student를 학습하므로 새 scene·task로의 일반화는 검증되지 않았다. 실제 robot은 두 task의 정성 사례뿐이고 trial 수나 aggregate metric이 없다. CBF 보장은 모델링과 QP feasibility 조건에 의존하며, perception uncertainty와 latency가 있는 실제 환경에서 같은 안전성을 보장하지 않는다. student는 online shield를 제거하므로 teacher보다 CAR이 낮고, 예측하지 못한 obstacle에 대한 hard constraint도 없다.

# 내가 이해한 핵심

이 논문의 안전은 “절대 부딪히지 않게 action을 자른다”가 아니라 “제약 때문에 원래 길이 막혔을 때도 다음 subgoal로 갈 detour를 가르친다”에 가깝다. privileged controller를 상시 붙이는 대신, 안전 개입이 일어나는 드문 transition을 데이터 분포에서 증폭해 VLA의 기본 행동으로 만든 것이 핵심이다.

# 다음에 연결해서 읽을 논문

- [AEGIS](https://arxiv.org/search/?query=AEGIS+SafeLIBERO&searchtype=all): minimum-deviation CBF runtime filter와 SafeLIBERO
- [SafeDojo](https://arxiv.org/search/?query=SafeDojo+vision-language-action&searchtype=all): world-model 기반 constrained RL 비교 기준
- [SafeVLA](https://arxiv.org/search/?query=SafeVLA+constrained+reinforcement+learning&searchtype=all): policy-level safety alignment
- [HapticVLA](https://arxiv.org/search/?query=HapticVLA&searchtype=all): privileged tactile information을 vision-only student로 옮기는 distillation
