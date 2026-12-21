---
title: "Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models"
date: 2026-12-21
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
  - "Flow Matching"
venue: "확인 필요"
authors: "Bofang Jia, Kai Tang, Yingqi Zheng, Wei Xiao, Haichao Liu, Zhenyu Wu, Xinyang Song, Yuquan Xue, Ziwei Wang"
paper: "https://arxiv.org/abs/2612.30686"
code: "https://github.com/BofangJia/Flow-GRO"
project: "https://bofangjia.github.io/Flow-GRO/"
thumbnail: "/papers/assets/vla/flow-gro-conditioned-source-action-head/architecture.svg"
---

# 한 줄 요약

Flow-GRO는 flow-matching VLA의 시작 노이즈를 문맥 조건부 source로 예측하고, 후보 시작점들이 만든 최종 action 오차를 상대 비교해 더 좋은 시작점 쪽으로 source mean을 학습한다.

# 논문 정보

- 제목: Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models
- 저자: Bofang Jia, Kai Tang, Yingqi Zheng, Wei Xiao, Haichao Liu, Zhenyu Wu, Xinyang Song, Yuquan Xue, Ziwei Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-18)
- 링크: [arXiv](https://arxiv.org/abs/2612.30686), [HTML](https://arxiv.org/html/2612.30686v1)
- 코드/프로젝트: [GitHub](https://github.com/BofangJia/Flow-GRO), [Project](https://bofangjia.github.io/Flow-GRO/)
- 키워드: flow-matching VLA, conditioned source, group-relative optimization, action head

# 핵심 아이디어

고정 Gaussian source나 일반 조건부 source는 각 source-to-action 경로를 따로 imitation 학습할 뿐, 같은 관측에서 어느 시작점이 더 정확한 terminal action을 만드는지 직접 비교하지 않는다. Flow-GRO는 source predictor와 action condition을 분리하고, 예측 mean 주변의 antithetic candidate 쌍을 같은 생성기로 전개한다. 후보들의 terminal error를 group-relative weight로 바꿔 source mean만 갱신한다.

Linear path-state matching은 조건부 source와 생성 경로를 함께 감독한다. APOS와 ASA는 action chunk 내부 관계를 모델링하고, Attention Memory는 최근 실행 이력을 action condition에만 제공한다. 후보 그룹은 학습에만 쓰며 추론은 단일 deterministic path다.

# VLA 관점에서 중요한 이유

이 논문은 VLA 성능을 backbone뿐 아니라 action 생성의 **출발 분포** 문제로 본다. 초기 source는 이후 flow 경로 전체를 정하므로 문맥에 맞는 시작점을 고르는 것이 action head의 중요한 설계 축이다. 후보 비교를 배포 시 sampling으로 남기지 않고 하나의 source mean에 압축해 온라인 보상이나 복수 후보 추론 비용 없이 demonstration supervision만으로 최적화한다.

# Robot / Embodied Setting

- 시뮬레이션: LIBERO Spatial, Object, Goal, Long; 태스크당 50회 평가
- 실제 로봇: Franka Research 3, wrist Intel RealSense D405, 외부 Intel RealSense D435
- 실제 과업: attribute grounding, 반복 물체 조작, 정밀 삽입, articulated-object interaction 4종
- 데이터: 실제 과업별 SpaceMouse teleoperation 200 demonstrations
- 평가: seed 3개 × 20 episodes로 과업별 60회; 단일 과업 및 4과업 공동 정책
- action: chunk horizon 8, action dimension 7, source-to-action map 4 steps

# Method

1. VLM context와 robot state로 조건부 source mean과 scale을 예측한다.
2. Linear path-state matching으로 source sample에서 demonstration action까지의 중간 상태와 velocity를 감독한다.
3. 학습 시 mean 주변에 4개 candidate group을 만들고 같은 생성기로 terminal action까지 전개한다.
4. 후보 쌍의 terminal error 차이를 정규화해 source-mean 경로에만 추가 gradient를 준다.
5. 추론 시 candidate group과 GRO를 제거하고 예측 mean에서 단일 경로만 실행한다.

아래 그림은 원 논문 Figure 1과 §3을 바탕으로 재구성했다. 구조 그림을 고른 이유는 Flow-GRO의 핵심 차이가 action을 여러 번 출력하는 데 있지 않고, 학습 중 여러 시작점의 **도착 오차**를 비교해 추론에 쓸 하나의 시작점을 개선하는 데 있기 때문이다.

# 핵심 그림

![관측과 언어에서 조건부 source를 만들고 후보 terminal error 비교로 source mean을 갱신하는 Flow-GRO 구조](/papers/assets/vla/flow-gro-conditioned-source-action-head/architecture.svg)

> 그림 1. Flow-GRO 학습·추론 파이프라인. 원 논문 [Figure 1](https://arxiv.org/html/2612.30686v1#S1.F1)과 §3을 바탕으로 재구성. 이미지·언어·robot state·최근 history가 VLM context와 action condition을 만들고, 학습에서는 source mean 주변 후보의 terminal error로 mean을 갱신한다. 추론에서는 후보 분기 없이 하나의 deterministic path만 사용한다.

Path-state loss는 source 분포와 velocity field를 demonstration에 맞춘다. GRO loss는 같은 조건에서 후보 시작점만 바꾸어 얻은 terminal error의 상대 순위를 source mean에 연결한다. APOS/ASA가 action chunk 내부를 모델링한다면 GRO는 생성 경로가 시작되는 위치를 교정한다.

# Experiments / Results

LIBERO에서 0.5B Flow-GRO는 평균 99.2%를 기록해 같은 크기의 VLA-Adapter-Pro 98.5%보다 0.7%p 높았다. 실제 FR3 네 과업 평균은 64.2%로 가장 강한 비교군 38.3%보다 25.9%p 높았고, 4과업 공동 정책에서도 38.3% 대 24.2%로 $\pi_{0.5}$를 14.1%p 앞섰다.

## 주요 실험 결과

| 평가 설정 / 지표 (성공률 %, ↑)             | Flow-GRO |            비교 기준 |    차이 | 출처    |
| ------------------------------------------ | -------: | -------------------: | ------: | ------- |
| LIBERO 4-suite 평균, 태스크당 50회         |     99.2 | VLA-Adapter-Pro 98.5 |  +0.7%p | Table 3 |
| LIBERO-Long                                |     98.0 |          ResVLA 92.8 |  +5.2%p | Table 3 |
| FR3 실제 4과업 단일 정책 평균, 과업별 60회 |     64.2 | VLA-Adapter-Pro 38.3 | +25.9%p | Table 4 |
| FR3 실제 4과업 공동 정책 평균              |     38.3 |     $\pi_{0.5}$ 24.2 | +14.1%p | Table 4 |
| $\pi_{0.5}$ 전이, LIBERO 평균              |     98.4 | $\pi_{0.5}$ SFT 96.9 |  +1.5%p | Table 6 |

수치와 평가 조건은 원 논문 [Tables 3, 4, 6](https://arxiv.org/html/2612.30686v1#S4.T3)에서 직접 대조했다. 실제 로봇 비교는 동일 demonstrations와 평가 횟수를 사용한다. online-RL 방법은 학습 신호와 예산이 달라 같은 행에서 직접 비교하지 않았다.

# Limitations / Discussion

LIBERO가 포화된 구간이라 평균 +0.7%p는 seed와 프로토콜 변화에 민감할 수 있다. 실제 평가는 네 과업, 한 FR3, 과업별 200 demonstrations에 한정된다. 또한 terminal action error가 좋은 시작점을 정의한다고 가정하므로 여러 action이 모두 정답인 multimodal demonstration에서는 단일 target 거리가 행동 품질을 완전히 나타내지 못할 수 있다. 후보 전개는 추론에는 없지만 학습 계산량은 늘린다.

# 내가 이해한 핵심

Flow-GRO의 핵심은 flow policy가 어디로 갈지뿐 아니라 어디서 출발해야 잘 도착하는지도 학습해야 한다는 주장이다. 후보 비교를 source mean 학습에 압축해 단일 경로 추론으로 남긴 점이 실용적이다.

# 다음에 연결해서 읽을 논문

- Cocos: context-conditioned source generative policy
- ResVLA: conditioned-source VLA action generation
- $\pi_{0.5}$: Flow-GRO 전이 실험의 대형 flow-matching VLA
- SimpleVLA-RL / $\pi_{RL}$: online reward 최적화와의 대조 축
