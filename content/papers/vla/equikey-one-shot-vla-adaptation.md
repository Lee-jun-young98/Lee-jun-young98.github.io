---
title: "EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "ICLR 2027"
authors: "Zhian Su, Wei Yu, Yicheng Ma, Xidan Zhang, Weijie Kong, Huixu Dong"
paper: "https://arxiv.org/abs/2612.40587"
code: ""
project: ""
thumbnail: "/papers/assets/vla/equikey-one-shot-vla-adaptation/overview.svg"
---

# 한 줄 요약

새 태스크의 시연 한 편으로 물체 중심의 3D 핵심 자세 예측기만 학습하고, 고정된 VLA가 그 자세를 따라 연속 동작을 생성한다.

# 논문 정보

- 제목 — EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation
- 저자 — Zhian Su, Wei Yu, Yicheng Ma, Xidan Zhang, Weijie Kong, Huixu Dong
- 발표 — ICLR 2027 채택, 저자 arXiv 메타데이터 기준. v1은 2026년 12월 24일 등록.
- 링크 — [arXiv](https://arxiv.org/abs/2612.40587), [본문 v1](https://arxiv.org/html/2612.40587v1)
- 코드/프로젝트 — 공개 링크 확인 필요. [OpenReview 제출 페이지](https://openreview.net/forum?id=hIA7FFZytr)
- 키워드 — one-shot adaptation, SE(3) 등변성, RGB-D, keypose conditioning

# 핵심 아이디어

시연에서 잡기·운반·놓기처럼 물체와의 관계가 달라지는 순간을 뽑아, 물체별 말단장치 목표 자세의 순서로 표현한다. 실행할 때는 초기 RGB-D로 그 자세들을 새 배치에 맞춰 예측하고, 시간에 따라 하나씩 VLA에 전달한다.

# VLA 관점에서 중요한 이유

언어 지시로 대상과 목적을 알아도, 시연 한 편에서 본 좌표만 따라가면 물체 배치가 바뀔 때 실패할 수 있다. 물체의 3D 기하를 기준으로 목표 자세를 다시 계산하면, 기존 VLA의 연속 제어 능력을 유지하면서 새 태스크에 필요한 공간 정보를 보탤 수 있다.

# Robot / Embodied Setting

- 시뮬레이션은 RoboTwin 2.0의 양팔 조작 태스크 50개를 공유 학습용 40개와 미학습 태스크 10개로 나눈다. 미학습 태스크당 시연은 1편이다.
- 실물은 평행 그리퍼를 단 UR5와 RealSense L515 두 대를 사용한다. 학습 태스크의 새로운 작업 영역과 시연 1편으로 적응하는 새로운 태스크를 평가한다.

# Method

1. **시연 라벨 생성.** VLM으로 시연 영상에서 주요 시점, 동작하는 팔, 관련 물체를 찾고 동기화된 로봇 궤적에서 말단장치 자세를 가져온다. SAM3 마스크를 초기 점군에 투영해 물체 위치 점수의 학습 신호를 만든다.
2. **물체 중심 자세 예측.** 전역 SE(3)-Transformer가 물체 점수장을 계산하고, 국소 모듈이 그 중심 주변의 점군에서 자세를 예측한다. 새 태스크에서는 이 예측기 약 300만 파라미터를 학습한다.
3. **VLA 사전학습과 실행.** 공유 태스크로 미리 학습한 π₀.₅ 기반 EquiKey-VLA를 고정한다. 실행 중에는 선택한 목표 자세를 이해 모듈의 프롬프트에 넣고, 행동 모듈이 flow matching으로 연속 행동 청크를 생성한다. 아래 그림은 이 두 모듈이 연결되는 지점을 보여준다.

# 핵심 그림

![초기 RGB-D에서 물체 중심과 목표 자세를 추정한 뒤, 시간 스케줄러가 선택한 자세를 고정 VLA에 전달해 로봇 동작을 생성하는 구조](/papers/assets/vla/equikey-one-shot-vla-adaptation/overview.svg)

> 시연에서 얻는 감독 신호와 실행 중 모듈 간의 데이터 흐름. [원문 v1 Figure 2·3 및 §3](https://arxiv.org/html/2612.40587v1#S3)를 바탕으로 재구성.

실험 장면보다 구조도를 골랐다. 초기 장면에서 목표 자세를 한 번 예측하는 단계와, 최신 관측으로 연속 동작을 갱신하는 단계의 차이가 이 방법의 핵심이기 때문이다.

초기 RGB-D → 색상 점군 → 물체 점수장과 국소 기하 → 목표 자세열 순으로 연결된다. 식 (6)의 $\hat{t}_i=\mathbf{c}^{(j)}+\hat{\delta}_i$는 물체 중심 기준 오프셋을 작업 공간 좌표에 더하는 단계다. 식 (9)의 스케줄러는 정규화된 실행 시간에 따라 활성 목표를 고른다. 실행 중 VLA는 이 목표와 현재 영상·지시·로봇 상태를 함께 사용한다. 시연 영상의 주석과 SAM3 마스크는 학습 단계에 사용한다.

# Experiments / Results

## 주요 실험 결과

RoboTwin 2.0은 미학습 태스크 10개를 Easy와 Hard에서 각각 태스크당 100회 평가했다. 실물 Task-OOD는 UR5의 새 태스크 3개에서 태스크당 20회 평가했다. LoRA 비교는 같은 시연 한 편을 사용한다.

| 평가 설정 / 지표                    | EquiKey |                비교 기준 |    차이 | 출처                                                 |
| ----------------------------------- | ------: | -----------------------: | ------: | ---------------------------------------------------- |
| RoboTwin 2.0 OOD Easy 평균 성공률 ↑ |   77.1% |        π₀.₅ + LoRA 50.6% | +26.5%p | [Table 1](https://arxiv.org/html/2612.40587v1#S4.T1) |
| RoboTwin 2.0 OOD Hard 평균 성공률 ↑ |   76.9% |        π₀.₅ + LoRA 43.3% | +33.6%p | [Table 1](https://arxiv.org/html/2612.40587v1#S4.T1) |
| RoboTwin 2.0 OOD Hard 평균 성공률 ↑ |   76.9% | 비등변 점군 예측기 40.8% | +36.1%p | [Table 3](https://arxiv.org/html/2612.40587v1#S4.T3) |
| 실물 UR5 Task-OOD 평균 성공률 ↑     |   73.3% |        π₀.₅ + LoRA 18.3% | +55.0%p | [Table 2](https://arxiv.org/html/2612.40587v1#S4.T2) |

Hard에서는 같은 시연을 사용한 LoRA 대비 33.6%p 높았다. 점군 예측기를 바꾼 비교에서는 VLA, 시간 스케줄러, 감독 및 데이터 증강을 고정했다. 이 결과는 해당 실험에서 점군 예측기의 설계가 성공률에 크게 기여했음을 보여준다.

# Limitations / Discussion

- 목표 자세열은 초기 관측에서 한 번 계산하므로 실행 도중 큰 장면 변화가 생기면 상위 계획이 뒤처질 수 있다.
- 등변성의 범위는 논문 부록 C의 점군 대응 조건을 따르는 자세 예측기다. 전체 VLA 제어는 엄밀한 등변성을 보장하지 않는다.
- 실물 결과는 단일 플랫폼의 제한된 태스크에 기반한다. 변형 물체나 접촉이 복잡한 태스크에서 희소 자세가 충분한지는 추가 검증이 필요하다.

# 내가 이해한 핵심

시연 한 편에서 모든 모터 명령을 다시 배우기보다, 그 시연이 물체에 대해 지정한 몇 개의 중요한 자세를 옮겨 쓰는 방식이다. 저수준 동작은 사전학습 VLA가 현재 관측을 보고 메운다.

# 다음에 연결해서 읽을 논문

- [π₀.₅](https://proceedings.mlr.press/v305/black25a.html) — EquiKey가 재사용하는 연속 행동 정책과 원래의 조건 입력을 비교하기 좋다.
- [RiEMann](https://arxiv.org/abs/2403.19460) — EquiKey의 물체 위치 점수와 국소 자세 예측을 나누는 설계의 출발점.
