---
title: "What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models"
date: 2026-12-18
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ICLR 2027 확인 필요 (arXiv 저자 코멘트 기준 accepted, 공식 proceedings 미확인)"
authors: "Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer"
paper: "https://arxiv.org/abs/2612.29446"
code: "https://github.com/mbzuai-oryx/Grounded-Self-Evolving-Curriculum"
project: "https://mbzuai-oryx.github.io/Grounded-Self-Evolving-Curriculum/"
thumbnail: "/papers/assets/vlm/what-to-trust-what-to-learn-grounded-self-evolving-mllms/grounded-curriculum-pipeline.svg"
---

# 한 줄 요약

Self-evolving MLLM이 자기 답변의 다수결과 엔트로피를 학습 신호로 재사용할 때 확신하는 오류와 무효 질문을 강화하는 문제를, frozen detector의 supported answer set과 실제 probe 향상도 기반 curriculum으로 분리해 Qwen3.5-9B의 11개 벤치마크 평균을 75.58%에서 78.61%로 높인다.

# 논문 정보

- 제목: What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models
- 저자: Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer
- 발표: ICLR 2027 확인 필요. arXiv 저자 코멘트에는 accepted로 적혀 있으나 공식 proceedings는 2026-12-18 기준 확인하지 못함. arXiv:2612.29446v1 (2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.29446) · [HTML](https://arxiv.org/html/2612.29446) · [PDF](https://arxiv.org/pdf/2612.29446)
- 코드/프로젝트: [프로젝트 페이지](https://mbzuai-oryx.github.io/Grounded-Self-Evolving-Curriculum/) · [GitHub](https://github.com/mbzuai-oryx/Grounded-Self-Evolving-Curriculum)
- 키워드: self-evolving MLLM, grounded curriculum, visual evidence, pseudo-label, proposer–solver, hallucination

# 핵심 아이디어

기존 self-evolving loop는 한 모델에서 파생한 Proposer가 이미지 질문을 만들고, Solver의 반복 응답 중 다수 답을 정답처럼 사용한다. 질문이 좋은지는 Solver 응답 엔트로피로 판단한다. 이 닫힌 고리는 두 신호 모두를 Solver 자신에게서 얻기 때문에 다음 오류를 구별하지 못한다.

- **Solver bias:** 다섯 응답이 모두 같은 오답이면 vote count만으로는 만장일치 정답과 구별할 수 없다. POPE와 HallusionBench의 7개 checkpoint에서 이런 만장일치 오류는 잘못된 다수결의 14.5–76.7%였다.
- **Proposer bias:** 높은 불확실성이 꼭 학습 가치가 높은 질문을 뜻하지 않는다. 실행 가능한 합성 장면에서 entropy reward로 Proposer를 학습하자 무효 질문 비율이 20.8%에서 36.5%로 늘었다.

논문은 **무엇을 믿을지**와 **무엇을 배울지**를 분리한다. frozen RT-DETRv2가 이미지의 객체와 box를 검출하고 deterministic compiler가 관계 질문과 detector-supported answer set `W(I,q)`를 만든다. Solver는 자기 다수결 대신 `W`의 전체 확률을 높이고, Proposer는 질문이 별도 probe에서 Solver를 얼마나 개선했는지로만 보상받는다.

# VLM 관점에서 중요한 이유

- **자기합의는 독립적인 근거가 아니다.** 여러 번 같은 답을 냈다는 사실은 오류가 상관되어 있을 때 label 신뢰도를 보장하지 않는다. VLM의 hallucination을 같은 VLM의 vote로 교정하는 self-training 설계에 직접적인 경고다.
- **외부 grounding의 역할을 teacher model과 구분한다.** detector는 자연어 답을 대신 생성하지 않고, 시각적으로 지지되는 답의 집합만 구성한다. 학습 신호가 Solver의 언어 prior와 분리된다.
- **curriculum의 보상을 난이도 대신 인과적 학습 진전으로 정의한다.** 질문 전후의 entropy가 아니라 matched trial update 뒤 held-out probe의 변화량을 쓴다.
- **주요 성능 이득의 출처를 분해한다.** detector evidence target이 대부분의 개선을 만들고 learned Proposer의 추가 이득은 더 작다. self-evolution이라는 이름 아래 supervision 품질과 curriculum 효과를 섞지 않아야 함을 보여준다.

# Method

먼저 frozen detector가 unlabeled image `I`의 category와 bounding box를 반환한다. fixed compiler는 수평 관계(left/right)와 수직 관계(above/below)를 결합한 질문 `q`를 만들고, 두 관계를 동시에 만족하는 모든 검출 category를 `W(I,q)`에 넣는다. support가 없는 질문은 버리고 여러 답이 가능하면 하나로 임의 축소하지 않는다. Solver는 box나 `W`를 보지 않고 원래 이미지와 질문만 입력받는다.

완전한 답 `a`의 log-probability를 `ℓθ(a|I,q)`라 하면 Solver는 supported event의 주변우도를 최대화한다.

$$
\mathcal{L}_S(I,q)=-s_\theta(I,q),\qquad
s_\theta(I,q)=\log\sum_{a\in W(I,q)}\exp \ell_\theta(a\mid I,q).
$$

Proposer `πφ`는 정답 집합을 보지 않고 이미지와 candidate question만으로 usefulness를 점수화한다. 매 window에서 같은 초기 Solver·optimizer·random state를 복제해 질문 batch `B0`, `B1`로 각각 두 번 갱신하고, 64개 별도 probe에서 supported-set log-probability의 향상 `U0`, `U1`을 잰다.

$$
U_b=\frac{1}{|\mathcal P|}\sum_{(I,q)\in\mathcal P}
\left[s_{\theta_b}(I,q)-s_\theta(I,q)\right],\qquad
\Delta=U_0-U_1.
$$

이 차이로 더 큰 학습 진전을 만든 질문의 log-probability를 올린다. 실제 Solver 계보는 성능이 좋은 branch를 고르는 대신 독립적인 fair coin으로 정해 selection bias를 막는다. 8,000번의 Solver update가 끝나면 detector, compiler, Proposer는 모두 제거되고 Solver만 일반 VLM처럼 추론한다.

# 핵심 그림

![검출 근거로 질문과 supported answer set을 만들고 두 동일한 Solver branch의 probe 향상도 차이로 Proposer를 갱신한 뒤 추론에는 Solver만 남기는 grounded learning curriculum](/papers/assets/vlm/what-to-trust-what-to-learn-grounded-self-evolving-mllms/grounded-curriculum-pipeline.svg)

> 논문 Figure 3과 식 (2)–(4)를 바탕으로 재구성한 grounded learning curriculum. 원문: [Figure 3 및 Section 4](https://arxiv.org/html/2612.29446#S4.F3). 재구성 SVG에는 논문 원본 이미지를 포함하지 않았다.

구조 그림을 선택한 이유는 이 논문의 핵심이 새 backbone이 아니라 **신뢰할 target과 학습할 question을 서로 다른 근거로 정하는 훈련 loop**이기 때문이다. 학습 때 입력 이미지 → frozen detector → fixed compiler가 질문과 `W(I,q)`를 만들고, Proposer가 두 질문 batch를 표본화한다. 동일 상태의 Solver 두 개는 각 batch로 잠깐 갱신된 뒤 별도 probe에서 비교되며, `Δ=U0-U1`만 Proposer credit으로 돌아간다. 반면 Solver loss는 `W`의 총 확률만 높인다. 기존 방식의 “Solver vote → Solver label” 고리를 외부 visual witness로 끊는 것이 가장 큰 차이다. 추론 때는 이 바깥 loop와 detector 없이 이미지·질문 → Solver 답변 경로만 남는다.

# Experiments / Results

## 주요 실험 결과

원문 Table 1은 세 Qwen backbone을 같은 curriculum에서 8,000 Solver update 전후로 평가한다. 아래는 Qwen3.5-9B의 동일 protocol 비교이며 thinking은 끄고, greedy decoding과 benchmark별 deterministic parser를 사용한다. 값은 accuracy(%, ↑), Ours는 3개 seed 평균이다.

| 설정                | 11-benchmark 평균 (%, ↑) | CV-Bench (%, ↑) | MMBench (%, ↑) | MathVista (%, ↑) | POPE (%, ↑) | Base 대비 평균 | 출처    |
| ------------------- | -----------------------: | --------------: | -------------: | ---------------: | ----------: | -------------: | ------- |
| Qwen3.5-9B Base     |                    75.58 |           86.16 |          83.51 |            53.80 |       89.28 |              — | Table 1 |
| Grounded curriculum |                    78.61 |           91.01 |          88.31 |            57.93 |       90.88 |        +3.03%p | Table 1 |

가장 큰 향상은 훈련 grammar와 가까운 공간·객체 관계 benchmark인 CV-Bench **+4.85%p**, MMBench **+4.80%p**였다. 반대로 grammar가 다루지 않는 ChartQA는 86.12%에서 86.52%로 **+0.40%p**에 그쳤다. Qwen2.5-VL-7B와 Qwen3-VL-8B의 11개 benchmark 평균도 각각 +2.88%p, +2.60%p 올랐다.

Table 3의 구성요소 비교가 더 중요하다. 모두 같은 Qwen3.5-9B 초기값과 8,000 update를 사용한다.

| Solver target | Proposer credit    | In-domain (%, ↑) | 11-benchmark 평균 (%, ↑) | Base 대비 평균 | 출처    |
| ------------- | ------------------ | ---------------: | -----------------------: | -------------: | ------- |
| Base          | —                  |            69.82 |                    75.58 |              — | Table 3 |
| Agreement     | Entropy (EvoLMM형) |            72.00 |                    75.99 |        +0.41%p | Table 3 |
| Agreement     | Progress           |            72.41 |                    76.18 |        +0.60%p | Table 3 |
| Evidence      | Frozen             |            82.29 |                    77.31 |        +1.73%p | Table 3 |
| Evidence      | Progress           |            84.63 |                    78.61 |        +3.03%p | Table 3 |

같은 progress credit에서도 agreement target 76.18%보다 evidence target 78.61%가 **+2.43%p** 높다. evidence target을 고정하면 learned Proposer는 frozen Proposer보다 **+1.30%p** 추가 개선한다(논문 보고 95% CI [0.80, 1.80]). 즉 “무엇을 믿을지”의 수정이 주효하고 “무엇을 배울지”의 학습은 그 위에 더 작은 이득을 얹는다.

오류 사례 분석에서도 detector가 만장일치 Solver 오류와 다른 답을 지지한 44개 문항에서 agreement training은 하나도 고치지 못했지만 evidence training은 3개 seed의 132개 예측 중 47개, **36%**를 교정했다. 다만 detector가 같은 오류를 낸 25개 문항에서는 evidence 예측도 96%가 여전히 틀렸다.

# Limitations / Discussion

- frozen detector의 근거도 불완전하다. COCO annotation으로 대조한 detector-supported claim의 10.9%(239/2,191)가 틀렸고, detector와 Solver가 같은 오류를 공유하면 loop를 끊지 못한다.
- question grammar는 object category의 left/right와 above/below conjunction에 한정된다. 공간 관계 benchmark는 크게 좋아졌지만 ChartQA처럼 OCR·chart parsing이 필요한 능력에는 거의 전이되지 않는다.
- 851개 teaching question 중 여러 supported answer를 가진 것은 75개뿐이라 대부분은 set likelihood가 일반 단일-label likelihood와 같다.
- detector-supervised target만으로 평균 +1.73%p를 얻고 learned Proposer의 추가 이득은 +1.30%p다. self-evolving curriculum보다 더 좋은 외부 pseudo-label supervision이 주된 기여라는 해석이 가능하다.
- Proposer는 이미지당 2–4개 candidate만 고르며, 고정된 64개 reward probe에 과적합할 수 있다. fresh probe에서는 frozen 대비 이득이 +3.65±0.90%p에서 +2.07±0.65%p로 줄었다.
- paired-progress는 두 Solver branch의 trial update와 probe evaluation이 필요하다. 논문은 window당 77초로 frozen Proposer의 70초, single-branch fine-tuning의 38초보다 비싸다고 보고한다.
- 일부 benchmark 이득은 짧은 generation limit에서 간결한 답이 truncation을 줄인 효과를 포함한다. 저자는 더 긴 limit와 direct-answer prompt에서도 핵심 이득이 남는다고 분석하지만, 성능 전체를 시각 reasoning 향상으로만 읽으면 안 된다.

# 내가 이해한 핵심

가장 중요한 메시지는 **모델의 반복된 확신은 새로운 증거가 아니라 상관된 표본**이라는 점이다. self-training에서 vote 수를 늘리는 것만으로 epistemic grounding을 만들 수 없다. 최소한 label을 정하는 경로에는 현재 Solver의 언어 prior와 독립적인 witness가 필요하다.

동시에 이 논문은 “self-evolving”의 효과를 과장하지 않게 해 준다. 실험상 큰 폭은 detector-supported target에서 나오고, 질문 선택 정책은 그 다음이다. 따라서 앞으로는 OCR, depth, segmentation, program executor처럼 서로 다른 도구가 만드는 근거의 오류율을 먼저 측정하고, Proposer가 어떤 도구·질문이 현재 Solver에 실제 진전을 주는지 선택하도록 확장하는 편이 자연스럽다. 핵심은 자기생성 데이터의 양이 아니라 **독립적인 근거와 측정 가능한 학습 진전**이다.

# 다음에 연결해서 읽을 논문

- [EvoLMM: Evolving Large Multimodal Models via Self-Training](https://arxiv.org/abs/2510.16186) — Solver entropy와 majority vote를 쓰는 비교 대상이며 두 bias가 생기는 출발점을 이해할 수 있다.
- [MM-Zero: Self-Evolving Multi-Modal Models from Zero Data](https://arxiv.org/abs/2603.09206) — 무라벨 self-evolution에서 질문 생성과 반복 학습을 어떻게 구성하는지 비교하기 좋다.
- [SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities](https://arxiv.org/abs/2401.12168) — 외부 기하·공간 근거로 VLM을 감독하는 접근과 이번 curriculum의 차이를 볼 수 있다.
