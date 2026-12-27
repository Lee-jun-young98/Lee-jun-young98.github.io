---
title: "TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ICLR 2027 (저자 발표, 공식 기록 확인 필요)"
authors: "Yi Zhong, Haotong Qin, Xindong Zhang, Lei Zhang, Guolei Sun"
paper: "https://arxiv.org/abs/2612.38659v2"
code: "https://github.com/EMVision-NK/TRPQuant"
project: ""
thumbnail: "/papers/assets/vlm/trpquant-token-rearrangement-channel-pruning/trpquant-routing.svg"
---

# 한 줄 요약

TRPQuant는 VLM 선형층에서 활성 에너지가 일부 채널에 집중된 토큰을 골라 계산량을 줄이며, Qwen2.5-VL-7B의 W3A3 설정에서 FP16 평균 점수의 94.1%를 유지한다.

# 논문 정보

- 제목: TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models
- 저자: Yi Zhong, Haotong Qin, Xindong Zhang, Lei Zhang, Guolei Sun
- 발표: arXiv:2612.38659v2 (2026-12-24 개정). 저자는 ICLR 2027 채택을 명시했다. [공식 OpenReview 기록](https://openreview.net/forum?id=VsQjZFCXQN)은 확인 필요.
- 원문: [arXiv](https://arxiv.org/abs/2612.38659v2) · [PDF](https://arxiv.org/pdf/2612.38659v2) · [HTML](https://arxiv.org/html/2612.38659v2)
- 코드: [저자 저장소](https://github.com/EMVision-NK/TRPQuant). 2026-12-27 기준 README에서 구현 공개를 예고했다.
- 키워드: 사후 양자화(PTQ), 활성 에너지, 토큰 라우팅, 채널 가지치기

# 핵심 아이디어

이미지 토큰은 일부 채널에 에너지가 몰리는 경향이 있지만, 같은 모달리티 안에도 활성 패턴이 다른 토큰이 있다. TRPQuant는 선형층마다 활성 채널 집합을 고정하고, 개별 토큰이 그 집합에 집중하는 정도에 따라 세 경로로 묶는다. 전체 채널이 필요한 토큰은 표준 분기에서 처리하고, 집중도가 높은 토큰은 활성 채널에 해당하는 연산만 수행한다. 중간 그룹은 두 분기의 결과를 합친다. [원문 Figure 2 및 §4](https://arxiv.org/html/2612.38659v2#S4)

# VLM 관점에서 중요한 이유

이미지와 텍스트 토큰은 LLM 내부의 같은 선형층을 통과한다. 이때 모달리티별로 양자화 방식을 고정하면 평균적인 차이는 반영할 수 있지만 각 토큰의 예외적인 활성 패턴은 놓칠 수 있다. 이 논문은 같은 층 안에서 토큰별 활성 분포를 이용해 양자화와 계산량을 함께 조절한다. Table 6에서 모달리티로 분리한 FlatQuant를 에너지 기반 라우팅으로 바꾸자, Qwen2.5-VL-7B W3A3의 세 과제 평균이 63.3점에서 68.0점으로 올랐다. [원문 §5.3](https://arxiv.org/html/2612.38659v2#S5.SS3)

# Method

TRPQuant는 사전학습이 끝난 VLM에서 LLM의 선형층에 적용된다. 오프라인에서 캘리브레이션 데이터를 순전파해 층별 활성 채널 집합을 찾고, 표준 및 희소 분기의 양자화 변환을 보정한다. 추론에서는 각 토큰의 활성 에너지 비율을 계산해 분기를 결정한다. 아래 도식은 한 선형층의 입력에서 출력까지를 보여준다. [원문 §4](https://arxiv.org/html/2612.38659v2#S4)

# 핵심 그림

![오프라인에서 활성 채널 집합을 고정하고, 추론 시 이미지와 텍스트 토큰을 밀집·중간·희소 그룹으로 나누어 양자화한 뒤 원래 순서로 복원하는 TRPQuant 선형층 도식](/papers/assets/vlm/trpquant-token-rearrangement-channel-pruning/trpquant-routing.svg)

> 그림 1. 캘리브레이션에서 정한 활성 채널을 추론 시 토큰 분류와 채널 가지치기에 재사용한다. [원문 Figure 1](https://arxiv.org/pdf/2612.38659v2#page=3)과 [§4](https://arxiv.org/html/2612.38659v2#S4)를 바탕으로 재구성했다.

같은 층에서 토큰별 연산이 어떻게 달라지는지 보여주기 위해 구조도를 골랐다. 중간 토큰이 두 분기를 모두 거친다는 점을 보면, 희소 토큰에서만 비활성 채널의 기여를 생략하는 이유를 이해할 수 있다.

1. **오프라인 캘리브레이션.** ACI(Active-Channel Identification)는 에너지가 소수 채널에 몰린 샘플 토큰을 찾고, 그 토큰들의 채널별 최대 제곱 활성값을 기준으로 상위 5%를 층별 활성 집합 $\mathcal{A}$로 고정한다. 이후 캘리브레이션에서는 원래 선형층과 양자화 선형층의 출력 간 평균 제곱 오차를 줄이도록 $P_1$과 $P_2$를 맞춘다.
2. **추론 시 분류.** TRA(Token Rearrangement)는 시각·텍스트 활성 토큰마다 $r_i=\sum_{j\in\mathcal{A}}X_{ij}^{2}/\sum_j X_{ij}^{2}$를 구한다. 기본 임계값은 0.75와 0.98이다. 각각 0.75 미만은 밀집, 0.75 이상 0.98 미만은 중간, 0.98 이상은 희소로 묶는다.
3. **분기별 양자화와 출력.** 밀집 토큰은 전체 차원에서 $P_1$을 적용한다(식 10). 희소 토큰은 입력 활성과 가중치 행을 $\mathcal{A}$에 맞춰 잘라낸 뒤 $P_2$를 적용한다(식 11). 중간 토큰은 활성 채널을 $P_2$ 경로로, 나머지를 전체 차원에 남겨 $P_1$ 경로로 보낸 뒤 두 결과를 더한다(식 12). 각 분기에는 해당 변환의 역변환을 오프라인에서 가중치에 반영해 둔다. 토큰별 결과를 원래 순서에 배치하면 다음 층이 받을 출력이 된다.

식 6–8에서 가지치기 오차의 상한은 생략한 활성의 크기와 그 채널에 대응하는 가중치 부분행렬의 노름에 함께 의존한다. 따라서 $r_i$가 1에 가까운 토큰에서 생략할 활성 에너지가 작아져도, $r_i$만으로 출력 오차의 절대 크기를 알 수는 없다. [원문 §4.3–4.4](https://arxiv.org/html/2612.38659v2#S4.SS3)

# Experiments / Results

저자는 Qwen2.5-VL, Qwen3-VL, LLaVA-v1.5 계열 6개 모델을 사용하고 LLM 부분만 양자화했다. ShareGPT4V의 COCO 부분집합에서 뽑은 128개 샘플로 TRPQuant를 보정했다. 과제는 MMMU, SEED-Bench, OCRBench, VizWiz, ScienceQA, TextVQA다. W3A3은 가중치와 활성 모두 3비트라는 뜻이다. [원문 §5.1](https://arxiv.org/html/2612.38659v2#S5.SS1)

## 주요 실험 결과

Qwen2.5-VL-7B **W3A3** 비교. Avg.는 6개 벤치마크 평균 점수이며, Bit-FLOPs는 FP16으로 정규화한 토큰당 이론 연산 비용이다. [원문 PDF Table 2](https://arxiv.org/pdf/2612.38659v2#page=7)

| 방법      | TextVQA 점수 ↑ | 6개 벤치마크 평균 점수 ↑ | Bit-FLOPs ↓ |
| --------- | -------------: | -----------------------: | ----------: |
| QuaRot    |           61.5 |                     56.0 |       0.20× |
| SpinQuant |           64.0 |                     58.1 |       0.20× |
| FlatQuant |           68.4 |                     62.3 |       0.27× |
| TRPQuant  |           79.6 |                     69.9 |       0.18× |

TRPQuant는 비교군 중 평균이 가장 높은 FlatQuant보다 **7.6점** 높고 이론 비용은 **33.3%** 낮다. FP16 참조군의 평균은 74.3점으로, TRPQuant의 69.9점은 그 점수의 94.1%에 해당한다.

Qwen2.5-VL-7B **W4A4** 실측. RTX 4090, 배치 크기 1, 시퀀스 길이 2,048이며, TRPQuant 지연에는 토큰 분류·재배열과 각 분기의 계산이 포함된다. [원문 PDF Table 10](https://arxiv.org/pdf/2612.38659v2#page=10)

| 방법      | Prefill 지연 (ms) ↓ | GPU 메모리 (GB) ↓ | 6개 벤치마크 평균 점수 ↑ |
| --------- | ------------------: | ----------------: | -----------------------: |
| MASQuant  |               77.10 |              5.37 |                      7.7 |
| FlatQuant |               84.23 |              4.96 |                     72.5 |
| TRPQuant  |               73.72 |              5.10 |                     73.7 |

같은 W4A4 설정에서 FlatQuant에 비해 prefill은 **10.51 ms** 짧고 평균은 **1.2점** 높았으며, GPU 메모리는 **0.14 GB** 더 사용했다. 별도 FP16 참조군의 prefill은 191.82 ms로, 이 조건에서 TRPQuant는 2.60배의 속도를 기록했다.

# Limitations / Discussion

- Table 10의 실측은 RTX 4090 한 대에서의 W4A4 prefill이다. W3A3의 Bit-FLOPs로 실제 지연을 추정하려면 해당 비트폭의 커널과 하드웨어에서 별도 검증이 필요하다. 생성 단계는 스텝당 토큰 수가 적어 라우팅 비용의 비중이 커질 수 있다. [원문 §5.4–6](https://arxiv.org/html/2612.38659v2#S5.SS4)
- $r_S$를 0.98에서 0.94로 낮추면 W3A3 ScienceQA 점수가 81.1에서 68.1로 떨어졌다. 캘리브레이션 샘플 출처를 ShareGPT4V COCO에서 ScienceQA로 바꿨을 때 활성 채널 집합의 층별 평균 Jaccard 유사도는 96.7%였다. 문서나 영상처럼 입력 분포가 달라지는 경우의 전이 성능은 별도 확인이 필요하다. [원문 Tables 7–8](https://arxiv.org/pdf/2612.38659v2#page=9)

# 내가 이해한 핵심

모달리티는 어떤 토큰이 희소한지 알려주는 단서이고, 실제로 채널을 생략해도 되는지는 층에 들어온 토큰의 활성 분포가 결정한다. Table 6에서 에너지 기반 라우팅은 모달리티별 분리보다 평균을 높였고, 여기에 가지치기를 더하면 세 과제 평균이 68.0에서 67.7로 바뀌는 동안 이론 비용은 0.27×에서 0.18×로 줄었다. 저비트에서의 점수 회복과 연산 절감이 각각 어느 구성 요소에서 나오는지 보여주는 비교다. [원문 Table 6](https://arxiv.org/pdf/2612.38659v2#page=9)

# 다음에 연결해서 읽을 논문

- [FlatQuant: Flatness Matters for LLM Quantization](https://proceedings.mlr.press/v267/sun25l.html) — TRPQuant의 두 양자화 분기가 가져온 학습 가능한 변환의 출발점.
- [QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs](https://arxiv.org/abs/2404.00456) — 회전으로 활성 분포를 다루는 방식과 토큰별 채널 선택을 비교하기 좋다.
- [Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models](/papers/vlm/where-to-look-gradient-guided-visual-token-allocation) — 입력 단계에서 시각 토큰 예산을 배분하는 접근과 선형층 안에서 토큰의 채널 연산량을 조절하는 접근을 비교할 수 있다.
