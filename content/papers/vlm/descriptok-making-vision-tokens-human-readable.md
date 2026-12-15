---
title: "DescripTok: Making Vision Tokens Human-Readable"
date: 2026-12-15
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요 (arXiv:2612.22368v1)"
authors: "Amin Parchami-Araghi, Sukrut Rao, Thomas Wimmer, Jonas Fischer, Bernt Schiele"
paper: "https://arxiv.org/abs/2612.22368"
code: "https://github.com/m-parchami/DescripTok"
project: "https://m-parchami.github.io/DescripTok/"
thumbnail: "/papers/assets/vlm/descriptok-making-vision-tokens-human-readable/descriptok-architecture.png"
---

# 한 줄 요약

DescripTok은 각 불투명한 vision token을 자유 형식 자연어로 설명하고 다시 같은 표현 공간의 token으로 복원해, 평균 VQA 성능을 원본 대비 약 96% 유지하면서 표현을 사람이 읽고 직접 수정할 수 있게 만든다.

# 논문 정보

- 제목: DescripTok: Making Vision Tokens Human-Readable
- 저자: Amin Parchami-Araghi, Sukrut Rao, Thomas Wimmer, Jonas Fischer, Bernt Schiele
- 발표: venue 확인 필요, arXiv:2612.22368v1 (2026-12-14)
- 링크: [arXiv](https://arxiv.org/abs/2612.22368) · [HTML](https://arxiv.org/html/2612.22368v1) · [PDF](https://arxiv.org/pdf/2612.22368)
- 코드/프로젝트: [프로젝트 페이지](https://m-parchami.github.io/DescripTok/) · [GitHub](https://github.com/m-parchami/DescripTok) (2026-12-15 기준 코드·모델은 최종 점검 후 공개 예정, 저장소 라이선스 미표기)
- 키워드: vision-token interpretability, text bottleneck, token describer, token encoder, cycle consistency, GRPO, representation steering

# 핵심 아이디어

기존 LogitLens·LatentLens·SAE 계열은 하나의 시각 토큰을 `cat, black, fur` 같은 단어 목록으로 설명한다. 단어 목록은 속성 결합이나 공간 관계를 나타내기 어렵고, 설명이 실제 downstream 계산에 쓰이지 않는 post-hoc 분석이면 충실도도 보장하기 어렵다.

DescripTok은 시각 표현과 언어 사이에 **토큰별 자연어 auto-encoder**를 삽입한다.

1. **Token Describer \(\mathcal D\)**: 한 개의 visual token을 작은 Qwen2.5-0.5B 기반 언어모델에 넣어 자유 형식 설명 \(t_i\)를 생성한다.
2. **Token Encoder \(\mathcal E\)**: Flan-T5-base로 설명을 인코딩하고 attention pooling, 위치 조건, MLP를 거쳐 원래 차원의 visual token \(\hat V_i\)를 복원한다.
3. **계산 경로에 포함된 설명**: downstream LLM은 원본이 아니라 언어를 거쳐 복원된 토큰만 본다. 따라서 설명을 수정하면 모델이 실제로 받는 시각 표현도 바뀐다.
4. **2단계 학습**: 약 1,600만 개의 region-pooled token–description 쌍으로 사전학습한 뒤, 복원 cosine similarity를 보상으로 쓰는 GRPO와 encoder 재학습을 한 차례 번갈아 수행한다.

# VLM 관점에서 중요한 이유

- 해석 가능성을 “토큰에 붙인 라벨”이 아니라 **모델의 필수 계산 병목**으로 만든다. 설명이 부정확하면 복원과 VQA 성능이 함께 흔들리므로 post-hoc probe보다 기능적 충실도를 시험하기 쉽다.
- 자연어 편집만으로 객체 추가·삭제를 표현 공간에서 수행할 수 있어, open-vocabulary steering을 특정 concept dictionary에 제한하지 않는다.
- 동일한 인터페이스를 Qwen2.5-VL, InternVL3.5뿐 아니라 DINOv3 같은 vision foundation model에도 적용한다. vision token의 공통 디버깅·제어 계층이 될 가능성이 있다.
- 다만 모든 시각 정보를 짧은 문장으로 직렬화하면 OCR처럼 문자 단위 정밀도가 필요한 능력은 크게 손상된다. 해석 가능성과 원 표현 보존 사이의 병목 비용을 수치로 드러낸다는 점도 중요하다.

# Method

이미지 \(I\)를 vision encoder \(\mathcal V\)에 넣어 \(N\)개의 토큰 \(V=\mathcal V(I)\in\mathbb R^{N\times d}\)를 얻는다. 각 토큰은 다음 언어 병목을 통과한다.

$$
V_i \approx \hat V_i=\mathcal E(\mathcal D(V_i)).
$$

Describer는 visual token을 MLP로 투영해 Qwen2.5-0.5B-Instruct에 prefix로 넣고 설명을 autoregressive하게 생성한다. Encoder는 설명을 frozen Flan-T5-base로 인코딩한 뒤 learnable query의 multi-head attention pooling과 2D token 위치 \(p_i\)를 결합한다.

$$
\hat V_i=\mathrm{MLP}\big(\mathrm{MHA}(q,\mathrm{T5}(t_i))\,\|\,p_i\big).
$$

사전학습에서는 Qwen3.5-9B가 CC12M 이미지의 임의 box를 묘사한 약 1,600만 쌍을 사용한다. Describer에는 next-token cross entropy, Encoder에는 token MSE와 batch 내부 pairwise-distance matrix 보존 손실을 적용한다.

Refinement에서는 Describer가 후보 설명 \(t_i^g\)를 만들고, frozen Encoder가 복원한 토큰과 원 토큰의 cosine similarity에서 길이 패널티를 뺀 값을 보상으로 쓴다.

$$
r_i^g=\cos\big(V_i,\mathcal E(t_i^g,p_i)\big)-\lambda|t_i^g|.
$$

GRPO에는 사전학습 checkpoint에 대한 KL 항을 넣어 반복 문구와 reward hacking을 억제한다. 이어 refined Describer가 greedy 생성한 설명으로 Encoder를 다시 학습한다. 추론에서는 이 복원 토큰들이 원본 visual token을 대체하고, downstream LLM은 frozen 상태다.

# 핵심 그림

![왼쪽에는 visual token을 문장으로 바꾸는 Describer와 문장에서 token을 복원하는 Encoder가 있고, 가운데에는 영역 설명으로 두 모듈을 사전학습하는 과정, 오른쪽에는 GRPO와 직접 최적화를 번갈아 수행하는 cycle-consistency refinement가 그려진 DescripTok 전체 구조](/papers/assets/vlm/descriptok-making-vision-tokens-human-readable/descriptok-architecture.png)

> 그림 2. DescripTok의 Describer–Encoder 구조와 2단계 학습 파이프라인. 원문 [Figure 2](https://arxiv.org/html/2612.22368v1#S1.F2)를 그대로 사용했다. 논문 및 그림 라이선스는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)이다.

구조 그림을 선택한 이유는 이 논문의 핵심이 결과 시각화보다 **불투명한 token → 문장 → 복원 token**이라는 계산 병목과 그 병목을 학습하는 두 단계에 있기 때문이다. 왼쪽 위 Describer는 token 하나를 Qwen 기반 문장으로 바꾸고, 왼쪽 아래 Encoder는 T5 문장 표현과 2D 위치를 합쳐 원 표현 공간으로 되돌린다. 가운데 사전학습은 box-pooled token과 LVLM 설명으로 초기 대응을 만들며, 오른쪽 refinement는 Describer에는 GRPO similarity reward를, Encoder에는 직접 복원 손실을 번갈아 적용한다. 추론 시 downstream LLM은 이 과정을 거친 \(\hat V_i\)만 받기 때문에 문장 편집이 곧 시각 입력에 대한 개입이 된다.

# Experiments / Results

## 주요 실험 결과

원문 Table 1은 downstream LLM을 고정하고 visual token만 DescripTok 출력으로 교체한 비교다. 수치는 각 benchmark의 공식 점수(%, ↑)이며, 차이는 같은 backbone의 원본 opaque token 대비 percentage-point 변화다.

| Backbone / 입력 표현             | POPE | FINER | MMVP | CV-Bench | RealWorldQA | 평균 | 원본 대비 평균 차이 | 출처    |
| -------------------------------- | ---: | ----: | ---: | -------: | ----------: | ---: | ------------------: | ------- |
| Qwen2.5-VL-7B / 원본 token       | 85.1 |  72.8 | 70.3 |     76.4 |        61.3 | 73.2 |                   — | Table 1 |
| Qwen / pretrained bottleneck     | 80.7 |  66.5 | 56.3 |     62.9 |        47.8 | 62.8 |             -10.4%p | Table 1 |
| Qwen / refined bottleneck        | 84.8 |  71.6 | 67.0 |     69.8 |        58.8 | 70.4 |              -2.8%p | Table 1 |
| InternVL3.5-8B / 원본 token      | 82.7 |  73.9 | 76.7 |     80.8 |        59.5 | 74.7 |                   — | Table 1 |
| InternVL / pretrained bottleneck | 79.2 |  69.1 | 65.3 |     66.0 |        47.1 | 65.3 |              -9.4%p | Table 1 |
| InternVL / refined bottleneck    | 81.8 |  73.8 | 70.3 |     76.6 |        55.9 | 71.7 |              -3.0%p | Table 1 |

한 차례 refinement는 평균을 Qwen에서 **+7.6%p**, InternVL에서 **+6.4%p** 회복한다. 최종 평균은 원본의 각각 96.2%, 96.0%를 유지한다. 다만 손실이 균등하지 않다. Qwen의 CV-Bench는 -6.6%p, InternVL의 MMVP는 -6.4%p로 fine-grained perception에서 병목 비용이 더 크다.

설명이 실제 사람이 읽을 수 있는지도 별도로 평가했다. 37명이 20문항씩 답한 patch-position retrieval에서 3×3 이내 정답은 DescripTok 90/245, SAE+CLIP 29/245, VerbalizationLens 34/245였다(Figure 5). 같은 응답 수가 아니므로 성공률끼리 직접 비교하기보다, 논문이 보고한 count와 실험 배정을 그대로 해석해야 한다.

Steering에서는 30개 COCO category별 10개 이미지를 사용했다. 설명을 목표 객체 문장으로 완전히 교체하면 객체 추가 VQA flip 성공률이 87.8%, 설명을 LLM으로 다시 써 객체를 지우면 객체 삭제 VQA flip이 33.6%, caption에서의 객체 소실이 46.0%였다(Figure 6). 이는 설명이 관찰용 부가 출력이 아니라 downstream 계산을 실제로 바꾸는 경로임을 보여준다.

DINOv3-B token 설명에서 단어·동의어를 찾는 단순한 open-vocabulary segmentation도 Cityscapes mIoU 43.1을 기록했다. 같은 DINOv3-B backbone의 Talk2DINOv3(동의어 사용) 24.7보다 **+18.4%p** 높다(Figure 7). 다만 이 결과는 문장 내 최초 단어 위치를 점수로 쓰며, synonym 목록 일부가 Claude로 생성됐다는 조건을 포함한다.

# Limitations / Discussion

- 언어 병목은 완전한 무손실 표현이 아니다. 원본 대비 평균 VQA는 약 4% 감소하고, 세밀한 시각 구분에서 하락 폭이 더 크다.
- TextVQA에서 Qwen 원본은 73.6% accuracy지만 refined bottleneck은 51.6%로 **22.0%p 하락**한다. KL을 낮추면 57.9%까지 회복되지만 OCR 보존 문제는 남는다.
- GRPO refinement 뒤 문법 오류나 반복 단어가 생길 수 있다. 전체 문장에 하나의 scalar reconstruction reward를 주기 때문에 어느 단어가 복원에 기여했는지 credit assignment가 거칠다.
- token 설명이 이미지에서 보이는 내용과 다를 때 underlying ViT가 잘못 표현한 것인지 Describer가 잘못 번역한 것인지 현재 평가로 분리하기 어렵다.
- pretraining 설명은 Qwen3.5-9B가 생성했고, synonym·caption judge·rewriter에도 LLM이 들어간다. 인간이 읽기 쉬운 병목을 만들지만 모든 supervision과 평가가 사람 주석에 독립적인 것은 아니다.
- 코드와 모델은 GitHub 저장소가 생겼지만 2026-12-15 기준 README에서 아직 공개 전이라고 명시한다. venue도 arXiv 외에는 확인되지 않았다.

# 내가 이해한 핵심

이 논문의 가장 좋은 아이디어는 “설명을 잘 붙이는 것”보다 **설명을 지우면 모델의 입력도 함께 사라지게 만드는 것**이다. 토큰 설명이 원 표현을 다시 만들 수 있어야 하므로, 자연어가 실제 정보 병목의 역할을 한다. 덕분에 해석 가능성, 표현 보존, 개입 가능성을 같은 \(V_i\rightarrow t_i\rightarrow\hat V_i\) 경로에서 측정할 수 있다.

반면 자연어는 정밀한 수치·문자·미세 질감을 압축하기에 비싼 포맷이다. 평균 VQA만 보면 손실이 작지만 TextVQA와 MMVP를 보면 빠져나가는 정보의 성격이 드러난다. 실용적으로는 모든 token을 항상 문장화하기보다, 감사·안전 개입이 필요한 token에만 병목을 적용하거나 원본 token과 병렬로 사용하는 설계가 다음 단계로 보인다.

# 다음에 연결해서 읽을 논문

- [LatentLens: Revealing Highly Interpretable Visual Tokens in LLMs](https://arxiv.org/abs/2412.04304) — 단어 은행 기반 token 해석과 자유 형식 문장 병목의 표현력 차이를 비교하기 좋다.
- [CLIP-Dissect: Automatic Description of Neuron Representations in Deep Vision Networks](https://arxiv.org/abs/2204.10965) — SAE neuron에 이름을 붙이는 baseline의 작동 원리를 확인할 수 있다.
- [Cycle Consistency as Reward: Learning Image-Text Alignment without Human Preferences](https://arxiv.org/abs/2503.00700) — text-to-vision 복원 품질을 reward로 쓰는 학습 신호의 배경을 연결해 읽을 수 있다.
