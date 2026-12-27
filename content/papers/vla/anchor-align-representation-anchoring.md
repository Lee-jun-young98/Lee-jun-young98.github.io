---
title: "Anchor-Align: Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "ICLR 2027"
authors: "Dwip Dalal, Shivansh Patel, Chahit Jain, Jeonghwan Kim, Utkarsh Mishra, Yuchen Song, Alex Baratian, Hyeonjeong Ha, Heng Ji, Svetlana Lazebnik, Unnat Jain"
paper: "https://arxiv.org/abs/2607.13429"
code: "https://github.com/dwipddalal/Anchor-Align"
project: "https://anchoralignvla.github.io/"
thumbnail: "/papers/assets/vla/anchor-align-representation-anchoring/figure2.png"
---

# 한 줄 요약

VLA를 미세조정할 때 사전학습 VLM의 층별 표현을 보존하고, 시연 동작에서 뽑은 방향 단어를 함께 예측하게 해 낯선 물체와 배치에 더 잘 대응하도록 학습한다.

# 논문 정보

- 제목 — Generalizable VLA Finetuning via Representation Anchoring and Language-Action Alignment
- 저자 — Dwip Dalal, Shivansh Patel, Chahit Jain, Jeonghwan Kim, Utkarsh Mishra, Yuchen Song, Alex Baratian, Hyeonjeong Ha, Heng Ji, Svetlana Lazebnik, Unnat Jain
- 발표 — ICLR 2027 채택, 저자 arXiv 메타데이터 및 코드 저장소 기준. 2026년 12월 23일 개정된 v4에서 채택과 실물 평가를 확인했다.
- 링크 — [arXiv](https://arxiv.org/abs/2607.13429), [본문 v4](https://arxiv.org/html/2607.13429v4)
- 코드/프로젝트 — [저자 코드](https://github.com/dwipddalal/Anchor-Align), [프로젝트 페이지](https://anchoralignvla.github.io/)
- 키워드 — behavior cloning, 표현 증류, 언어-행동 정렬, OOD 일반화

# 핵심 아이디어

행동 모방 손실에 두 신호를 더한다. 하나는 학습 중인 VLM 표현이 초기 모델에서 지나치게 벗어나지 않도록 하는 층별 증류다. 다른 하나는 같은 관측의 시연 행동으로부터 지배적인 이동 방향을 단어로 만들고 맞히게 하는 손실이다.

# VLA 관점에서 중요한 이유

로봇 시연에서 물체의 색과 위치가 함께 고정돼 있으면 지시를 해석하지 않아도 정답 동작을 흉내 낼 수 있다. 표현 증류는 사전학습 때 획득한 시각·언어 정보를 유지하는 데 쓰고, 방향 예측은 그 정보를 실제 시연 동작과 연결하는 데 쓴다.

# Robot / Embodied Setting

- 시뮬레이션은 LIBERO-PRO의 의미·배치 변형, LIBERO-Plus의 지각 변형, CALVIN ABC→D의 연속 지시 수행을 평가한다.
- 실물은 단일 팔 xArm7과 양팔 YAM에서 평가한다. VLA-Adapter의 회귀 헤드와 StarVLA의 flow-matching 헤드를 사용했다.

# Method

1. **행동 모방.** 영상과 지시를 처리한 VLM 특징에 로봇 상태를 결합해 연속 행동 청크를 출력한다. 행동 손실의 기울기도 학습 중인 백본에 전달된다.
2. **Vision-Language Anchoring.** 같은 영상과 지시를 고정된 교사 VLM에 넣는다. 식 (2)의 층별 평균제곱오차는 두 백본의 시각·텍스트 토큰 은닉 상태를 비교한다.
3. **Language-Action Alignment.** 시연 청크의 병진 속성을 평균내고 거의 정지한 샘플을 뺀다. 가장 큰 축의 부호로 여섯 방향 중 하나를 정한다. 마지막 지시 토큰 표현을 학습 가능한 투영층과 고정 언어 헤드에 넣어 식 (3)의 교차 엔트로피로 학습한다. 아래 그림은 두 손실이 행동 모방에 합쳐지는 위치를 보여준다.

# 핵심 그림

![고정 교사 VLM과 학습 중인 VLA의 층별 표현을 맞추고, 시연에서 얻은 방향 단어와 연속 행동을 함께 감독하는 Anchor-Align 구조](/papers/assets/vla/anchor-align-representation-anchoring/figure2.png)

> 시각·언어 표현의 층별 고정과 언어-행동 정렬을 결합한 미세조정 구조. 출처 [Dalal 외, 원문 v4 Figure 2](https://arxiv.org/html/2607.13429v4#S1.F2), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 원본 이미지.

실험 사진보다 구조도를 골랐다. 같은 관측에서 나온 표현이 연속 행동과 방향 단어에 어떻게 쓰이며 고정 교사가 어디서 개입하는지 한 장에서 볼 수 있다.

영상·지시 → 공유 백본 → 행동 헤드 → 연속 동작이 실행 경로다. 학습 중에는 이 경로에 교사의 층별 표현과 시연에서 뽑은 방향 분류 신호가 들어간다. 실행에서는 교사나 방향 단어 생성 없이 행동 헤드의 연속 출력을 사용한다.

# Experiments / Results

## 주요 실험 결과

각 행은 같은 백본과 평가 설정에서 표준 행동 모방과 비교한 수치다. 실물 케이블 삽입은 지시 대상 색을 바꾼 조건이다. YAM의 접시 놓기 성공률은 토마토가 접시에 남은 비율과 별도 지표다.

| 평가 설정 / 지표                | Anchor-Align | 같은 백본의 표준 BC |    차이 | 출처                                                    |
| ------------------------------- | -----------: | ------------------: | ------: | ------------------------------------------------------- |
| LIBERO-PRO 평균 성공률 ↑        |        71.9% |   VLA-Adapter 61.0% | +10.9%p | [Table 1](https://arxiv.org/html/2607.13429v4#S4.T1)    |
| LIBERO-PRO 위치 교환 성공률 ↑   |        22.6% |    VLA-Adapter 2.3% | +20.3%p | [Table 1](https://arxiv.org/html/2607.13429v4#S4.T1)    |
| LIBERO-Plus 평균 성공률 ↑       |        90.3% |   VLA-Adapter 85.1% |  +5.2%p | [Table 1](https://arxiv.org/html/2607.13429v4#S4.T1)    |
| 실물 xArm7 케이블 삽입 성공률 ↑ |          50% |         StarVLA 10% |   +40%p | [Figure 7](https://arxiv.org/html/2607.13429v4#S4.F7)   |
| 실물 YAM 접시 놓기 성공률 ↑     |         100% |      VLA-Adapter 5% |   +95%p | [Figure 11](https://arxiv.org/html/2607.13429v4#S4.F11) |

LIBERO-PRO 위치 교환에서 20.3%p 개선됐지만 성공률은 22.6%에 머물렀다. YAM에서 접시를 전부 옮긴 조건에서도 평균 토마토 잔류율은 60%였다. 새 배치 대응과 정밀 제어에는 각각 실패 여지가 남아 있다.

# Limitations / Discussion

- 방향 라벨은 청크에서 지배적인 병진 방향 하나를 담는다. 회전, 접촉, 그리퍼 제어에는 연속 행동 감독이 필요하다.
- xArm7의 수동 실패 분석에서는 다른 물체를 향하는 사례가 줄었지만, 올바른 물체를 잡은 뒤 놓치거나 배치에 실패하는 사례는 남았다.
- 실물 개선 폭은 논문의 조작 조건에 대한 결과다. 로봇과 태스크가 달라졌을 때 같은 개선이 유지되는지는 추가 검증이 필요하다.

# 내가 이해한 핵심

한 장면에서 로봇이 실제로 움직인 방향과 모델의 언어 표현을 연결하면, 행동 모방 중에도 시각·언어 표현을 제어에 활용하도록 학습시킬 수 있다. 이때 배포되는 정책은 여전히 연속 동작을 바로 출력한다.

# 다음에 연결해서 읽을 논문

- [RT-H](https://arxiv.org/abs/2403.01823) — 방향 언어를 추론 중 저수준 행동에 전달하는 계층형 정책과 비교할 수 있다.
- [VLA-Adapter](https://arxiv.org/abs/2509.09372) — 같은 회귀 백본에서 표준 행동 모방과 Anchor-Align 목적함수의 차이를 볼 수 있다.
