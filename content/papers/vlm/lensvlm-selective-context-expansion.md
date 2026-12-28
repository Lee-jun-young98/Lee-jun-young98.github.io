---
title: "LensVLM: Selective Context Expansion for Compressed Visual Representation of Text"
date: 2026-12-28
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "NeurIPS 2026"
authors: "Roy Xie, Dan Friedman, Donghan Yu, Bowen Pan, Christopher Fifty, Jang-Hyun Kim, Xianzhi Du, Zhe Gan, Vivek Rathod, Bhuwan Dhingra"
paper: "https://arxiv.org/abs/2605.07019v4"
code: "https://github.com/apple-aiml-research/ml-lensvlm"
project: "https://machinelearning.apple.com/research/lensvlm-context-expansion"
thumbnail: "/papers/assets/vlm/lensvlm-selective-context-expansion/lensvlm-pipeline.svg"
---

# 한 줄 요약

LensVLM은 긴 문서를 저해상도 페이지로 훑고, 답에 필요하다고 판단한 페이지만 원문이나 고해상도 이미지로 다시 읽어 입력 토큰을 줄인다.

# 논문 정보

- 제목: LensVLM: Selective Context Expansion for Compressed Visual Representation of Text
- 저자: Roy Xie, Dan Friedman, Donghan Yu, Bowen Pan, Christopher Fifty, Jang-Hyun Kim, Xianzhi Du, Zhe Gan, Vivek Rathod, Bhuwan Dhingra
- 발표: [NeurIPS 2026 공식 포스터](https://neurips.cc/virtual/2026/poster/151754). 리뷰는 2026년 10월 9일 공개된 arXiv v4 기준이다.
- 링크: [arXiv](https://arxiv.org/abs/2605.07019v4) · [원문 HTML](https://arxiv.org/html/2605.07019v4) · [PDF](https://arxiv.org/pdf/2605.07019v4)
- 코드/프로젝트: [Apple 연구 페이지](https://machinelearning.apple.com/research/lensvlm-context-expansion) · [공식 코드](https://github.com/apple-aiml-research/ml-lensvlm) · [공개 체크포인트](https://huggingface.co/apple/LensVLM-9B)
- 키워드: visual text compression, long-context QA, document understanding, selective expansion, multimodal tool use

# 핵심 아이디어

작게 렌더링한 페이지에서는 글자 하나하나가 흐려져도 주제나 위치를 알아볼 단서가 남을 수 있다. LensVLM은 모든 압축 페이지를 질문과 함께 보고, 그 단서로 후보 페이지를 정한 뒤 `Expand(k)`로 해당 페이지의 읽을 수 있는 버전을 불러온다. 한 페이지에서 찾은 단서로 다음 페이지를 다시 선택할 수 있다.

# VLM 관점에서 중요한 이유

시각 토큰을 줄이는 문제를 두 가지로 나눠 볼 수 있다. 먼저 근거가 있을 곳을 찾는 데 필요한 정보량을 묻고, 다음으로 답을 검증할 만큼 자세히 읽는 데 드는 비용을 잰다. 문서 QA에서는 도구 응답 형식도 중요하다. 렌더링 전 원문이 있는 텍스트라면 원문을 다시 읽을 수 있고, 표와 도면의 배치를 해석해야 하는 PDF라면 고해상도 이미지가 위치 관계를 보존한다.

# Method

LensVLM은 Qwen3.5-9B-Base의 비전 인코더와 프로젝터를 고정하고 언어 모델을 후학습한다. 추론에서는 렌더러와 비전 인코더가 문서 전체를 압축하고, 같은 언어 모델이 페이지 선택과 최종 답변을 맡는다. 아래 그림에서 도구의 반환값이 다시 모델로 들어가는 화살표가 여러 번의 근거 확인을 나타낸다.

# 핵심 그림

정답 사례보다 구조도를 골랐다. 압축된 페이지와 복원된 근거가 서로 다른 시점에 입력되는 흐름을 보면 도구가 정확도와 토큰 비용에 어떻게 영향을 주는지 읽기 쉽다.

![문서를 저해상도 페이지로 렌더링해 질문과 함께 VLM에 넣고, 선택한 페이지의 원문·OCR·고해상도 이미지를 Expand로 되돌려 받아 답하는 흐름. 별도 학습 경로는 합성 도구 호출, 지도 미세조정, 강화학습을 거친다.](/papers/assets/vlm/lensvlm-selective-context-expansion/lensvlm-pipeline.svg)

_압축 문서의 선택적 복원과 후학습 흐름. [원문 Figure 2](https://arxiv.org/html/2605.07019v4#S2.F2)와 [§3](https://arxiv.org/html/2605.07019v4#S3)을 바탕으로 재구성._

**추론.** 렌더러는 원문을 페이지 이미지로 나누고 비전 인코더는 페이지 $k$를 $n_k$개의 시각 토큰으로 바꾼다. VLM은 질문과 압축 페이지 전체를 읽고 직접 답하거나 `Expand(k)`를 호출한다. 이 도구는 원천 자료에서 페이지 $k$의 원문, OCR 텍스트 또는 고해상도 이미지를 가져와 문맥에 붙인다. 압축 이미지에서 사라진 글자를 추정하는 대신 원천 자료에 다시 접근할 수 있는 구조다. 한 번만 페이지를 검색하는 파이프라인과 달리, 다음 호출은 앞서 확인한 페이지의 내용을 반영할 수 있다.

**토큰 비용.** 식 (3.1)의 입력 압축률 ICR은 원문 토큰 수 $N$을 처음 입력한 시각 토큰 수 $\sum_k n_k$로 나눈 값이다. 식 (3.3)의 실효 압축률 ECR은 여기에 Expand가 추가한 토큰도 분모에 넣는다. 같은 ICR이라도 모델이 더 많이 펼치면 ECR은 낮아진다.

**학습.** 기본 VLM이 압축 페이지만 보고 틀린 어려운 예제에서, 정답과 근거 원문을 받은 교사 모델이 도구 호출 예시를 합성한다. SFT에서는 식 (3.5)로 모델이 생성하는 토큰을 학습하고 도구가 돌려준 응답 토큰에는 손실을 적용하지 않는다. 이어 DAPO로 자기 정책의 응답을 학습한다. 식 (3.7)의 보상은 정답이면 0.7, 정답이면서 Expand를 썼으면 1.0, 오답이면 0이다. 추론 시 모델에는 정답이나 근거 페이지 주석이 주어지지 않는다.

# Experiments / Results

## 주요 실험 결과

텍스트 QA는 원문 32K 토큰 미만의 7개 벤치마크에서 평가했다. 표는 동일한 데이터와 초기 렌더링 압축률에서 지도 미세조정(SFT)에 강화학습(RL)을 더한 비교다. 정확도는 LLM 판정으로 채점한 벤치마크별 정확도의 매크로 평균이며, ECR은 각 모델이 실제로 입력받은 토큰을 반영한다.

| 초기 ICR | SFT QA 정확도 (%) | SFT + RL QA 정확도 (%) | 차이 (%p) | ECR (SFT → SFT + RL) |
| -------- | ----------------: | ---------------------: | --------: | -------------------: |
| 5×       |              63.7 |                   68.9 |      +5.2 |          4.6× → 4.3× |
| 10×      |              56.9 |                   62.1 |      +5.2 |          8.1× → 7.4× |
| 15×      |              45.7 |                   52.1 |      +6.4 |        10.7× → 10.1× |

15× 설정에서 RL을 추가하면 QA가 6.4%p 개선됐고 근거 페이지를 한 번 이상 선택한 비율은 45.9%에서 52.1%로 올랐다. 호출이 늘면서 실효 압축률은 10.7×에서 10.1×로 낮아졌다. 같은 초기 입력에서 얻은 정확도 이득에도 추가 토큰 비용이 있었다. [원문 Table 10](https://arxiv.org/html/2605.07019v4#A3.T10) · [Table 22](https://arxiv.org/html/2605.07019v4#A11.T22)

MMLongBench-Doc에서는 동일한 초기 압축 설정에서 압축 이미지만 읽는 방식과 고해상도 페이지를 불러오는 LensVLM + Zoom을 비교했다. 아래 ECR은 Zoom에 실제로 사용된 토큰을 반영한다.

| 초기 압축 설정 | 압축 이미지만 QA 정확도 (%) | LensVLM + Zoom QA 정확도 (%) | 차이 (%p) | Zoom ECR |
| -------------- | --------------------------: | ---------------------------: | --------: | -------: |
| 5×             |                        51.2 |                         50.5 |      −0.7 |     4.2× |
| 10×            |                        40.3 |                         46.6 |      +6.3 |     7.7× |
| 15×            |                        31.1 |                         41.9 |     +10.8 |    10.3× |

5×에서는 확대의 이득이 없었고, 15×에서는 정확도가 10.8%p 높았다. 같은 15× 설정에서 OCR을 반환한 모델은 32.1%(ECR 13.5×)였다. 배치와 시각 자료가 중요한 문서에서는 토큰을 더 쓰는 고해상도 페이지가 도움이 되는 사례다. [원문 Table 2](https://arxiv.org/html/2605.07019v4#S4.T2)

# Limitations / Discussion

- Expand는 원문이나 고해상도 페이지에 다시 접근할 수 있어야 쓸 수 있다. 처음 본 축소 이미지에 근거 위치를 식별할 단서가 부족하면, 복원 모듈이 있어도 올바른 페이지를 고르기 어렵다.
- 선택 정확도는 정답 근거 중 하나라도 선택했는지 센다. 여러 페이지에 흩어진 근거를 모두 확보했는지 판단하려면 별도 지표가 필요하다. 정답과 도구 사용에 보상을 겸하는 설계는 불필요한 호출도 유도할 수 있다. [원문 §3.4와 §4.1](https://arxiv.org/html/2605.07019v4)
- 지연 시간 이점은 길이와 압축률에 따라 달라진다. 사전 렌더링을 사용한 32K–140K 토큰의 15× 설정은 2.52초/요청으로 전체 텍스트의 3.62초보다 빨랐지만, 7K–32K의 5× 설정에서는 1.77초로 전체 텍스트 1.44초보다 느렸다. 두 길이 구간은 별도 실험이다. [원문 Table 8](https://arxiv.org/html/2605.07019v4#A2.T8)

# 내가 이해한 핵심

이 설계에서 썸네일은 근거를 찾아가는 데 쓰인다. 정확한 인용이나 숫자는 선택한 원본 페이지에서 다시 읽어야 한다. 따라서 긴 문서에 적용할 때는 최종 정확도와 함께 근거 페이지 선택률, 실제로 펼친 페이지 수, ECR을 봐야 어떤 단계에서 비용이 들거나 답이 틀렸는지 구분할 수 있다.

# 다음에 연결해서 읽을 논문

- [Glyph: Scaling Context Windows via Visual-Text Compression](https://arxiv.org/abs/2510.17800)에서 렌더링 기반 압축만으로 읽는 접근을 살펴보고, LensVLM이 도구 호출로 어디까지 보완하는지 비교한다.
- [Where to Look: Gradient-Guided Visual Token Allocation in Vision-Language Models](/papers/vlm/where-to-look-gradient-guided-visual-token-allocation)와 함께 읽으면 문서 페이지를 고르는 방식과 한 이미지 안에서 시각 토큰을 재배분하는 방식을 비교할 수 있다.
