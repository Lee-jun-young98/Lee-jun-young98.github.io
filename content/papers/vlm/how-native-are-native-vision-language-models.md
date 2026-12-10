---
title: "How Native Are Native Vision-Language Models?"
date: 2026-12-10
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "native-vlm"
venue: "확인 필요 (arXiv preprint)"
authors: "Yiming Liu et al."
paper: "https://arxiv.org/abs/2612.15118"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/how-native-are-native-vision-language-models/native-vs-encoder-depth.svg"
---

# 한 줄 요약

Native VLM의 약점은 언어 모델이 이미지를 못 인코딩해서가 아니라 같은 깊이 안에서 시각 인코딩과 텍스트의 이미지 읽기가 경쟁하기 때문이며, 동일한 시각 층을 별도 encoder로 앞에 두면 caption precision이 40.3%에서 47.2%로 오른다.

# 논문 정보

- 제목: How Native Are Native Vision-Language Models?
- 저자: Yiming Liu, Linjie Li, Jiawei Gu, Shuai Liu, Yuhui Zhang, Qixin Xu, Serena Yeung-Levy, Ranjay Krishna
- 소속: Tsinghua University, University of Washington, Nanyang Technological University, Stanford University
- 발표: **확인 필요**; arXiv:2612.15118v1, 2026-12-09 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.15118), [공식 HTML](https://arxiv.org/html/2612.15118), [공식 PDF](https://arxiv.org/pdf/2612.15118)
- 코드/프로젝트: 논문과 arXiv 메타데이터에 공식 링크가 아직 제시되지 않음
- 키워드: native VLM, encoder-free VLM, visual encoding, cross-modal reading, depth allocation

# 핵심 아이디어

Native VLM은 별도 vision encoder 없이 image patch를 language model에 직접 넣는다. 저자들은 성능 격차를 **시각 인코딩(encode)**과 **텍스트가 시각 특징을 사용하는 읽기(read)**로 나눠 분석한다. 공개 native checkpoint에서는 시각 특징이 일찍 형성되어도 텍스트가 이미지를 가장 많이 사용하는 곳은 주로 중간 층이었다. Early fusion이 곧 early reading은 아니다.

비교 조건을 맞추기 위해 같은 28개 language layer에서 파생한 visual branch, 거의 같은 파라미터, 같은 130만 image-caption pair로 두 모델을 만든다. Native는 한 stack에서 image token을 인코딩하면서 text token이 동시에 읽는다. Encoder-based는 같은 visual layer로 이미지를 먼저 처리한 뒤 완성된 feature를 28개 language layer 전체에 통과시킨다. 후자가 모든 주요 지표에서 더 좋다.

이미지 특징 보존, image key 전용 softmax, 더 깊은 image token 읽기처럼 attention 경로만 바꿔도 격차는 닫히지 않는다. 반대로 encoder-based 모델에서 시각 인코딩이나 language-side reading의 깊이를 절반으로 줄이면 native 수준으로 후퇴한다. 핵심 병목은 표현력보다 **두 작업이 하나의 깊이 예산을 공유하는 구조적 충돌**이다.

# VLM 관점에서 중요한 이유

Native architecture는 모듈을 단순화하고 여러 modality를 같은 token interface로 다루지만, encoder를 없앤다고 인코딩에 필요한 계산 깊이까지 사라지지는 않는다. 더 많은 데이터로 language model을 더 좋은 encoder로 만드는 것만으로는 부족하며, visual encoding을 일찍 끝내거나 pre-buffer를 두어 읽기에 필요한 하위 language layer를 남겨야 한다.

동일 가중치를 native와 encoder-based 배치에 재사용한 통제 실험도 중요하다. 공개 모델 간 규모·데이터 차이가 아니라 **모듈 배치 자체**가 성능 차이를 만든다는 근거를 준다. Native VLM 효율성을 평가할 때 parameter count뿐 아니라 image token이 거치는 유효 depth와 계산량을 함께 봐야 한다.

# Method

1. SAIL-7B, Gemma-4-12B, Mono-InternVL-2B, EVEv2-7B, Fuyu-8B와 NEO·LLaVA·Qwen을 조사한다. Layer-wise attentive probe로 ImageNet 특징 형성 깊이를, text-to-image attention 차단으로 읽기 구간을 찾는다.
2. 28-layer language model에서 image 전용 attention projection을 초기화하고 SigLIP2 NaFlex feature를 ImageNet-1K에서 distill한다. 이때 language weight는 고정한다.
3. Native는 image/text가 같은 28-layer stack을 공유한다. Encoder-based는 동일 visual layer를 이미지에 먼저 28회 적용하고 2-layer MLP connector 뒤 language model 전체에 넣는다. 두 모델은 동일한 약 130만 쌍을 같은 순서로 학습한다.
4. Distilled feature 보존용 output projection, image key 전용 softmax, 읽을 image depth를 학습하는 변형으로 읽기 실패 가설을 검증한다.
5. Shared-weight encoder-based 모델에서 encoder 출력 층을 앞당기고, language layer 1–14의 읽기를 막고, image token을 layer 15부터 넣어 두 작업의 깊이 요구를 분리한다.

# 핵심 그림

![Native VLM의 단일 스택 깊이 충돌과 encoder-based VLM의 분리된 시각 인코딩 및 언어 읽기 흐름 비교](/papers/assets/vlm/how-native-are-native-vision-language-models/native-vs-encoder-depth.svg)

> 그림 1. Native와 encoder-based VLM에서 image encoding과 text-side reading이 깊이를 사용하는 방식. [공식 논문 Figure 1과 Figure 7](https://arxiv.org/html/2612.15118)를 바탕으로 재구성했다.

정성 예시보다 구조 그림을 고른 이유는 논문의 핵심 주장이 특정 attention 기법이 아니라 **깊이 예산의 배치**이기 때문이다. Native에서는 raw patch와 text가 같은 stack에 들어가 image가 약 20개 층 동안 아직 인코딩되는 사이 text도 중간 표현을 읽는다. Encoder-based에서는 같은 visual layer가 먼저 완성된 feature를 만들고, 그 feature가 language layer 1부터 28까지 지나며 text에 읽힌다. 학습과 추론 모두 각 구조의 동일 경로를 사용한다.

# Experiments / Results

Distilled visual-attention branch는 final image token에서 ImageNet top-1 69.5%, ADE20K mIoU 27.8, COCO image-to-text R@1 43.2를 기록해 language layer가 vision encoder 역할을 학습할 수 있음을 보인다(Table 1). 그러나 같은 층을 별도 encoder로 배치하면 caption coverage 45.2%, precision 47.2%, perplexity 76.2로 native의 41.2%, 40.3%, 107.1을 모두 앞선다(Figure 5). POPE AUROC도 70.3에서 72.2로, SugarCrepe도 72.1에서 75.2로 오른다.

## 주요 실험 결과

동일 distilled visual layer·파라미터·학습 데이터를 사용한 Figure 5의 통제 비교다. Coverage와 precision은 CAPEval 사실 단위 비율(%, ↑), PPL은 COCO human reference caption perplexity(↓)다.

| COCO caption 지표 | Encoder-based | Native | 차이 |
| --- | ---: | ---: | ---: |
| CAPEval coverage (%, ↑) | **45.2** | 41.2 | **+4.0%p** |
| CAPEval precision (%, ↑) | **47.2** | 40.3 | **+6.9%p** |
| Caption perplexity (↓) | **76.2** | 107.1 | **-30.9 (-28.9%)** |

출처: [공식 논문 Figure 5와 Section 4.2](https://arxiv.org/html/2612.15118). 가장 큰 직접 품질 차이는 precision의 **+6.9%p**다. PPL 감소율은 $(107.1-76.2)/107.1=28.9\%$로 계산했다.

읽기 기제만 바꾼 최선의 변형도 격차를 남긴다(Figure 6). Image key 전용 softmax는 PPL을 98.9로 낮추지만 76.2에는 못 미친다. 반면 깊이를 줄이면 shared-weight encoder-based의 PPL 77.7에서 layer 1–14 읽기 차단 시 89.5, image token까지 layer 15부터 넣으면 100.5가 된다(Table 2). Encoder output을 layer 14에서 꺼내면 86.9이고 약 layer 20부터 full encoder 수준에 도달한다(Figure 8).

# Limitations / Discussion

- 핵심 통제 실험은 28-layer, 약 1.7B language model과 COCO caption 중심이다. 더 크고 깊은 instruction-tuned 모델에서도 같은 경계가 유지되는지는 후속 과제다.
- Visual branch는 SigLIP2 final feature를 ImageNet-1K로 distill하므로 약 20층이라는 값은 teacher와 목표에 의존하며 보편적 상수가 아니다.
- Encoder-based는 image token을 visual layer와 language layer에 연속 통과시켜 native보다 image 계산량이 많다. 이는 FLOPs 동률 효율 비교가 아니라 원인 규명 실험이다.
- CAPEval은 GPT-5.4 judge를 사용한다. Confidence interval과 perplexity를 함께 보고하지만 judge 의존성이 남는다.
- 공식 코드와 checkpoint가 아직 공개되지 않아 shared-weight 변형과 depth ablation의 독립 재현은 후속 공개에 달려 있다.

# 내가 이해한 핵심

“Encoder-free”는 encoder 기능이 사라졌다는 뜻이 아니라 그 기능이 language stack 안으로 이동했다는 뜻이다. Parameter sharing은 얻지만, image가 충분히 추상화되기 전에 text가 읽어야 하고 완성된 feature가 language lower layer를 지날 기회를 잃는다. 표현을 만드는 일과 그 표현을 언어 추론이 쓰게 하는 일은 서로 다른 깊이 요구를 가진다.

따라서 좋은 native 설계는 early visual block이나 pre-buffer로 encoding을 빨리 끝내고 나머지 층을 reading에 배정해야 한다. 이 논문은 별도 encoder가 항상 필요하다고 선언하기보다, **encoder를 없애려면 그 깊이를 어디에 다시 배치할지 설명해야 한다**는 원칙을 제시한다.

# 다음에 연결해서 읽을 논문

- [How Far Are We from Removing the Visual Encoder? Scaling Laws for Encoder-Free Multimodal Pretraining](https://arxiv.org/abs/2609.35457): encoder-free 모델의 scaling 관점과 depth 병목을 연결한다.
- [From Pixels to Words: Towards Native Vision-Language Primitives at Scale](https://arxiv.org/abs/2510.14979): pre-buffer를 사용하는 NEO 계열의 native visual primitive 구성을 다룬다.
- [Unbundling Multimodal Vision Encoding](https://arxiv.org/abs/2611.17334): 시각 인코딩 기능의 구조적 분리·재배치 대안과 비교할 수 있다.
