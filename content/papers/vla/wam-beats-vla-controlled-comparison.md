---
title: "WAM Beats VLA on Most Tasks in a Controlled Comparison"
date: 2026-12-28
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "확인 필요"
authors: "Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu"
paper: "https://arxiv.org/abs/2612.41454v1"
code: "https://github.com/iPPLab/WAM-vs-VLA"
project: ""
thumbnail: "/papers/assets/vla/wam-beats-vla-controlled-comparison/architecture.svg"
---

# 한 줄 요약

동일한 시연 데이터와 액션 모듈 설계로 비교했을 때, 미래 영상 예측을 학습에 추가한 W-WAM이 Q-VLA보다 114개 시뮬레이션 과제 중 62개에서 높은 성공률을 보였다.

# 논문 정보

- 제목 — WAM Beats VLA on Most Tasks in a Controlled Comparison
- 저자 — Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- 발표 — 2026년 12월 24일 arXiv v1 제출(UTC), 학회 게재 여부 확인 필요
- 링크 — [arXiv](https://arxiv.org/abs/2612.41454v1) · [원문](https://arxiv.org/html/2612.41454v1)
- 코드/프로젝트 — [저자 구현 및 체크포인트 안내](https://github.com/iPPLab/WAM-vs-VLA)
- 키워드 — 월드 액션 모델, 미래 영상 예측, 플로 매칭, 분포 변화

# 핵심 아이디어

Qwen3-VL과 Wan을 서로 다른 정책의 백본으로 쓰되, 로봇 시연 데이터, 최적화 일정, 카메라 입력 및 액션 구조를 맞춘다. W-WAM에서 영상 손실을 제거한 뒤에도 같은 방식으로 행동을 생성하게 하면 미래 영상 예측을 학습한 효과를 살펴볼 수 있다.

# VLA 관점에서 중요한 이유

추론 중 미래 프레임을 생성하는 비용과 학습 중 미래 예측으로 현재 관측 표현이 개선되는 효과를 따로 측정할 수 있다. 평균 점수만 보면 놓치기 쉬운 차이도 드러난다. 기존 LIBERO 체크포인트에서는 지시 문구 변화에 W-WAM이, 배경 교체에는 Q-VLA가 더 강했다.

# Robot / Embodied Setting

- 시뮬레이션 — LIBERO 40개, RoboTwin 2.0 50개, RoboCasa 24개 과제. LIBERO-Plus와 LIBERO-Pro에는 기본 LIBERO 체크포인트를 그대로 적용했다.
- 실기 — Franka Research 3 팔로 받침대 뒤집기, 채소·과일 담기, 블록 쌓기, 원통 삽입을 평가했다.
- 입출력 — 현재 카메라 관측, 자연어 지시, 로봇 상태를 입력받아 연속 행동 청크를 생성한다.

# Method

두 정책은 각 백본에 같은 설계의 30층·638M 파라미터 플로 매칭 액션 모듈을 붙인다. 액션 모듈은 각각 무작위 초기화해 독립 학습한다. 아래 구조도에서 공통 행동 경로와 W-WAM의 학습 전용 분기를 확인할 수 있다.

# 핵심 그림

![Q-VLA와 W-WAM의 백본, 액션 모듈, 행동 출력 경로와 W-WAM의 학습 전용 미래 영상 예측 분기](/papers/assets/vla/wam-beats-vla-controlled-comparison/architecture.svg)

> Q-VLA와 W-WAM의 입력에서 행동까지의 흐름. [원문 PDF](https://arxiv.org/pdf/2612.41454v1) Figure 1(a) 및 [§3 Method](https://arxiv.org/html/2612.41454v1#S3)를 바탕으로 재구성. 두 정책의 공통 행동 경로와 학습 목적의 차이를 한눈에 비교할 수 있어 구조도를 골랐다.

Q-VLA는 이미지·지시·상태 토큰을 Qwen3-VL에 넣고, 액션 모듈이 4–33층의 키와 값을 읽는다. W-WAM은 카메라 프레임을 VAE 잠재 토큰으로 바꾸고, Wan이 동결 UMT5-XXL의 지시 임베딩과 상태 토큰에 조건화한다. W-WAM의 액션 모듈에는 현재 프레임의 키와 값만 전달된다.

식 (1)의 백본 문맥 $c_j$를 액션 모듈이 읽어 잡음이 섞인 청크의 속도 $v_j$를 예측한다. 식 (4)에서 두 정책은 행동 손실 $\mathcal{L}_a$를 쓰고, W-WAM은 이후 프레임 잠재 표현의 속도를 맞추는 $\mathcal{L}_v$도 학습한다. 기본 설정으로 배포할 때 두 정책의 출력은 현재 입력에 기반한 행동 청크다.

# Experiments / Results

## 주요 실험 결과

| 평가 조건 및 지표 (성공률 %, ↑)         |  W-WAM |  Q-VLA |     차이 | 출처    |
| --------------------------------------- | -----: | -----: | -------: | ------- |
| LIBERO Long, 10개 과제 × 50 초기 상태   | 95.80% | 91.20% |  +4.60%p | Table 1 |
| RoboTwin 2.0, Clean·Random 평균         | 91.91% | 89.06% |  +2.85%p | Table 2 |
| RoboCasa, 미관측 물체 1,200회           | 60.25% | 57.25% |  +3.00%p | Table 3 |
| LIBERO-Plus, 언어 변화                  | 88.87% | 44.70% | +44.17%p | Table 4 |
| LIBERO-Plus, 배경 변화                  | 39.41% | 79.37% | −39.96%p | Table 4 |
| LIBERO-Pro, 전체 10,000회               | 43.55% | 34.47% |  +9.08%p | Table 5 |
| Franka 표준 4개 과제, 전체 100회        |    78% |    72% |     +6%p | Table 6 |
| Franka 방해 물체 3종, 전체 120회 완료율 |  40.0% |  26.7% |  +13.3%p | Table 7 |

표는 [원문 §4, Table 1–7](https://arxiv.org/html/2612.41454v1#S4)의 표기값을 사용했다. LIBERO-Plus에서는 언어 변화에서 늘어난 성공 건수가 전체 우세를 설명한다. [§5.2와 Figure 7](https://arxiv.org/html/2612.41454v1#S5)에서 W-WAM의 영상 손실을 복원하면 동일 추론 설정에서 여섯 평가 조건의 성공률이 10.65–16.00%p 상승한다.

# Limitations / Discussion

- 백본 한 쌍을 비교한 결과이며 두 백본의 사전학습 데이터와 목적은 서로 다르다. 영상 손실의 효과는 W-WAM 내부 절제 실험에서 해석하는 편이 정확하다.
- Franka 표준 조건에서 외부 참조인 $\pi_{0.5}$는 93%를 기록했다. 해당 모델은 자체 사전학습과 입력 어댑터를 사용한다.
- Franka 성공 시행의 청크당 지연은 RTX 5090에서 W-WAM 80.06 ms, Q-VLA 63.64 ms였다. 전체 완료 시간은 각 정책이 성공한 시행에서만 집계됐다.

# 내가 이해한 핵심

현재 영상만 읽는 정책에서도 미래 영상 손실은 현재 프레임 표현을 바꿀 수 있다. 이 비교에서 어떤 정책이 더 좋은지는 과제 평균과 함께 지시 변경, 배경 교체, 방해 물체처럼 배포 환경에서 실제로 달라지는 조건을 봐야 판단할 수 있다.

# 다음에 연결해서 읽을 논문

- [WAMology](/papers/vla/wamology-what-matters-in-world-action-modeling) — 월드 액션 모델의 학습 및 추론 설계 선택이 성능에 미치는 영향을 비교한다.
