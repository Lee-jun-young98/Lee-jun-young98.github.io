---
title: "BEE: Intervention-Adaptive Real-World Reinforcement Learning with Vision-Language-Action Models"
date: 2026-09-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
  - "Reinforcement Learning"
  - "Human-in-the-Loop"
venue: "확인 필요"
authors: "Weihui Zhao, Xiaohan Yan, Zunian Wan, Xuan Du, Zhaozhan Chi, Jianbo Mao, Ruipu Wu, Rushuai Yang, Houlin Li, Shukai Yang, Jing Wu, Yuxiang Yan, Yongcheng Liu, Chuankang Li, Guanghui Ren, Wei Shan, Maoqing Yao"
paper: "https://arxiv.org/abs/2609.27450"
code: ""
project: ""
---

# 한 줄 요약

BEE는 사람의 개입을 그대로 모방하지 않고 액션 차원별 교정 일관성을 추정해 RL 제약의 강도로 바꾸며, frozen VLA의 장기 과업 능력을 유지한 채 정밀 조작을 개선한다.

# 논문 정보

- 제목: BEE: Intervention-Adaptive Real-World Reinforcement Learning with Vision-Language-Action Models
- 저자: Weihui Zhao 외 16명
- 발표: 확인 필요
- 링크: [arXiv](https://arxiv.org/abs/2609.27450), [HTML](https://arxiv.org/html/2609.27450)
- 코드/프로젝트: 공개 링크 확인 필요
- 키워드: VLA, real-world reinforcement learning, human intervention, residual policy, uncertainty-aware constraint

# 핵심 아이디어

사람의 교정은 모든 액션 축에서 같은 신뢰도를 갖지 않는다. 예를 들어 삽입 작업에서 위치 축의 교정은 반복적으로 일관될 수 있지만 회전이나 gripper 축은 상황에 따라 달라질 수 있다. BEE는 이 차이를 무시하고 개입 액션 전체를 동일하게 모방하는 대신, VLA 제안과 사람 액션 사이의 residual 분포를 Correction Model로 학습한다.

예측된 평균은 정책이 따라야 할 교정 중심이 되고, 차원별 분산은 제약의 폭이 된다. 일관된 축에서는 residual policy를 사람 교정 가까이에 묶고, 불확실한 축에서는 RL이 더 높은 return을 찾도록 자유를 준다.

# VLA 관점에서 중요한 이유

VLA를 전면 미세조정하지 않고 frozen proposal과 내부 latent를 재사용하면서, 실제 배포 현장에서 필요한 소량의 사람 개입을 효율적으로 정책 개선에 연결한다. 특히 의미·장기 계획은 pretrained VLA가 담당하고, 성공을 좌우하는 millimeter-level 마지막 구간은 residual RL이 보정하는 역할 분담이 실용적이다.

또한 intervention을 정답 action이 아니라 정책 최적화의 안전한 feasible region에 관한 증거로 해석한다. 이는 사람의 교정이 불완전하거나 다봉적일 수 있는 실제 로봇 학습에서 단순 behavior cloning보다 적합한 관점이다.

# Robot / Embodied Setting

- 실로봇 과업: Phone Charging, Snack Hanging, Cloth Aligning
- 시뮬레이션: LIBERO-PRO Bowl Placing
- 과업 길이: 실로봇 기준 약 30~60초, 30 Hz에서 900~1,800 control steps
- 정책: frozen VLA와 latent extractor, chunk-level residual actor-critic
- 비교: Base Policy, RLT, DSRL; 동일 online robot-data budget
- 평가 지표: 성공률과 사람 개입률

# Method

Frozen VLA는 action proposal과 내부 feature latent를 출력한다. Residual Policy는 이 proposal에 더할 action chunk residual을 예측하며, critic은 chunk 단위 return을 학습한다. 사람 개입이 발생하면 원래 VLA proposal을 버리지 않고 사람 액션과 함께 저장해 correction residual을 구성한다.

Correction Model은 상태와 VLA proposal을 조건으로 차원별 Gaussian residual 분포를 예측한다. 평균 residual을 더한 액션을 제약 중심으로 삼고, 역분산으로 가중한 Mahalanobis 거리를 정책 제약으로 사용한다. 상태별 Lagrange multiplier가 return 최대화, VLA anchor, 사람 교정 제약의 균형을 primal-dual 방식으로 조절한다.

# 핵심 그림

![BEE에서 frozen VLA의 제안과 잠재 토큰, 사람 교정 모델, 잔차 정책 및 차원별 불확실성 제약이 연결되는 전체 구조](/papers/assets/vla/bee-intervention-adaptive-real-world-reinforcement-learning-with-vision-language-action-models/bee-figure-1-overview.png)

> **그림 1. BEE 전체 아키텍처와 평가 과업.** 원문 Figure 1을 사용했다. 이 그림은 BEE의 핵심인 `frozen VLA → 교정 분포 → 불확실성 가중 제약 → residual action` 흐름을 한 장에서 보여 주므로, 실험 장면만 있는 Figure 2보다 방법론을 이해하는 데 적합하다. 출처: [BEE 원문 Figure 1](https://arxiv.org/html/2609.27450#S0.F1), CC BY 4.0.

입력 단계에서 RGB 관측·언어 지시·proprioception을 받은 frozen VLA는 action proposal $\tilde{\mathbf{a}}_t$를 만들고, 내부 feature extractor는 latent token과 robot state를 결합해 RL state $\mathbf{s}_t$를 만든다. 사람 개입이 발생한 학습 데이터에서는 Correction Model $q_\phi$가 proposal 대비 교정 residual의 평균 $\mu_\phi$와 차원별 분산 $\sigma_\phi^2$를 예측한다. Residual Policy $\pi_\theta$는 proposal을 수정하되, critic $Q_\psi$가 주는 return 신호, VLA anchor, 그리고 상태별 Lagrange multiplier $\lambda_\omega(\mathbf{s}_t)$가 곱해진 Mahalanobis 제약 $\rho_\phi$를 함께 최적화한다.

학습 때는 사람 교정으로 Correction Model을 갱신하고 off-policy actor-critic을 최적화하지만, 추론 때는 사람 개입과 exploration noise를 끄고 frozen VLA 위의 Residual Policy만 실행한다. 기존 RLT가 개입 action을 proposal 대신 저장해 일괄적으로 모방하는 것과 달리, BEE는 원래 proposal을 보존한다. 그 결과 일관된 교정 축은 좁게 묶고 분산이 큰 축은 RL 탐색에 더 열어 두는 것이 구조적 차이다.

# Experiments / Results

네 과업 평균 성공률은 BEE 91.2%, RLT 57.5%, DSRL 42.1%, Base Policy 38.8%였다. BEE는 Phone Charging 100%, Snack Hanging 85%, Cloth Aligning 90%, Bowl Placing 90%를 기록했다. 실로봇 평균 사람 개입률도 RLT보다 낮았다.

## 주요 실험 결과

| 로봇 / 태스크 / 지표 (단위, ↑/↓)        |          BEE |        비교 기준 |    차이 | 출처                                               |
| --------------------------------------- | -----------: | ---------------: | ------: | -------------------------------------------------- |
| 4개 과업 평균 성공률 (%, ↑)             |        91.2% |        RLT 57.5% | +33.7%p | [Table I](https://arxiv.org/html/2609.27450#S5.T1) |
| Snack Hanging 전체 과업 성공률 (%, ↑)   |  85.0 ± 0.0% |  RLT 21.7 ± 5.8% | +63.3%p | [Table I](https://arxiv.org/html/2609.27450#S5.T1) |
| LIBERO-PRO Bowl Placing 성공률 (%, ↑)   | 90.0 ± 13.2% | RLT 76.7 ± 17.6% | +13.3%p | [Table I](https://arxiv.org/html/2609.27450#S5.T1) |
| 실로봇 3과업 평균 개입률 (%, ↓, 재계산) |        31.5% |        RLT 56.5% | -25.0%p | Table I의 Phone/Snack/Cloth 값을 단순 평균         |

Table I은 모든 방법을 약 20개의 사전 수집 교정 에피소드와 과업별 고정 online episode 수로 맞춘 robot-data budget에서 비교한다. 성공률은 과업별 20회 평가를 세 라운드 반복한 평균이며, Phone Charging과 Cloth Aligning은 정밀 구간 성공률, Snack Hanging과 Bowl Placing은 전체 과업 성공률이다. 따라서 서로 다른 평가 범위의 수치를 한 태스크처럼 직접 비교하지 않고, 위 표에서는 같은 태스크·같은 지표의 BEE와 RLT만 대조했다. 네 과업 평균에서 BEE는 RLT보다 **33.7%p** 높고, 실로봇 세 과업의 개입률 단순 평균은 **25.0%p** 낮아 성공률 향상이 더 많은 사람 조작에 기대지 않았음을 보여 준다.

# Limitations / Discussion

사람 개입이 여전히 필요하고, Correction Model의 분산이 실제 신뢰도를 잘 반영하려면 충분하고 대표적인 intervention이 필요하다. 평가는 세 실로봇 과업과 하나의 시뮬레이션 과업에 한정되며, 다른 embodiment나 장기간 계속 학습에서의 안정성은 확인되지 않았다.

비교는 동일 online-data budget에 맞췄지만 초기 VLA 품질, 사람이 개입하는 기준, 조작자의 숙련도에 따라 결과가 달라질 수 있다. 차원별 대각 Gaussian은 action 간 상관관계나 여러 개의 타당한 교정 모드를 충분히 표현하지 못할 수 있다.

# 내가 이해한 핵심

사람의 교정은 복사해야 할 답안이 아니라 "어느 방향은 확실히 틀렸고 어느 방향은 여러 해답이 가능하다"는 구조화된 피드백이다. BEE의 핵심은 이 신뢰도 구조를 VLA 위의 RL 탐색 공간에 직접 반영한 것이다.

# 다음에 연결해서 읽을 논문

- RLT: frozen VLA proposal 위에서 chunk-level RL을 수행하는 기반 인터페이스
- DSRL: VLA의 latent noise space를 탐색하는 online RL 접근
- HIL-SERL / SiLRI: 사람 개입과 불확실성 제약을 활용하는 실로봇 RL
- HIL-UMI: VLA post-training용 human-in-the-loop 데이터 수집
