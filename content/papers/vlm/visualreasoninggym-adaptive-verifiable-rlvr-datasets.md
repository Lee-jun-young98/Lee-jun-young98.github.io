---
title: "VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images"
date: 2026-12-16
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요 (arXiv:2612.24740v1)"
authors: "Ashkan Mirzaei, Ximing Lu, Muhammad Khalifa, Aviral Kumar, Karan Sapra, Atefeh Sohrabizadeh, Yejin Choi, Jan Kautz, David Acuna"
paper: "https://arxiv.org/abs/2612.24740"
code: ""
project: "https://research.nvidia.com/labs/lpr/visualreasoninggym"
thumbnail: "/papers/assets/vlm/visualreasoninggym-adaptive-verifiable-rlvr-datasets/visualreasoninggym-pipeline.svg"
---

# 한 줄 요약

VisualReasoningGym은 고정된 이미지–질문 쌍을 이미지별 생성 환경으로 바꾸고, 정책의 현재 능력에 맞춰 검증 가능한 시각 하위 질문과 기호 프로그램의 합성 난이도를 조절해 Qwen3-VL-8B의 held-out 정확도를 53.11%에서 70.97%로 높인다.

# 논문 정보

- 제목: VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images
- 저자: Ashkan Mirzaei, Ximing Lu, Muhammad Khalifa, Aviral Kumar, Karan Sapra, Atefeh Sohrabizadeh, Yejin Choi, Jan Kautz, David Acuna
- 발표: venue 확인 필요, arXiv:2612.24740v1 (2026-12-15)
- 링크: [arXiv](https://arxiv.org/abs/2612.24740) · [HTML](https://arxiv.org/html/2612.24740) · [PDF](https://arxiv.org/pdf/2612.24740)
- 코드/프로젝트: [NVIDIA Research 프로젝트 페이지](https://research.nvidia.com/labs/lpr/visualreasoninggym) · 논문에 공개 코드 저장소는 명시되지 않음 (2026-12-16 확인)
- 키워드: multimodal RLVR, adaptive curriculum, compositional visual reasoning, verifiable reward, VQA, GRPO

# 핵심 아이디어

고정 VQA 데이터셋은 같은 질문이 어떤 모델에는 너무 쉽고 다른 모델에는 너무 어려울 수 있다. GRPO처럼 한 질문에서 여러 응답을 뽑는 RLVR에서는 전부 정답이거나 전부 오답이면 상대 advantage가 0이 되어 학습 신호가 사라진다. 실제로 동일 A-OKVQA 질문의 Goldilocks yield(8개 rollout 중 정답과 오답이 모두 나온 비율)는 Qwen2.5-VL-7B에서 68.4%였지만 Qwen3-VL-8B에서는 6.2%였다.

VisualReasoningGym은 질문을 데이터의 고정 항목이 아니라 다음 생성기의 출력으로 본다.

$$
(q,y)\sim G(I,M,\mathcal F,d).
$$

이미지 (I), 정규화된 메타데이터 (M), 실행 가능한 프로그램 집합 \(\mathcal F\), 난이도 (d)로부터 매번 새 질문 (q)와 정확한 정답 (y)를 만든다. 정책이 현재 최고 난이도에서 충분히 성공하면 다음 단계를 열고, 같은 이미지에서도 더 많은 시각 하위 질문을 합성한다.

# VLM 관점에서 중요한 이유

- **데이터의 학습 가치를 모델에 상대적인 양으로 본다.** 질문 자체가 좋고 나쁜 것이 아니라 현재 정책에서 mixed rollout을 만드는지가 중요하다는 진단이다.
- **실제 이미지를 버리지 않고 난이도를 늘린다.** 합성 이미지를 새로 렌더링하는 대신 기존 자연 이미지·과학 그림·문서와 주석을 34종 시각 원자 과제로 재사용한다.
- **지각과 추론을 동시에 요구하면서 정답은 정확히 계산한다.** 모델은 이미지에서 각 값을 읽어야 하지만 최종 target은 26종 기호 프로그램이 계산하므로 free-form 교사 모델 판정에만 의존하지 않는다.
- **벤치마크와 훈련 환경이 같은 추상화를 공유한다.** 훈련에서는 rollout 피드백으로 난이도를 올리고, 평가에서는 D0부터 실패 지점까지 올라가 compositional proficiency를 잰다.

# Method

오프라인 단계는 9개 소스 데이터셋의 이미지와 기존 주석을 메타데이터 (M)으로 정규화한다. 필요한 경우 VLM이 객체·문자를 제안하고, SAM 3가 반환한 비어 있지 않은 mask 수와 객체 count가 일치하는 class만 남긴다. 자연 장면에는 Depth Anything 3의 상대 깊이도 추가한다. 이 메타데이터로 존재·개수, 면적·깊이·위치, OCR·색상, box·화살표 참조를 포함한 34종 원자 과제를 만든다.

온라인 단계에서는 난이도 (d)가 정한 개수 (n(d))만큼 원자 질문과 정수 답을 표본화하고, 26종 실행 가능한 프로그램 가운데 하나가 최종 답을 계산한다.

$$
(q_i,a_i)=g_{k_i}(I,M;\xi_i),\qquad
y=f_\phi(a_1,\ldots,a_{n(d)}).
$$

D0은 원자 질문 하나이며, D1–D7은 3개에서 9개의 원자 질문을 합성한다. 모델은 이미지, 원자 질문들, 최종 연산 지시만 보고 중간 정답 (a_i)는 받지 않는다.

훈련에서는 이미지별로 최대 3개의 열린 난이도를 유지한다. 현재 최고 단계에서 최소 16 rollout 누적 정확도가 70% 이상이면 다음 단계를 열고, 가장 높은 세 단계만 sampling window에 둔다. GRPO reward는 정답 0.9와 출력 형식 0.1이며, 별도의 난이도 추정 inference 없이 기존 rollout을 curriculum 통계에 재사용한다.

# 핵심 그림

![기존 이미지와 주석을 메타데이터로 정규화한 뒤 여러 시각 원자 질문을 만들고, 실행 가능한 기호 프로그램으로 최종 정답을 계산하며, 정책의 rollout 성공률에 따라 난이도를 올려 GRPO를 갱신하는 VisualReasoningGym 파이프라인](/papers/assets/vlm/visualreasoninggym-adaptive-verifiable-rlvr-datasets/visualreasoninggym-pipeline.svg)

> 그림 3을 중심으로 논문 내용을 바탕으로 재구성한 VisualReasoningGym의 데이터 생성·정책 적응형 훈련 파이프라인. 원문: [Figure 3 및 Section 3](https://arxiv.org/html/2612.24740#S3.F3). 재구성 SVG에는 논문 원본 이미지를 포함하지 않았다.

구조 그림을 선택한 이유는 이 논문의 핵심이 특정 VLM backbone보다 **정적 데이터셋을 정책 적응형 생성 환경으로 바꾸는 인터페이스**에 있기 때문이다. 입력 이미지와 기존 주석은 오프라인 정규화를 거쳐 재사용 가능한 (M)이 되고, 온라인 생성기는 (M)에서 정수 답을 갖는 원자 질문을 표본화한다. 기호 프로그램은 이 답들을 조합해 exact target을 계산한다. 모델의 rollout이 최고 열린 단계에서 70%를 넘으면 (d)가 증가하고 더 많은 원자 질문이 결합되므로, 학습이 진행될수록 같은 이미지가 더 어려운 문제를 제공한다. 추론 경로는 이미지·합성 질문 → VLM 응답 → 정답/형식 reward이며, curriculum 제어는 이 rollout 통계를 다시 입력으로 쓰는 바깥 고리다.

# Experiments / Results

## 주요 실험 결과

원문 Table 1은 VisualGym-Ladder-Full의 1,000개 이미지 환경과 D0–D7의 8,000개 질문을 사용한다. 질문마다 5개 응답을 표본화하며, accuracy는 전체 응답 정답률(%, ↑), pass@5 proficiency는 D0부터 연속 통과한 평균 단계 수(0–8, ↑), all levels passed는 5개 중 하나라도 정답인 응답 조합에서 D0–D7을 모두 통과한 이미지 비율(%, ↑)이다. 모든 Qwen 비교는 동일한 Qwen3-VL-8B-Thinking 초기값과 matched RL 설정을 사용한다.

| 학습 데이터 / curriculum | Accuracy (%, ↑) | Pass@5 proficiency (0–8, ↑) | All levels passed, pass@5 (%, ↑) | Base 대비 accuracy | 출처    |
| ------------------------ | --------------: | --------------------------: | -------------------------------: | -----------------: | ------- |
| Base                     |           53.11 |                        4.68 |                             40.5 |                  — | Table 1 |
| Text-only RLVE           |           57.05 |                        4.93 |                             43.3 |            +3.94%p | Table 1 |
| Direct source-task RLVR  |           56.82 |                        4.87 |                             42.4 |            +3.71%p | Table 1 |
| D0 원자 질문만           |           55.98 |                        4.94 |                             43.5 |            +2.87%p | Table 1 |
| 수동 난이도 schedule     |           65.25 |                        5.55 |                             53.4 |           +12.14%p | Table 1 |
| 정책 적응형 schedule     |           70.97 |                        6.07 |                             62.1 |           +17.86%p | Table 1 |

적응형 curriculum은 base보다 accuracy **+17.86%p**, full-ladder completion **+21.6%p**, pass@5 proficiency **+1.39단계** 높다. 원자 질문만 학습하거나 이미지를 제거한 text-only RL의 이득은 4%p 미만이므로, 성능 향상은 단순한 추가 RL보다 시각 grounding과 합성 추론, 정책 적응을 함께 쓴 결과로 해석하는 편이 타당하다. 수동 schedule과 비교해도 accuracy가 +5.72%p 높다.

외부 14개 설정의 평균은 base 52.69%에서 56.34%로 **+3.65%p** 올랐고 11/14 설정에서 향상됐다(Table 3). 같은 방법을 Nemotron-Omni-30B 계열에 적용했을 때도 VisualGym-Ladder accuracy가 51.86%에서 59.50%로 **+7.64%p** 올랐다(Table 4). 다만 외부 benchmark 중 ZEROBench-Sub는 DeltaPrompt 초기화에서 20.90%→20.66%로 -0.24%p 하락했다.

라벨 품질 감사에서는 7명이 MINI의 50개 이미지를 검토해 원자 질문의 2.17%를 오류로 표시했다. 오류가 만장일치로 확인된 5개 ladder를 제거해도 대표 모델의 pass@5 proficiency 변화는 최대 0.11단계였지만, 자동 annotation이 완전히 무오류인 것은 아니다.

# Limitations / Discussion

- 난이도 (d)는 원자 질문 개수를 늘리지만, 각 원자 지각 과제 자체의 난이도나 실제 reasoning depth를 보장하지 않는다. 저자도 (n(d))가 입력 수를 정할 뿐이라고 구분한다.
- 최종 정답만 맞으면 중간 지각 오류가 상쇄될 수 있다. 실제로 adaptive 모델의 정답 응답 중 최소 하나의 관찰 가능한 원자 오류를 포함한 비율이 28.1%였다. base 42.5%보다 낮지만 0은 아니다.
- 메타데이터 생성에 VLM, SAM 3, Depth Anything 3가 들어가며 2.17%의 감사 오류가 있었다. 기호 연산은 정확히 검증 가능해도 원자 label의 지각 정확성은 별도 문제다.
- 주 실험은 9개 소스 데이터셋, 정수형 원자 답, 26개 프로그램 family에 묶여 있다. 자유 형식 설명, 열린 세계 관계, 여러 이미지·비디오로 일반화되는지는 확인되지 않았다.
- 최종 답 추출·채점에는 GPT-4o-mini를 사용하고 CharXiv에는 별도 judge를 사용한다. 기호 target 자체는 exact하지만 실제 생성문 평가가 완전히 judge-free인 것은 아니다.
- 외부 전이는 11/14 또는 13/14 설정에서 좋아졌지만 모든 benchmark가 일관되게 상승하지는 않는다. 또한 venue와 공개 코드·데이터 저장소는 2026-12-16 기준 확인이 필요하다.

# 내가 이해한 핵심

이 논문은 RLVR의 데이터 병목을 “새 문제를 얼마나 많이 모으는가”보다 **같은 시각 근거에서 현재 모델에게 학습 가능한 문제를 계속 만들 수 있는가**로 다시 정의한다. 고정 질문이 포화돼도 이미지와 주석은 소진되지 않았다는 관찰이 가장 중요하다. 이미지별 생성기와 실행 가능한 프로그램을 두면, 데이터의 의미론적 근거는 유지하면서 질문의 조합 난이도만 정책에 맞춰 움직일 수 있다.

좋은 점은 curriculum과 검증 가능성을 동시에 얻는다는 것이다. 다만 exact final answer가 곧 faithful visual reasoning을 의미하지는 않는다. 다음 단계는 원자 답까지 직접 검증하는 process reward, 어려운 지각 과제를 별도로 조절하는 다축 curriculum, 그리고 이미지 하나를 넘어 multi-image·video 환경으로 생성기 추상화를 확장하는 것이다.

# 다음에 연결해서 읽을 논문

- [RLVE: Scaling Up Reinforcement Learning for Language Models with Adaptive Verifiable Environments](https://arxiv.org/abs/2511.07317) — text-only 환경에서 정책 적응형 난이도를 다루며, VisualReasoningGym의 curriculum 배경을 이해하기 좋다.
- [GQA: A New Dataset for Real-World Visual Reasoning and Compositional Question Answering](https://arxiv.org/abs/1902.09506) — 실제 이미지 scene graph에서 functional program 질문을 만드는 선행 방식과 online policy adaptation의 차이를 비교할 수 있다.
- [TRON: Targeted Rule-Verifiable Online Environments for Visual Reasoning RL](https://arxiv.org/abs/2606.01599) — 합성 시각 입력을 쓰는 동시기 adaptive visual RL 환경과 실제 이미지 재사용 방식의 차이를 볼 수 있다.
