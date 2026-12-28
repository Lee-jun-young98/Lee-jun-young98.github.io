---
title: "MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs"
date: 2026-12-28
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "확인 필요"
authors: "Yifan Chang, Jiangnan Shao, Xiaofeng Wang, Guosheng Zhao, Xinyu Zhou, Hengtao Li, Boyuan Wang, Guan Huang, Zheng Zhu, Xingang Wang"
paper: "https://arxiv.org/abs/2612.41128v1"
code: ""
project: ""
thumbnail: "/papers/assets/vla/mf-opd-multi-task-flow-vlas/pipeline.png"
---

# 한 줄 요약

작업별 교사가 학생 정책이 방문한 관측에서 학생의 행동 생성 중간 단계를 지도해, 여러 조작 기술을 배포용 플로 VLA 하나로 통합한다.

# 논문 정보

- 제목 — MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs
- 저자 — Yifan Chang, Jiangnan Shao, Xiaofeng Wang, Guosheng Zhao, Xinyu Zhou, Hengtao Li, Boyuan Wang, Guan Huang, Zheng Zhu, Xingang Wang
- 발표 — 2026년 12월 24일 arXiv v1 제출(UTC), 학회 게재 여부 확인 필요
- 링크 — [arXiv](https://arxiv.org/abs/2612.41128v1) · [원문](https://arxiv.org/html/2612.41128v1)
- 코드/프로젝트 — arXiv v1에서 공식 링크 확인 필요
- 키워드 — 다중 작업, 온폴리시 증류, 플로 매칭, 관측 버퍼

# 핵심 아이디어

다중 작업 학생이 실행 중 만난 관측을 주기적으로 수집한다. 학습 중에는 그 관측을 다시 쓰면서 현재 학생의 디노이징 궤적을 매번 새로 샘플링한다. 해당 작업의 교사는 각 중간 행동 상태에서 자신이 예측한 속도를 학생에게 학습 신호로 제공한다.

# VLA 관점에서 중요한 이유

시연에는 학생의 실행 오차로 도달한 상태가 드물 수 있다. 학생 관측을 활용하면 작업별 교사의 행동 지식을 이 상태에도 적용할 수 있다. 교사 호출과 로봇 관측 수집은 후학습 단계에 집중되며, 배포에는 학생 정책 한 개를 사용한다.

# Robot / Embodied Setting

- 시뮬레이션 — RoboTwin 2.0 hard split. 양쪽 병 집기, 휴대폰 거치대 배치, 물체를 캐비닛에 넣기, 블록 쌓기. 방법별·과제별 100회 평가.
- 실기 — 그리퍼를 장착한 6자유도 AgileX PiPER로 QR 스캔, 과자 붓기, 쓰레기 쓸기. 연구에서는 과제당 시연 100–200개를 사용하고, 방법별·과제별 20회 평가했다.
- 입출력 — 카메라 영상, 로봇 상태, 자연어 지시를 받아 연속 행동 청크를 생성한다.

# Method

$\pi_{0.5}$ 기반 학생이 만난 관측과 시연 관측을 버퍼로 모은다. 아래 그림은 관측을 작업별 교사에 배정하고, 현재 학생이 생성한 행동 디노이징 궤적에서 두 속도장을 정렬하는 순서를 보여준다.

# 핵심 그림

![학생 롤아웃과 시연을 섞은 관측 버퍼, 지시별 교사 선택, 학생이 만든 중간 행동 상태에서 교사와 학생의 속도를 비교하는 흐름](/papers/assets/vla/mf-opd-multi-task-flow-vlas/pipeline.png)

> 학생 관측 수집부터 작업별 교사 증류까지의 파이프라인. 출처 [Chang 외, 원문 Figure 2](https://arxiv.org/html/2612.41128v1#S2.F2), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 원본 변경 없이 사용. 관측을 수집하는 단계와 액션 청크를 증류하는 단계를 함께 볼 수 있어 이 구조도를 골랐다.

학습 시 자연어 지시로 동결된 교사 한 명을 고른다. 학생은 관측에 조건화해 가우시안 전이로 디노이징 궤적을 만든다. 각 중간 상태 $a^k$에서 학생과 교사의 속도를 평가한다. 식 (10)은 분산을 공유하는 두 전이의 역 KL을 시간 간격과 분산으로 가중한 속도 제곱 오차로 표현한다. 식 (11)–(13)은 밝기·잡음·픽셀 이동으로 교사 예측이 크게 흔들리는 관측의 손실 가중치를 낮춘다.

배포할 때는 학생의 속도장만 남기고 학습용 확률적 전이 잡음 항을 제거한다. 초기 가우시안 샘플에서 ODE를 적분해 행동 청크를 만든다. 교사 선택과 신뢰도 계산은 학습에 사용한다.

# Experiments / Results

## 주요 실험 결과

| 평가 조건 및 지표 (성공률 %, ↑)  | MF-OPD | 비교 기준                       |    차이 | 출처    |
| -------------------------------- | -----: | ------------------------------- | ------: | ------- |
| RoboTwin 2.0 hard, 4개 과제 평균 |  80.3% | Off-Policy Distillation 71.8%   |  +8.5%p | Table 1 |
| RoboTwin 2.0 hard, 4개 과제 평균 |  80.3% | 작업별 Specialist Experts 80.8% |  −0.5%p | Table 1 |
| AgileX PiPER, 3개 과제 평균      |  80.0% | Off-Policy Distillation 51.7%   | +28.3%p | Table 2 |
| AgileX PiPER, 3개 과제 평균      |  80.0% | 작업별 Specialist Experts 88.3% |  −8.3%p | Table 2 |
| AgileX PiPER, 과자 붓기 20회     |    85% | Off-Policy Distillation 50%     |   +35%p | Table 2 |

[원문 §4, Table 1·2](https://arxiv.org/html/2612.41128v1#S4)에 따르면 같은 $\pi_{0.5}$ 기반 Off-Policy Distillation에 비해 차이가 실기에서 더 컸다. 실기 비교군은 학습 중 교사 선택과 배포용 모델을 구분한다. MF-OPD와 Off-Policy Distillation은 단일 정책으로 평가했고, Specialist Experts는 해당 과제의 개별 정책으로 평가했다.

# Limitations / Discussion

- 교사마다 작업에 적합한 정책이 필요하다. 여기서 사용한 증류 방법의 성능에는 교사 정책을 미리 학습하는 비용이 포함되지 않는다.
- 학생 관측을 수집할 때는 환경 상호작용이 필요하며, 오래된 버퍼와 현재 정책의 방문 분포에는 차이가 생길 수 있다.
- 영상 변형에 대한 교사 속도의 안정성은 신뢰도의 대리 지표다. 안정적으로 내놓은 속도 예측도 실패로 이어질 수 있다.
- 실기 결과의 범위는 한 로봇과 세 과제이며 각 과제의 20회 평가에서 성공 한 번은 5%p에 해당한다.

# 내가 이해한 핵심

이 방법에서 온폴리시가 적용되는 두 지점이 다르다. 로봇 관측은 주기적으로 수집한 학생 경험이고, 그 관측에서 학습에 사용하는 디노이징 상태는 매 업데이트마다 현재 학생이 생성한다. 덕분에 로봇을 계속 가동하는 비용을 줄이면서도 학생이 만드는 행동 경로에 맞춰 지도할 수 있다.

# 다음에 연결해서 읽을 논문

- [DriftOPD](/papers/vla/driftopd-sequence-level-reverse-kl-distillation-for-one-step-vla-policies) — 플로 정책에 역 KL을 적용하는 또 다른 방식으로, 단일 단계 정책에 대한 증류를 살펴볼 수 있다.
