---
title: "KA-VLA: Kinematics-Aware Cross-Embodiment Transfer"
date: 2026-12-15
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Bing Huang, Xin Deng, Liulong Ma, Yunfan Fu, Bo Li, Yu Zhu, Yusheng Mu"
paper: "https://arxiv.org/abs/2612.22208"
code: ""
project: ""
thumbnail: "/papers/assets/vla/ka-vla-kinematics-aware-cross-embodiment-transfer/architecture.svg"
---

# 한 줄 요약

KA-VLA는 robot morphology를 Product-of-Exponentials(POE) 기반 joint token으로 사전학습해 VLA에 조건으로 넣고, target robot demonstration 없이 X-RoboTwin held-out embodiment 성공률을 $\pi_{0.5}$의 54.3%에서 64.3%로 높인다.

# 논문 정보

- 제목: KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer
- 저자: Bing Huang, Xin Deng, Liulong Ma, Yunfan Fu, Bo Li, Yu Zhu, Yusheng Mu
- 발표: 확인 필요 (arXiv v1, 2026-12-14)
- 링크: [arXiv](https://arxiv.org/abs/2612.22208) · [HTML](https://arxiv.org/html/2612.22208)
- 코드/프로젝트: 공개 링크 미확인
- 키워드: cross-embodiment transfer, robot morphology, kinematics, Product of Exponentials, flow matching

# 핵심 아이디어

같은 task라도 joint axis, link geometry, DoF가 달라지면 joint state와 end-effector motion의 관계가 달라진다. KA-VLA는 이 관계를 task demonstration에 암묵적으로 맡기지 않고, 여러 synthetic arm의 POE parameter와 joint state에서 forward kinematics(FK), Jacobian, differential inverse kinematics(IK)를 복원하도록 structure encoder를 먼저 학습한다. 이후 joint별 kinematic token을 image·language prefix에 붙여 flow-matching action expert가 공통 EEF action을 예측하게 한다.

# VLA 관점에서 중요한 이유

일반적인 multi-embodiment VLA는 robot ID나 raw geometry를 조건으로 주거나 많은 embodiment demonstration을 공동 학습한다. KA-VLA는 **물리 구조를 이해하는 representation 자체를 action data와 분리해 사전학습**하고, canonical EEF action interface와 결합한다. 따라서 target robot의 policy demonstration을 쓰지 않아도 source robot에서 배운 manipulation pattern을 target kinematics에 맞게 해석할 수 있는지 직접 시험한다.

# Robot / Embodied Setting

Stage 1은 2–7 DoF synthetic serial arms에서 POE screw axis, home pose, joint state를 생성해 kinematic representation을 학습한다. Stage 2는 X-RoboTwin의 Franka, UR5e, Jaka, Aloha-AgileX 등 multi-embodiment manipulation data를 사용한다. 핵심 평가는 Aloha-AgileX를 downstream adaptation에서 제외한 네 source robot 학습 후, held-out Aloha-AgileX의 14 tasks를 task당 10회씩 총 140 trials 평가하는 설정이다. 실제 로봇 평가는 없다.

# Method

1. **POE canonicalization:** serial chain을 joint screw $\xi_j$와 home end-effector pose $M$으로 표현하고, base/world frame 차이를 줄인 canonical geometry를 joint 단위 입력으로 만든다.
2. **Stage 1 kinematic pretraining:** shared StructureEncoder와 joint-state projection이 joint token을 만든다. FK branch는 pose와 Jacobian column을 복원하고, differential-IK branch는 target relative pose를 받아 joint update를 예측한다. analytic FK가 업데이트 결과도 감독한다.
3. **Stage 2 morphology-conditioned VLA:** pretrained StructureEncoder는 고정하고 adapter와 policy를 학습한다. image·language·kinematic token이 prefix를 이루고, $\pi_{0.5}$ 계열 flow-matching expert가 EEF pose와 gripper action chunk를 생성한다.
4. **공통 action interface:** embodiment별 joint action 대신 현재 flange 기준 EEF target을 예측해, 구조 정보는 token에 담고 task-level motion pattern은 여러 robot이 공유하도록 분리한다.

아래 그림을 고른 이유는 synthetic kinematic supervision이 어떤 모듈을 거쳐 실제 VLA action generation에 전달되는지, 학습 1·2단계를 한 흐름으로 보여 주기 때문이다.

# 핵심 그림

![Synthetic POE kinematic pretraining으로 만든 joint token이 image와 language prefix에 결합되어 flow-matching action expert를 조건화하는 KA-VLA 구조](/papers/assets/vla/ka-vla-kinematics-aware-cross-embodiment-transfer/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1–2 및 §3.2–3.4](https://arxiv.org/html/2612.22208#S3). 캡션: Stage 1은 synthetic morphology에서 FK·Jacobian·differential IK를 복원해 StructureEncoder를 학습하고, Stage 2는 이 encoder를 고정한 채 joint-level kinematic token을 VLA prefix에 넣는다.
>
> 입력은 POE geometry·joint state(Stage 1), 그리고 image·instruction·현재 joint state(Stage 2)다. StructureEncoder는 embodiment 구조를 joint token으로 바꾸고 adapter가 VLM dimension에 맞춘다. flow-matching expert는 이 prefix를 보며 공통 EEF action chunk를 낸다. 기존 robot-ID 또는 raw-geometry conditioning과 달리, task action data 전에 analytical kinematics로 representation을 학습한다는 점이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                                | KA-VLA |              비교 기준 |    차이 | 출처    |
| ---------------------------------------------------------------- | -----: | ---------------------: | ------: | ------- |
| X-RoboTwin held-out Aloha-AgileX, 4 source robots, 성공률 (%, ↑) |   64.3 |       $\pi_{0.5}$ 54.3 | +10.0%p | Table 2 |
| 같은 설정 + multi-embodiment mid-training, 성공률 (%, ↑)         |   68.6 | mid-training 없음 64.3 |  +4.3%p | Table 2 |
| 4-source KA-VLA vs target demo를 포함한 5-robot baseline (%, ↑)  |   64.3 |       $\pi_{0.5}$ 60.0 |  +4.3%p | Table 2 |
| Stage-1 pretrained token, 4 source robots, 성공률 (%, ↑)         |   64.3 |           raw POE 52.9 | +11.4%p | Table 3 |
| Stage-1 pretrained token, 4 source robots, 성공률 (%, ↑)         |   64.3 |    random encoder 57.1 |  +7.2%p | Table 3 |

모든 Table 2–3 값은 held-out Aloha-AgileX 14 tasks × 10 trials의 동일 140-trial 평가다. morphology conditioning만으로 76/140에서 90/140 successes로 늘고, mid-training을 더하면 96/140이 된다. raw POE가 baseline보다도 낮은 52.9%라는 결과는 geometry를 제공하는 것보다 kinematic pretraining이 중요함을 보여 준다. 다만 단일 run이며 통계적 유의성은 보고하지 않는다.

# Limitations / Discussion

target policy adaptation에서 Aloha-AgileX demonstration을 제외했지만, 공통 $\pi_{0.5}$ initialization의 사전학습에 target embodiment가 노출됐는지는 확인되지 않아 엄격한 end-to-end zero-shot을 증명하지는 못한다. 평가는 simulation 한 benchmark와 한 held-out robot에 한정되며 실제 robot, mobile base, closed-chain·soft robot은 검증하지 않았다. mid-training 이득도 추가 data·compute와 architecture 효과가 분리되지 않았고 14 tasks 중 4개는 오히려 성능이 감소했다.

# 내가 이해한 핵심

KA-VLA의 핵심은 “robot마다 다른 action space를 하나로 맞춘다”보다 한 단계 앞선다. **관절 구조가 EEF motion을 만드는 법을 먼저 배우고**, manipulation policy에는 그 representation과 공통 EEF 목표만 제공한다. morphology와 task skill을 분리한 representation pretraining이 cross-embodiment VLA의 data efficiency를 높일 수 있다는 주장이다.

# 다음에 연결해서 읽을 논문

- [$\pi_{0.5}$](https://arxiv.org/abs/2504.16054): KA-VLA가 확장한 VLM/action-expert backbone
- [Open X-Embodiment](https://arxiv.org/abs/2310.08864): multi-embodiment robot data와 공통 action interface의 기반
- [RoboMorpher](https://arxiv.org/search/?query=RoboMorpher+robot+morphology&searchtype=all): synthetic morphology tokenizer 사전학습 비교축
- [MorphIK](https://arxiv.org/search/?query=MorphIK+kinematics&searchtype=all): canonicalized kinematic representation 비교축
