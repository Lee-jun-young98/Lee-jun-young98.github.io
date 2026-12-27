---
title: "WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "확인 필요"
authors: "Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang"
paper: "https://arxiv.org/abs/2612.41035v1"
code: "https://github.com/DSBA-Lab/WSP4VLA"
project: "https://dsba-lab.github.io/WSP4VLA/"
thumbnail: "/papers/assets/vla/wsp4vla-cross-task-weight-space-programming/figure2.png"
---

# 한 줄 요약

같은 물리 상태의 깨끗한 영상과 교란 영상으로 VLA의 시각 투영 행렬 하나를 보정하고, 편집 규칙과 그 규칙이 계산한 가중치 업데이트의 전이 성능을 각각 측정한다.

# 논문 정보

- 제목 — WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models
- 저자 — Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang
- 발표 — 2026년 12월 24일 arXiv v1 제출, 학회 게재 여부 확인 필요
- 링크 — [arXiv](https://arxiv.org/abs/2612.41035v1) · [원문 HTML](https://arxiv.org/html/2612.41035v1)
- 코드/프로젝트 — [저자 저장소](https://github.com/DSBA-Lab/WSP4VLA) · [프로젝트 페이지](https://dsba-lab.github.io/WSP4VLA/)
- 키워드 — Weight Space Programming, 시각 교란, 시각 투영, 정책 적응, 기존 기술 보존

# 핵심 아이디어

LLM이 작성한 프로그램은 현재 정책이 깨끗한 영상에서 내는 시각 투영 출력을 교란 영상의 표적으로 사용한다. 같은 프로그램을 다른 태스크나 백본에 실행해 새 보정 행렬을 계산할 수 있다. 이미 계산한 행렬을 새 태스크에 적용하는 것은 별도의 전이 문제이며, 논문은 두 경우를 같은 평가에서 비교한다.

# VLA 관점에서 중요한 이유

카메라 시점이나 영상 품질이 바뀔 때 새 행동 시연 없이 관측 쌍으로만 시각 연결부를 보정할 수 있다. 교란 조건의 성공률과 정상 조건에서 기존 성공을 유지하는지를 같은 초기 상태에서 비교한 점이 중요하다. 성공률 평균이 같아도 성공하는 시행의 구성이 바뀔 수 있기 때문이다.

# Robot / Embodied Setting

- SmolVLA와 X-VLA를 사용한다. LIBERO·LIBERO-90과 Meta-World의 시뮬레이션 조작에서 카메라 회전, 블러, 그림자, 가림, 영상 이동을 평가한다.
- 보정에는 같은 물리 상태의 정상·교란 영상 쌍을 사용한다. 같은 격자 위치의 시각 토큰을 맞추기 때문에 회전으로 물체의 격자 위치가 달라져도 토큰 대응 규칙은 동일하다.
- 로봇 정책은 기존 관측과 지시를 받아 행동을 생성한다. 실로봇 적응은 이 논문의 평가 범위에 포함되지 않는다.

# Method

개발 단계에서 저자들은 GPT-6.3-Astra에 SmolVLA의 가중치, 영상 쌍, 세 개발 태스크의 시행 결과를 제공했다. 선택된 프로그램은 시각 커넥터의 선형 투영 가중치 $W$만 편집한다. 그림 2의 중앙 패널은 여러 태스크의 보정 쌍에서 하나의 편집을 계산하는 흐름을 보여준다.

# 핵심 그림

![WSP4VLA 원문 그림 2. 정상 영상과 교란 영상을 같은 상태에서 짝지어 투영 출력 차이를 얻고 공동 업데이트를 계산한 뒤 X-VLA의 성공 유지와 회복을 비교한다](/papers/assets/vla/wsp4vla-cross-task-weight-space-programming/figure2.png)

> 원문 Figure 2를 PDF에서 그림 영역만 잘라 PNG로 렌더링했다. 보정 입력에서 시각 투영과 정책 평가까지 보여주며, 중앙 패널에서 어느 가중치가 바뀌는지 확인할 수 있어 이 구조도를 골랐다. 출처는 Hankyeol Kim 외, WSP4VLA. [원문 PDF 4쪽](https://arxiv.org/pdf/2612.41035v1#page=4) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **보정 입력 → 시각 인코더 → 목표 변화량.** 교란 영상의 특징 행렬 $X$에 기존 투영을 적용해 $Z=XW^\top$를 얻는다. 정상 영상의 투영 출력 $Y$를 표적으로 삼아 $R=Y-Z$를 구한다.
- **보정 행렬 계산.** 식 (1)은 편집 후 교란 특징의 변화 $XD^\top$를 $R$에 가깝게 만드는 오차, 정상 특징 $K$에서의 출력 변화 $KD^\top$를 억제하는 항, 큰 업데이트를 억제하는 릿지 항을 합친다. 식 (2)의 선형계를 풀어 $\Delta$를 구한다. 태스크별 편집은 태스크마다 이 계산을 반복하고, 공동 편집은 영상 쌍을 모아 한 번 계산한다.
- **추론.** 시각 투영 하나를 $W+\Delta$로 교체한 뒤 원래 정책 경로에서 행동을 생성한다. 규칙을 X-VLA에 옮길 때는 X-VLA 자체의 특징과 가중치로 편집을 다시 계산한다. LLM은 보정 규칙을 작성하는 개발 단계에 쓰인다.

# Experiments / Results

## 주요 실험 결과

표 2의 카메라 회전 조건은 12개 LIBERO 태스크의 960회 시행을 사용한다. 표 4의 X-VLA 블러 결과는 보정에 영상을 제공하지 않은 16개 LIBERO-90 태스크에서 조건마다 동일한 32개 초기 상태를 평가했다. 성공률과 차이는 원문 표의 시행 수 또는 표시값 기준으로 반올림했다.

| 평가 조건 및 지표                                       |                 적용한 편집 |                             비교 기준 |    차이 | 출처 |
| ------------------------------------------------------- | --------------------------: | ------------------------------------: | ------: | ---- |
| SmolVLA, LIBERO 카메라 회전 성공률 (%, ↑)               |    태스크별 77.7% (746/960) |                  원본 59.6% (572/960) | +18.1%p | 표 2 |
| SmolVLA, 동일한 LIBERO 회전 시행의 성공률 (%, ↑)        |    태스크별 77.7% (746/960) | 다른 세 태스크의 편집 58.0% (557/960) | +19.7%p | 표 2 |
| X-VLA, LIBERO-90 미보정 태스크 블러 성공률 (%, ↑)       |  보호 항 포함 65.6% (21/32) |                        원본 0% (0/32) | +65.6%p | 표 4 |
| X-VLA, 동일 미보정 태스크 정상 영상 성공률 (%, ↑)       | 블러 보정 적용 100% (32/32) |                     원본 100% (32/32) |   0.0%p | 표 4 |
| SmolVLA, Meta-World 그림자·가림 공동 편집 성공률 (%, ↑) |          공동 30.2% (29/96) |                    개별 47.9% (46/96) | −17.7%p | 표 3 |

X-VLA의 블러 결과는 해당 편집이 열화된 관측에서 성공 21건을 회복하면서 정상 영상의 성공 32건을 유지한 사례다. SmolVLA의 회전 결과에서는 편집 규칙을 재실행하는 쪽이 다른 태스크에서 산출한 행렬을 복사하는 쪽보다 높았다. Meta-World의 공동 편집은 태스크와 교란 종류를 함께 묶었으므로 표 3의 손실을 태스크 공유만의 효과로 해석하기 어렵다. [원문 §5, 표 2–4](https://arxiv.org/html/2612.41035v1#S5)

# Limitations / Discussion

교란별로 편집을 고르는 표 4에서는 어떤 교란인지 미리 안다는 조건이 있다. 교란 성공률이 오른 7개 설정 중 3개 설정에서는 정상 영상 성공률이 떨어졌다. X-VLA 블러 평가의 16개 태스크 중 11개는 보정 태스크와 장면을 공유했고, 다른 장면의 10회 시행에서는 5건을 회복했다. 정상·교란 상태 쌍을 수집하기 어려운 실로봇에서도 같은 효과가 나오는지는 남은 문제다.

# 내가 이해한 핵심

전이 가능한 지식을 규칙의 코드와 그 코드가 한 데이터셋에서 계산한 행렬로 구분해야 한다. 정책을 배포할 때는 새 교란에서 되찾은 성공과 정상 관측에서 잃은 성공을 동일 초기 상태 단위로 함께 세는 게 유용하다.

# 다음에 연결해서 읽을 논문

- [Anchor-Align](/papers/vla/anchor-align-representation-anchoring) — 표현 앵커링으로 VLA 미세조정 중 사전 지식을 보존하는 접근과 비교할 수 있다.
- [EquiKey](/papers/vla/equikey-one-shot-vla-adaptation) — 시점·물체 자세 변화에 대한 적응을 시각 투영 편집 대신 물체 중심 기하로 다룬다.
