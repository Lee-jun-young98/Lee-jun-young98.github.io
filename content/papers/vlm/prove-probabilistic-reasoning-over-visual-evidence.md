---
title: "Probabilistic Reasoning Over Visual Evidence for Compositional VQA"
date: 2026-12-29
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ICLR 2027 확인 필요"
authors: "Maxwell Nickell, Zhi Tu, Jimson Huang, Tianyi Zhang"
paper: "https://arxiv.org/abs/2612.45335v1"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/prove-probabilistic-reasoning-over-visual-evidence/prove-pipeline.svg"
---

# 한 줄 요약

PROVE는 이미지에서 찾은 객체·속성·관계를 확률로 보존하고, ProbLog로 근거를 조합해 가장 그럴듯한 답을 고른다.

# 논문 정보

- 제목 — Probabilistic Reasoning Over Visual Evidence for Compositional VQA
- 저자 — Maxwell Nickell, Zhi Tu, Jimson Huang, Tianyi Zhang (Purdue University)
- 발표 — arXiv v1은 2026년 12월 28일(UTC) 제출됐다. 저자는 ICLR 2027 채택을 기재했으며 공식 OpenReview 기록은 확인이 필요하다.
- 링크 — [arXiv](https://arxiv.org/abs/2612.45335v1) · [원문 HTML](https://arxiv.org/html/2612.45335v1) · [PDF](https://arxiv.org/pdf/2612.45335v1)
- 코드·프로젝트 — 원문과 arXiv에서 공개 저장소 또는 프로젝트 링크를 확인하지 못했다.
- 키워드 — compositional VQA, neuro-symbolic reasoning, evidence collection, probability calibration, ProbLog

# 핵심 아이디어

여러 시각 사실을 이어서 답해야 하는 질문에서는 애매한 단서 하나를 0 또는 1로 바꾸는 순간 가능한 답이 사라질 수 있다. PROVE는 질문에 필요한 단서를 도구로 하나씩 모으고, 보정된 신뢰도를 최종 추론까지 넘긴다. 가령 사람과 매트가 있는지, 개가 매트 위에 있는지, 사람이 매트를 만지는지를 각각 검사한 뒤, 여러 조건을 충족하는 후보를 평가한다.

# VLM 관점에서 중요한 이유

VLM에 전체 질문을 한 번에 맡기면 오류가 시각 인식에서 시작됐는지, 인식 결과를 조합하는 과정에서 생겼는지 추적하기 어렵다. PROVE에서는 검증기의 출력이 중간 근거로 남고, 질문을 번역한 논리 규칙도 검사할 수 있다. 같은 근거와 규칙에 확률을 보존하는지 여부만 바꾼 실험 덕분에, 이 설계 중 어느 부분이 성능에 기여했는지 따로 읽을 수 있다.

# Method

PROVE는 질의에 맞춰 시각 근거를 모으고, 그 근거로 답 후보의 확률을 계산하는 두 단계로 동작한다. 원문의 주 실험은 SAM3가 객체를 검출하고, Qwen3.5-2B가 장면을 묘사하거나 단일 사실을 검증하며, Qwen3-32B가 도구 호출과 규칙 작성을 맡는다. 아래 그림의 점선은 자유형 장면 설명이 다음 도구 호출에만 쓰이는 경로다.

# 핵심 그림

질문에 따라 도구를 반복 호출하고, 검증된 확률이 최종 규칙으로 전달되는 지점을 한눈에 볼 수 있어 전체 방법 구조도를 골랐다.

![이미지와 질문에서 LLM이 도구를 선택한다. 관찰기의 설명은 도구 선택으로 돌아가고, 검출기와 검증기의 보정 확률은 질문 규칙과 함께 ProbLog로 들어가 답 후보를 평가한다.](/papers/assets/vlm/prove-probabilistic-reasoning-over-visual-evidence/prove-pipeline.svg)

_질문별 시각 근거 수집과 답 후보 평가. [원문 Figure 1](https://arxiv.org/html/2612.45335v1#S1.F1)과 [Figure 2](https://arxiv.org/html/2612.45335v1#S3.F2)를 바탕으로 재구성._

**근거 수집.** 조정 LLM은 질문과 도구 실행 기록을 읽어 다음 호출을 고른다. 검출기는 객체 후보의 위치와 존재 확률 $p_i$를 반환한다. 검증 VLM은 객체 영역이나 두 객체의 합집합 영역에서 속성 또는 관계 하나를 확인한다. 식 (7)은 참·거짓 토큰의 로짓 차이를 시그모이드로 바꾸는 단계다. 보정 후 얻은 $\alpha_j$, $\rho_k$는 관련 객체가 있을 때 속성과 관계가 성립할 조건부 확률이다. 관찰 VLM의 자유형 설명은 후보를 찾는 데 쓰고, 확률 사실에는 검출·검증 결과를 넣는다.

**규칙 생성과 추론.** LLM이 질문을 논리 규칙으로 옮기면, ProbLog는 객체가 존재해야 속성이나 관계를 사용할 수 있도록 조건을 건다. 식 (4)는 객체 간 독립과 객체가 주어졌을 때 속성·관계 간 조건부 독립을 가정해 장면 확률을 계산한다. 식 (5)는 후보 $h$가 규칙을 만족하는 장면들의 확률을 합산하고, 식 (6)은 그 값이 가장 큰 후보를 선택한다. 후보마다 성립 확률을 따로 계산하므로 후보 점수의 합은 1일 필요가 없다.

**보정과 실행.** 모델 가중치를 추가로 학습하지 않고, 별도 라벨 데이터에서 검출·검증 점수의 보정 함수를 맞춘다. 실행 중에는 보정 함수를 적용한 점수를 사용하고, 질문에 따라 다른 도구 호출과 규칙을 생성한다. [원문 §3](https://arxiv.org/html/2612.45335v1#S3) · [§4.4](https://arxiv.org/html/2612.45335v1#S4.SS4)

# Experiments / Results

## 주요 실험 결과

첫 비교는 벤치마크당 500개 질문에서 검출기·LLM·VLM과 보정 방법을 맞춘 결과다. 각 행의 비교 기준은 해당 벤치마크를 지원하는 조합형 방법 가운데 가장 높은 정확도를 기록한 방법이다. [원문 Table 1](https://arxiv.org/html/2612.45335v1#S4.T1)

| 벤치마크     | 비교 기준 | 비교 기준 정확도 (%) | PROVE 정확도 (%) | 차이 (%p) |
| ------------ | --------- | -------------------: | ---------------: | --------: |
| GQA          | ViperGPT  |                 55.2 |             62.2 |      +7.0 |
| CLEVR        | NePTune   |                 74.8 |             96.0 |     +21.2 |
| CLEVR-Humans | RVP       |                 72.0 |             81.6 |      +9.6 |
| NLVR2        | RVP       |                 75.8 |             81.4 |      +5.6 |
| COVR         | RVP       |                 61.4 |             70.0 |      +8.6 |

CLEVR에서 가장 큰 차이가 났다. 이 비교에는 근거를 찾는 방식과 답을 조합하는 방식의 차이가 함께 반영된다. 확률을 유지하는 효과는 같은 질문, 근거, 규칙을 사용한 아래 비교에서 읽을 수 있다. DePROVE는 보정된 점수를 0.5에서 이진화한다. [원문 Table 2](https://arxiv.org/html/2612.45335v1#S4.T2)

| 벤치마크     | DePROVE 정확도 (%) | PROVE 정확도 (%) | 차이 (%p) |
| ------------ | -----------------: | ---------------: | --------: |
| GQA          |               55.4 |             62.2 |      +6.8 |
| CLEVR        |               93.4 |             96.0 |      +2.6 |
| CLEVR-Humans |               78.8 |             81.6 |      +2.8 |
| NLVR2        |               81.6 |             81.4 |      −0.2 |
| COVR         |               63.2 |             70.0 |      +6.8 |

GQA와 COVR은 각각 6.8%p 올랐고 NLVR2 차이는 유의하지 않았다(양측 정확 McNemar 검정, 유의수준 0.05). 다섯 벤치마크를 합쳐 답이 의존하는 근거 중 하나가 0.5에서 0.1 미만 떨어진 460문항에서는 63.7%에서 72.0%로 올랐다. 확률을 보존하는 효과가 애매한 근거를 포함한 문제에서 더 컸다. [원문 Table 2](https://arxiv.org/html/2612.45335v1#S4.T2) · [Table 3](https://arxiv.org/html/2612.45335v1#S4.T3)

# Limitations / Discussion

- 정확 추론의 범위는 수집한 후보와 생성한 규칙 안이다. 검출기가 객체를 빠뜨리거나 LLM이 질문을 잘못 옮기면, 높은 점수의 후보도 오답일 수 있다. 저자의 쌍별 독립성 검사는 사용한 보정 자료에 한정된다. [원문 Table 7](https://arxiv.org/html/2612.45335v1#S4.T7) · [Appendix H](https://arxiv.org/html/2612.45335v1#A8)
- 직접 답하는 Qwen3.5-2B의 thinking 모드를 켜면 NLVR2에서 88.2%로 PROVE의 81.4%보다 높았다. CLEVR에서는 PROVE가 96.0%, 직접 응답이 92.0%였다. PROVE의 우위는 벤치마크와 직접 응답 설정에 따라 달라진다. [원문 Table 12](https://arxiv.org/html/2612.45335v1#A4.T12)
- H100에서 벤치마크별 100문항을 한 번에 한 문항씩 실행했을 때, COVR 중앙값은 PROVE 325.3초, thinking 모드 직접 응답 15.1초였다. 여러 이미지를 반복 검사하는 질문에서는 도구 호출 비용이 크다. [원문 Table 19](https://arxiv.org/html/2612.45335v1#A10.T19)

# 내가 이해한 핵심

가장 눈에 띄는 비교는 같은 그림과 같은 규칙에서 0.5 부근의 시각 근거를 어떻게 처리하느냐만 바꾼 실험이다. 여러 후보가 비슷해 보일수록 미리 하나를 버리는 결정의 영향이 커진다. 이 구조를 평가할 때는 답 정확도와 함께 정답 후보를 실제로 수집했는지, 그 후보에 적용한 규칙이 질문과 같은 의미인지 살펴봐야 한다.

# 다음에 연결해서 읽을 논문

- ViperGPT — 시각 도구를 연결하는 프로그램에서 중간 판단을 언제 확정하는지 PROVE와 비교할 수 있다. [ICCV 2023 논문의 arXiv 버전](https://arxiv.org/abs/2303.08128)
- LensVLM — 입력 전체를 훑고 필요한 위치를 도구로 다시 확인한다는 공통점이 있다. PROVE는 수집한 근거에 별도 확률 추론을 적용한다. [리뷰](/papers/vlm/lensvlm-selective-context-expansion)
