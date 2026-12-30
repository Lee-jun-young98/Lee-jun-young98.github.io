---
title: "Grounding Video Understanding in 4D Motion Evidence"
date: 2026-12-30
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "arXiv (학회 확인 필요)"
authors: "Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao, Hui Ren, Heng Ji"
paper: "https://arxiv.org/abs/2612.47136v1"
code: ""
project: "https://xuejunzhang2002.github.io/4d-motion-evidence/"
thumbnail: "/papers/assets/vlm/grounding-video-understanding-in-4d-motion-evidence/figure-2.png"
---

# 한 줄 요약

질문이 가리키는 객체와 시간 구간의 움직임을 4D 인식 모델로 측정하고, 방향과 크기를 문장으로 바꿔 비디오 VLM에 제공한다.

# 논문 정보

- 제목 — Grounding Video Understanding in 4D Motion Evidence
- 저자 — Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao, Hui Ren, Heng Ji (University of Illinois Urbana-Champaign)
- 발표 — 2026년 12월 29일(UTC) arXiv v1 제출, 12월 30일 목록 공개. 학회 확인 필요.
- 링크 — [arXiv](https://arxiv.org/abs/2612.47136v1) · [원문 HTML](https://arxiv.org/html/2612.47136v1) · [PDF](https://arxiv.org/pdf/2612.47136v1)
- 코드·프로젝트 — [저자 프로젝트 페이지](https://xuejunzhang2002.github.io/4d-motion-evidence/)에서 가속 예시를 볼 수 있다. 코드 링크는 확인 당시 게시 전이다.
- 키워드 — video VQA, point tracking, camera motion, query grounding, training-free inference

# 핵심 아이디어

바퀴가 빨라지는지 판단하려면 같은 시간 동안 이동한 거리를 비교할 수 있다. 논문은 이런 측정을 모든 물체에 일괄 적용하기보다, 질문에서 대상과 구간, 필요한 운동량부터 고른다. 바퀴의 속도를 묻는다면 구간별 이동 속도를, 회전을 묻는다면 추적점 배치의 변화를 계산한다. 카메라 움직임을 묻는 질문에서는 객체를 고르는 단계를 생략하고 카메라 자세 변화를 사용한다.

# VLM 관점에서 중요한 이유

동일한 카메라 측정값도 VLM에 전달하는 표현에 따라 답변이 달라졌다. ChaChaBench에서 Qwen3-VL-8B에 부호 규칙과 수치만 주면 49.33%, 방향을 말로 쓰고 크기도 주면 70.00%였다. 기하 모델을 붙일 때는 측정의 정밀도와 함께, VLM이 그 측정값의 방향과 기준을 읽을 수 있는지도 중요하다. [원문 Table 6](https://arxiv.org/html/2612.47136v1#S4.T6)

# Method

추론은 질의 정합, 4D 인식과 움직임 측정, 근거를 이용한 답변 순으로 진행된다. 답변을 만드는 VLM이 질의 정합도 수행한다. VLM과 4D 인식 모델 L4P의 가중치는 고정된 상태다. 아래 구조도에서 바퀴의 점 궤적과 카메라 자세가 서로 다른 측정 경로로 들어간다.

# 핵심 그림

객체 움직임과 카메라 움직임을 각각 어디서 측정하는지, 그리고 질문에 필요한 값이 최종 답변 입력으로 어떻게 들어가는지 보여 주는 전체 구조도를 골랐다.

![영상과 질문에서 VLM이 바퀴와 시작 구간, 회전을 선택한다. L4P가 바퀴 위 점들을 추적하고 카메라 광선과 깊이를 추정한다. 질문에 맞는 회전 방향과 크기를 문장으로 만들어 VLM이 원본 영상과 함께 읽는다.](/papers/assets/vlm/grounding-video-understanding-in-4d-motion-evidence/figure-2.png)

> Figure 2. 바퀴의 회전 질문을 예로 든 전체 추론 흐름. Zhang 외, [원문 Figure 2](https://arxiv.org/html/2612.47136v1#S1.F2)의 이미지. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 수정 없이 게재.

1. **질문에서 대상을 고른다.** 정답 선택지를 빼고 질문을 읽어 대상, 시간 범위, 필요한 운동량을 고른다. VLM은 대상이 처음 보이는 프레임에 상자를 잡고 뒤쪽 프레임에서도 다시 찾는다. 식 (1)은 상자의 가로·세로 35%, 65% 위치를 조합해 네 개의 초기 추적점을 놓는다.
2. **L4P 출력에서 두 종류의 움직임을 측정한다.** 객체 경로에서 식 (2)는 두 프레임에 모두 보이는 점들의 좌표 이동 중앙값을 구한다. 화면상 속도는 관측 가능한 인접 구간의 이동 길이를 합한 뒤 그 구간들의 시간 합으로 나눈 값이다. 깊이 변화는 끝과 시작의 카메라 기준 깊이 비율로 표시한다. 식 (3)은 점 배치에 2D 유사변환을 맞춰 화면 평면의 회전각을 추정한다. 카메라 경로는 광선과 깊이로 자세를 복원하고, 식 (4)에서 각 클립의 첫 프레임을 기준으로 이동과 회전을 나타낸다.
3. **측정값을 문장으로 바꿔 답한다.** 식 (5)는 질문에 해당하는 측정값을 골라 객체, 시간 범위, 방향, 크기를 담은 문장 목록으로 만든다. 식 (6)에서 VLM은 이 목록을 원본 영상 및 질의와 함께 읽어 답한다. 프레임에 궤적을 그리는 MaP와 비교하면, 여기서는 계산을 끝낸 운동량이 텍스트로 전달된다. [원문 §3](https://arxiv.org/html/2612.47136v1#S3)

# Experiments / Results

5개 VLM을 TOMATO, TVBench, VLM4D, ChaChaBench, CameraBench에서 평가했다. 모든 방법의 영상 프레임 예산은 32장이다. Baseline은 영상으로 직접 답하고, MaP는 추적 궤적을 프레임에 표시한다. LLoVi는 구간별 캡션을 사용하며, SFT는 1만 5천 개의 움직임 QA·캡션 예제로 답변 모델을 미세조정한다. [원문 §4.1](https://arxiv.org/html/2612.47136v1#S4.SS1)

## 주요 실험 결과

아래 주 실험은 Qwen3-VL-8B에서 영상만 입력한 Baseline과 비교했다. CameraBench의 macro AP와 이진 정확도는 별도 지표다.

| 벤치마크 / 지표 (%, ↑)  | 제안 방법 | 영상만 입력 |     차이 | 출처                                                 |
| ----------------------- | --------: | ----------: | -------: | ---------------------------------------------------- |
| ChaChaBench 정확도      |     70.00 |       35.67 | +34.33%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |
| CameraBench macro AP    |     60.99 |       36.10 | +24.89%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |
| CameraBench 이진 정확도 |     82.75 |       81.60 |  +1.15%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |
| TOMATO 정확도           |     40.09 |       31.40 |  +8.69%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |
| TVBench 정확도          |     56.05 |       52.52 |  +3.53%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |
| VLM4D 정확도            |     59.91 |       55.95 |  +3.96%p | [Table 1](https://arxiv.org/html/2612.47136v1#S3.T1) |

카메라 움직임을 묻는 ChaChaBench에서 차이가 가장 컸다. 같은 모델의 TOMATO에서 MaP는 32.61%, LLoVi는 22.71%, SFT는 37.40%였다. 제안 방법은 이 중 가장 높은 SFT보다 2.69%p 앞섰다. 반면 InternVL3-14B의 VLM4D에서는 SFT가 63.22%로 제안 방법의 59.03%보다 높았다. [원문 Table 1](https://arxiv.org/html/2612.47136v1#S3.T1)

| Qwen3-VL-8B 제거 실험 / 정확도 (%, ↑) | 완전한 증거 | 비교 조건                            | 비교 점수 |     차이 | 출처                                                 |
| ------------------------------------- | ----------: | ------------------------------------ | --------: | -------: | ---------------------------------------------------- |
| TOMATO 전체 1,484문항                 |       40.09 | 대상과 상자 정보만 제공              |     35.18 |  +4.91%p | [Table 3](https://arxiv.org/html/2612.47136v1#S4.T3) |
| TOMATO 전체 1,484문항                 |       40.09 | 짧은 구간별 측정 생략                |     36.93 |  +3.16%p | [Table 5](https://arxiv.org/html/2612.47136v1#S4.T5) |
| ChaChaBench, 동일 카메라 측정값       |       70.00 | 방향 단어 대신 부호 규칙과 수치 사용 |     49.33 | +20.67%p | [Table 6](https://arxiv.org/html/2612.47136v1#S4.T6) |

상자 정보만 줬을 때와 비교해도 TOMATO에서 4.91%p 차이가 났다. 시간 표기만 지웠을 때는 38.48%로, 짧은 구간의 측정값을 지운 36.93%보다 높았다. 가속이나 감속을 묻는 질문에서는 시간 이름표보다 각 구간에서 실제로 관측한 변화가 더 많은 정보를 준다는 해석과 맞는다. [원문 Table 5](https://arxiv.org/html/2612.47136v1#S4.T5)

# Limitations / Discussion

- **기준 좌표계.** 객체 궤적에는 카메라 움직임의 영향이 남는다. 깊이도 카메라 기준의 상대 비율이다. 이동 카메라에서 객체의 실제 3D 변위를 복원하는 과제에는 별도 검증이 필요하다. [원문 §3.2](https://arxiv.org/html/2612.47136v1#S3.SS2)
- **정합과 추적 품질.** 객체 추적이 필요한 TOMATO 350문항에서 객체 위 점 대신 고정 격자점을 쓰면 정확도가 47.14%에서 33.71%로 내려갔다. 이 수치는 전체 TOMATO 표와 평가 범위가 다르다. [원문 Figure 4(b)](https://arxiv.org/html/2612.47136v1#S4.F4)
- **추론 비용.** 단일 GPU의 Qwen3-VL-8B에서 TOMATO 문항당 0.50초가 4.89초로 늘었다. VLM4D에서는 제안 방법이 8.17초로 MaP의 5.53초보다 느렸다. [원문 Table 2](https://arxiv.org/html/2612.47136v1#S4.T2)

# 내가 이해한 핵심

이 논문에서 가장 눈에 띄는 선택은 영상을 본 VLM에 다시 움직임을 묘사해 달라고 하는 대신, 질문을 측정 요청으로 바꾸는 것이다. 특히 카메라 움직임 실험은 같은 관측치라도 숫자의 부호를 해석하는 부담과 속도나 방향을 판단하는 부담이 다르다는 점을 보여 준다. 추적점이 올바른 물체 위에 있어야 표현의 개선도 의미가 있다.

# 다음에 연결해서 읽을 논문

- [Before It Fades](/papers/vlm/before-it-fades-reinforcing-temporal-representations-in-videollms) — 추론 중 시간 표현을 모델 내부에서 강화하는 접근을 비교할 수 있다.
- [Thinking with Spatial Evidence](/papers/vlm/thinking-with-spatial-evidence-3d-grounded-video-reasoning) — 비디오 공간 추론에 기하 근거를 학습으로 연결하는 방식과 비교할 수 있다.
- [PROVE](/papers/vlm/prove-probabilistic-reasoning-over-visual-evidence) — 정지 이미지에서 질문에 맞는 시각 근거를 수집한 뒤 답변을 추론하는 사례다.
