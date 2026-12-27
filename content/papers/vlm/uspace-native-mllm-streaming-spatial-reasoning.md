---
title: "One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "arXiv (학회 발표 여부 확인 필요)"
authors: "Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai"
paper: "https://arxiv.org/abs/2612.41456"
code: "https://github.com/H-EmbodVis/Uspace"
project: "https://h-embodvis.github.io/Uspace/"
thumbnail: "/papers/assets/vlm/uspace-native-mllm-streaming-spatial-reasoning/uspace-architecture.svg"
---

# 한 줄 요약

Uspace는 영상 프레임이 들어올 때마다 하나의 MLLM에서 깊이와 카메라 포즈를 예측하고, 질문에 답할 근거가 모였는지도 판단한다.

# 논문 정보

- 제목 — One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction
- 저자 — Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- 공개 — arXiv v1, 2026년 12월 24일(UTC) 제출. 학회 발표 여부는 확인 필요.
- 원문과 자료 — [arXiv](https://arxiv.org/abs/2612.41456) · [PDF](https://arxiv.org/pdf/2612.41456v1) · [프로젝트](https://h-embodvis.github.io/Uspace/) · [코드](https://github.com/H-EmbodVis/Uspace)
- 키워드 — 스트리밍 MLLM, 공간 질의응답, 온라인 3D 복원, 깊이 추정, 응답 시점

# 핵심 아이디어

프레임별 깊이와 카메라 포즈는 질문의 유무와 관계없이 예측한다. 공간 질의응답은 같은 인과적 문맥을 사용하며, 답할 수 있는 시점에만 문장을 생성한다. 프레임 사이의 대응은 비전 인코더 안에서 패치가 병합되기 전에 StreamLink가 계산한다.

# VLM 관점에서 중요한 이유

공간 질문의 점수만으로는 모델이 카메라 이동이나 거리를 얼마나 정확히 파악했는지 알기 어렵다. Uspace는 동일한 모델에서 깊이·포즈·답변 시점을 각각 측정할 수 있게 한다. Table 5의 공동 학습 비교는 깊이와 포즈를 감독했을 때 공간 질의 성능이 어떻게 달라지는지도 보여준다.

# Method

Qwen3.5 기반의 Uspace는 현재 프레임을 독립적으로 인코딩한 뒤, StreamLink에서 이전 프레임의 정보로 패치 토큰을 보강한다. 병합된 시각 토큰, 프레임별 `<camera>` 토큰, 질문이 하나의 인과적 문맥에 들어간다. 아래 그림은 이 문맥에서 기하 예측과 대화 출력이 어떻게 갈라지는지 보여준다.

# 핵심 그림

![현재 영상 프레임이 ViT와 StreamLink를 거쳐 인과적 LLM에 들어가고, 기하 헤드는 깊이·포즈·스케일을, 언어 헤드는 대기 또는 답변 상태와 답변을 내보내는 구조](/papers/assets/vlm/uspace-native-mllm-streaming-spatial-reasoning/uspace-architecture.svg)

> 영상 프레임 하나를 처리할 때의 Uspace 아키텍처. 논문 내용을 바탕으로 재구성했다. [원문 Figure 2 및 §3](https://arxiv.org/html/2612.41456v1#S3.F2)

구조도를 골랐다. 기하 출력과 응답 시점 결정이 같은 LLM에서 나온다는 설계와, 그 앞에서 StreamLink가 맡는 역할을 한 장에서 볼 수 있기 때문이다.

- **입력과 프레임 대응** — ViT의 16×16 픽셀 패치가 병합되기 전에 StreamLink의 트랜스포머 블록 4개를 통과한다. 식 (1)의 캐시는 첫 프레임 패치, 현재 프레임을 포함한 최근 8개 프레임의 패치, 현재까지의 카메라 토큰을 제공한다. 첫 프레임은 좌표계 기준이고, 최근 패치는 자세한 프레임 간 대응을, 카메라 토큰은 누적 경로를 담는다.
- **LLM으로 연결** — 식 (2)의 두 영 초기화 선형층이 StreamLink의 정보를 원래 패치 경로와 `<camera>` 토큰 임베딩에 잔차로 더한다. 이 덕분에 학습 초기에는 사전학습 모델의 출력을 보존한다. 시간 대응은 패치 해상도에서 먼저 계산되고, 기하 출력은 이후 LLM의 은닉 상태에서 읽어낸다.
- **출력과 추론** — DPT 헤드는 여러 LLM 층의 시각 토큰에서 조밀한 깊이를 복원한다. 포즈·스케일 헤드는 마지막 층의 `<camera>` 상태를 사용한다. 이동과 깊이의 기준은 첫 프레임 평균 유효 깊이다. 언어 헤드는 질문이 없으면 `<silence>`, 증거가 부족하면 `<standby>`, 답할 수 있으면 `<response>`와 답변을 생성한다.
- **학습** — 식 (3)은 로그 깊이, 포즈, 절대 스케일, StreamLink의 보조 포즈, 대화 손실을 합한다. 보조 포즈 헤드는 학습 중에만 사용한다. Uspace-4B의 학습에서 기하 윈도우를 처리하는 GPU 비중은 95%에서 30%로 줄었고, 나머지는 언어 샘플을 처리했다. [원문 §3–4.1](https://arxiv.org/html/2612.41456v1#S3)

# Experiments / Results

저자들은 기하 모델을 동일한 채점 코드로 평가하고, 공간 질의 모델은 공식 추론 코드로 동일한 프로토콜에서 평가했다. 표에는 온라인 기하 비교, 스트리밍 응답 시점 비교, 32프레임 오프라인 공간 질의, 학습 절제 실험을 각각 표시했다.

## 주요 실험 결과

| 벤치마크 / 지표                                  |   Uspace-4B 또는 해당 변형 |                           비교 기준 |    차이 | 출처                                                 |
| ------------------------------------------------ | -------------------------: | ----------------------------------: | ------: | ---------------------------------------------------- |
| KITTI 온라인 영상 깊이, AbsRel ↓ (무차원)        |                      0.077 |                         CUT3R 0.111 |  −0.034 | [Table 1](https://arxiv.org/html/2612.41456v1#S4.T1) |
| KITTI 온라인 영상 깊이, δ₁ ↑ (%)                 |                       94.4 |                          CUT3R 88.3 |  +6.1%p | [Table 1](https://arxiv.org/html/2612.41456v1#S4.T1) |
| Stream3D-Bench 온라인, 응답 시점 정확도 ↑ (%)    |                       96.1 |                Stream3D-VLM-4B 68.5 | +27.6%p | [Table 2](https://arxiv.org/html/2612.41456v1#S4.T2) |
| VSI-Bench 오프라인 32프레임, 평균 점수 ↑         |                       74.2 |                  Cambrian-P-7B 67.2 |  +7.0점 | [Table 2](https://arxiv.org/html/2612.41456v1#S4.T2) |
| Sintel 영상 깊이 절제, AbsRel ↓ (무차원)         |      전체 StreamLink 0.322 | 현재 프레임만 보는 StreamLink 0.366 |  −0.044 | [Table 4](https://arxiv.org/html/2612.41456v1#S4.T4) |
| VSI-Bench, 같은 100K 언어 샘플에서의 평균 점수 ↑ | Base + 공동 기하 감독 63.8 |               Base + 언어 감독 54.2 |  +9.6점 | [Table 5](https://arxiv.org/html/2612.41456v1#S5.T5) |

KITTI의 δ₁은 원문 비율을 백분율로 옮겼다. 여기서 δ₁은 깊이 예측이 정답과 1.25배 이내인 픽셀의 비율이다. KITTI에서 CUT3R보다 깊이 오차가 작았고, Sintel 절제 실험에서도 현재 프레임만 쓰는 모델보다 과거 프레임을 연결한 모델의 오차가 작았다. Co3Dv2 상대 포즈 AUC는 75.80 대 75.35로 격차가 작았으며, ETH3D 점군 완전성 오차는 Uspace가 0.847, CUT3R이 0.730으로 CUT3R이 앞섰다. [원문 Table 1 및 Table 4](https://arxiv.org/html/2612.41456v1#S4.T1)

# Limitations / Discussion

- 프레임당 약 33ms는 단일 H100의 프레임 처리 측정값이다. 전체 어텐션 층의 KV 캐시와 StreamLink의 프레임별 카메라 토큰은 영상이 길어질수록 늘어난다. [원문 Figure 5 및 §6](https://arxiv.org/html/2612.41456v1#S5.F5)
- 시점이 크게 바뀌면 상대 포즈 오차가 커진다. 저자 분석에서 ETH3D의 카메라 정보를 정답으로 대체하자 완전성 오차가 0.847에서 0.192로 내려갔다. [원문 §5.2](https://arxiv.org/html/2612.41456v1#S5.SS2)
- 응답 시점의 27.6%p 차이는 Stream3D-Bench의 정의에 따른 결과다. Table 2에서 응답 시점 점수가 없는 모델은 전체 영상을 본 뒤 답했으므로, 여기서는 시점을 평가받은 온라인 모델만 비교했다. [원문 Table 2](https://arxiv.org/html/2612.41456v1#S4.T2)

# 내가 이해한 핵심

가장 직접적인 근거는 100K 언어 샘플을 고정한 Table 5다. 같은 기반 모델에 기하 감독을 더하자 VSI-Bench가 9.6점 올랐다. 한편 ETH3D에서는 깊이 예측만으로 장면을 잘 복원하기 어려웠다. 이 두 결과를 함께 보면 기하 감독이 공간 답변에 도움이 된다는 주장과, 큰 시점 변화에도 일관된 3D 지도를 만든다는 주장을 각각 평가할 수 있다.

# 다음에 연결해서 읽을 논문

- **Cambrian-P: Pose-grounded Video Understanding** — 포즈 예측을 결합한 스트리밍 공간 이해와 Uspace의 조밀한 깊이·포즈 동시 출력을 비교한다. [논문](https://arxiv.org/abs/2605.22819)
- **Continuous 3D Perception Model with Persistent State (CUT3R)** — 스트리밍 3D 전용 모델의 상태 갱신과 점군 복원 성능을 대조한다. [Uspace의 참고문헌 60](https://arxiv.org/html/2612.41456v1#bib.bib60)
- **Thinking in Space** — VSI-Bench가 수치 추정과 객관식 공간 질문을 어떻게 구성하는지 확인한다. [Uspace의 참고문헌 74](https://arxiv.org/html/2612.41456v1#bib.bib74)
