---
title: "Scale Can’t Overcome Pragmatics: The Impact of Reporting Bias on Vision-Language Reasoning"
date: 2026-12-21
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "TACL 2026"
authors: "Amita Kamath, Jack Hessel, Khyathi Chandu, Jena D. Hwang, Kai-Wei Chang, Ranjay Krishna"
paper: "https://aclanthology.org/2026.tacl-1.41/"
code: "https://github.com/amitakamath/reporting_bias"
project: ""
thumbnail: "/papers/assets/vlm/scale-cant-overcome-pragmatics-reporting-bias-vlm-reasoning/reporting-bias-pipeline.svg"
---

# 한 줄 요약

웹 규모 이미지–텍스트 데이터에서도 공간·시간·부정·계수 정보는 인간의 보고 편향 때문에 거의 쓰이지 않으며, 모델과 데이터의 규모만 키우기보다 해당 정보를 요구하는 수집 지침으로 학습 분포를 바꿔야 VLM 추론이 개선된다는 연구다.

# 논문 정보

- 제목: Scale Can’t Overcome Pragmatics: The Impact of Reporting Bias on Vision-Language Reasoning
- 저자: Amita Kamath, Jack Hessel, Khyathi Chandu, Jena D. Hwang, Kai-Wei Chang, Ranjay Krishna
- 발표: Transactions of the Association for Computational Linguistics (TACL), Volume 14, 2026, pp. 918–935
- 링크: [ACL Anthology](https://aclanthology.org/2026.tacl-1.41/), [PDF](https://aclanthology.org/2026.tacl-1.41.pdf), [DOI](https://doi.org/10.1162/tacl.a.690)
- 코드/데이터: [GitHub](https://github.com/amitakamath/reporting_bias)
- 키워드: reporting bias, pragmatics, vision-language reasoning, data curation, scaling laws, spatial reasoning, negation, counting, temporal reasoning

# 핵심 아이디어

사람은 이미지에 보이는 모든 사실을 말하지 않는다. 대화의 목적에 충분하고 관련 있는 정보만 말하기 때문에, “세 사람이 있다”, “컵이 탁자 왼쪽에 있다”, “개가 아직 원반을 잡지 않았다” 같은 자명하거나 암묵적인 사실은 캡션에서 체계적으로 빠진다. 저자들은 이를 Grice의 대화 격률과 인지과학의 관점에서 **보고 편향(reporting bias)** 으로 설명한다.

연구는 네 단계로 이 가설을 검증한다. 먼저 LAION-2B, LLaVA-1.5 학습 데이터, PixMo를 포함한 Molmo 학습 데이터에서 공간·부정·시간·계수 표현의 빈도와 실제 시각 근거가 있는 비율을 추정한다. 다음으로 각 능력을 분리한 네 벤치마크에서 contrastive·generative VLM을 평가한다. 이어 32개 OpenCLIP 설정으로 모델·데이터·연산량 스케일링과 다국어 다양성이 결손을 메우는지 본다. 마지막으로 같은 COCO 이미지에 서로 다른 주석 지침을 주는 통제 실험과 26K 예제 fine-tuning으로, 의도적 데이터 수집이 결손을 줄일 수 있는지 확인한다.

# VLM 관점에서 중요한 이유

이 논문은 VLM의 추론 실패를 아키텍처나 목적함수만의 문제로 보지 않고 **학습 데이터에서 감독 신호 자체가 생성되지 않는 과정**까지 거슬러 올라간다. LAION-2B에서 공간 표현의 추정 실제 발생률은 0.1%이고, OpenCLIP은 연산량을 늘려도 공간·시간 성능이 개선되지 않는다. 입력에 필요한 관계가 거의 언어화되지 않았다면, 단순한 규모 확장은 같은 편향을 더 많이 복제할 뿐이라는 설명이다.

또한 이 결손은 고정된 모델 능력의 한계가 아니다. 계수 정보가 39%가 되도록 구성한 26K fine-tuning 데이터는 같은 크기의 LLaVA instruction data보다 계수 정확도를 3.7%p 높인다. 즉 데이터 수집 지침은 부수적인 annotation detail이 아니라 VLM이 어떤 시각 관계를 배우는지 결정하는 모델 설계 요소다.

# Method

1. **이론에서 가설 도출:** 화자는 관련성·정보량을 지키려 자명한 사실을 생략한다는 화용론적 설명에서 공간, 시간, 부정, 계수의 네 결손 유형을 정한다.
2. **코퍼스 감사:** 각 유형의 keyword를 검색해 occurrence를 구하고, 코퍼스·유형별 100개 표본을 사람이 검사해 실제 이미지에서 그 관계가 성립하는 true-positive rate를 곱한다. 이는 정밀한 prevalence가 아니라 거친 추정치다.
3. **능력별 벤치마크:** 공간은 What’sUp 412개, 계수는 CountBench 507개, 부정은 VAW 800개, 시간은 ControlledImCaps 200개를 재구성한다. Contrastive VLM은 후보 caption score, generative VLM은 MCQ 응답으로 비교하되 계수만 숫자를 직접 생성한다.
4. **스케일링 검사:** LAION-80M/400M/2B와 서로 다른 ViT 크기·학습량을 조합한 OpenCLIP 32개를 평가해 compute 증가가 네 능력의 loss를 줄이는지 본다. 번역된 비영어 caption을 추가한 모델도 별도로 비교한다.
5. **개입:** 동일한 COCO 이미지 100장에 COCO, LLaVA-1.5, PixMo, 저자 지침을 각각 적용해 주석 내용의 변화를 측정한다. 이어 계수 예제 비율을 39%로 맞춘 LLaVA-IT+TallyQA 26K 데이터와 일반 LLaVA-IT 26K 데이터를 같은 조건으로 fine-tuning한다.

# 핵심 그림

핵심 기여는 새 VLM 블록보다 **사람의 서술 습관에서 출발해 데이터 결손, 모델 실패, 수집 개입까지 인과 가설을 검증하는 전체 파이프라인**에 있으므로, 원문 §3–6과 Figure 3의 역할을 하나의 흐름으로 재구성했다.

![사람의 보고 편향이 이미지 캡션에서 공간·부정·시간·계수 정보를 누락시키고, 코퍼스 감사와 VLM 벤치마크 및 스케일링 분석을 거쳐 reasoning-aware 주석 지침과 fine-tuning으로 이어지는 검증 파이프라인](/papers/assets/vlm/scale-cant-overcome-pragmatics-reporting-bias-vlm-reasoning/reporting-bias-pipeline.svg)

_보고 편향 검증과 완화 파이프라인. [원문 §3–6 및 Figure 3](https://aclanthology.org/2026.tacl-1.41.pdf)를 바탕으로 재구성했다._

입력은 웹 이미지와 사람이 쓴 alt-text·caption이다. 화용론적 생략은 공간·부정·시간·계수 표현의 빈도를 낮추고, keyword 검색과 수동 true-positive 검증이 이 결손을 수치화한다. 같은 네 축의 benchmark가 학습 분포와 VLM 정확도의 대응을 확인하고, OpenCLIP scaling 분석은 더 큰 compute가 공간·시간 결손을 메우지 못함을 보여 준다. 완화 단계에서는 annotator에게 네 정보를 명시적으로 요구하고, 그 분포를 모사한 fine-tuning 데이터로 모델 성능 변화를 측정한다. 학습 흐름은 reasoning-aware caption을 VLM에 넣는 방향이고, 추론은 네 benchmark에서 기존과 동일하게 image–caption 선택 또는 숫자 생성으로 평가한다.

# Experiments / Results

## 주요 실험 결과

아래 첫 표는 원문 **Table 2**에서 공개 학습 데이터를 쓰는 generative VLM과 강한 비교 모델을 발췌한 정확도다. 공간·부정·시간은 선택형이고 계수는 숫자 직접 응답이며, 서로 다른 열을 하나의 평균으로 합치지 않았다.

| 모델                 | 공간 정확도 (%) ↑ | 부정 정확도 (%) ↑ | 계수 정확도 (%) ↑ | 시간 정확도 (%) ↑ |
| -------------------- | ----------------: | ----------------: | ----------------: | ----------------: |
| LLaVA-1.5-7B         |              37.6 |              33.4 |              47.3 |              72.5 |
| LLaVA-1.5-13B        |              61.7 |              28.4 |              48.9 |              74.5 |
| Molmo 7B-O           |              75.5 |              38.4 |              77.5 |              78.0 |
| Molmo 7B-D           |              87.6 |              41.3 |              83.8 |              80.5 |
| Qwen2-VL 7B-Instruct |              98.3 |              56.1 |              85.8 |              84.0 |
| GPT o1               |              97.6 |              64.7 |              88.2 |              97.0 |
| Human estimate       |             100.0 |             100.0 |             100.0 |             100.0 |

출처: [원문 Table 2](https://aclanthology.org/2026.tacl-1.41.pdf). 같은 LLaVA-1.5 계열에서 7B→13B는 공간을 **+24.1%p** 높였지만 부정은 **-5.0%p**, 계수는 +1.6%p, 시간은 +2.0%p에 그친다. 가장 강한 공개 계열인 Molmo 7B-D도 사람 대비 부정에서 **-58.7%p**다. Qwen2-VL과 GPT o1은 공간·시간에서 격차를 크게 줄이지만 부정은 각각 사람보다 -43.9%p, -35.3%p 낮아 네 능력이 함께 따라오지 않는다.

원문 **Table 4**의 통제 fine-tuning 결과는 데이터 양을 26K로 맞추고 계수 정보 비율만 바꾼다.

| 설정                           | 학습 데이터 내 계수 정보 추정 비율 (%) | 계수 정확도 (%) ↑ | Base 대비 차이 |
| ------------------------------ | -------------------------------------: | ----------------: | -------------: |
| LLaVA-1.5-13B base             |                                    6.0 |              49.8 |              — |
| FT on LLaVA-IT (26K)           |                                    6.9 |              50.7 |         +0.9%p |
| FT on LLaVA-IT + TallyQA (26K) |                                   39.0 |              54.4 |     **+4.6%p** |

출처: [원문 Table 4와 §6.3](https://aclanthology.org/2026.tacl-1.41.pdf). 같은 26K fine-tuning끼리 비교하면 reasoning-aware 혼합 데이터가 일반 LLaVA-IT보다 **+3.7%p** 높다. 이는 단순히 예제를 더 본 효과가 아니라 해당 개념이 실제로 포함된 비율의 효과를 분리한 비교다.

- 원문 Table 1에서 LAION-2B의 추정 실제 발생률은 공간 0.1%, 부정 1.7%, 시간 0.1%, 계수 0.2%다. keyword 자체의 occurrence와 시각적으로 참인 occurrence가 크게 다르므로 문자열 빈도만으로 감독량을 과대평가하면 안 된다.
- 동일 이미지 100장을 쓴 Table 3에서 저자 지침은 COCO 지침 대비 부정을 2%→52%로 **+50%p**, 시간을 2%→44%로 **+42%p** 끌어낸다. 공간은 8%→14%(+6%p), 계수는 23%→39%(+16%p)다.
- OpenCLIP scaling에서 계수는 compute 증가에 따라 나아지지만 인간 수준까지 여러 자릿수의 추가 compute가 필요하고, 공간·시간은 개선 추세가 없다. 부정 loss도 약 87%에 머문다.
- 다국어 caption을 영어로 번역해 추가한 CLIP ViT-B/32는 영어-only 모델보다 공간 3.2%p, 계수 20.1%p, 시간 7.0%p 낮았고 부정만 4.0%p 높았다. 언어 다양성만으로 네 결손이 해결되지는 않았다.

# Limitations / Discussion

- 저자들이 제안한 reasoning-aware 지침으로 대규모 pretraining corpus를 실제 수집하지 못했다. 26K fine-tuning은 가능성을 보여 주지만 full pretraining에서 같은 효과가 유지되는지는 미검증이다.
- keyword 검색 후 유형별·코퍼스별 100개만 수동 검사한 발생률은 거친 추정치다. 동의어·구문·시각적으로 암묵적인 감독을 놓칠 수 있고, false positive 비율의 표본 오차도 크다.
- 네 benchmark는 기존 데이터를 재구성했고 크기가 200–800개로 작다. 특히 CountBench 원본이 LAION에서 왔다는 contamination 가능성을 줄이려고 caption을 단순화했지만 완전히 독립적인 평가라고 보기는 어렵다.
- 생성형 모델의 계수는 다른 세 과제와 달리 선택형이 아니라 숫자 직접 응답이다. 네 열을 단순 평균하면 prompt format 차이가 섞인다.
- 스케일링 법칙은 관측 범위 밖에서도 같은 추세가 이어진다는 가설이다. 저자들도 훨씬 큰 규모에서 추세가 바뀔 가능성을 제한점으로 명시한다.
- 모델 성능과 학습 데이터의 표현 빈도 사이의 상관은 강하지만, 모든 모델의 실제 비공개·혼합 학습 데이터와 curriculum을 통제한 인과 실험은 아니다.

# 내가 이해한 핵심

이 논문에서 “scale can’t overcome”은 큰 모델이 절대로 추론할 수 없다는 뜻이 아니다. 관찰한 데이터 생성 과정이 필요한 사실을 거의 쓰지 않는다면, 같은 과정을 확대하는 것만으로는 감독 신호의 상대적 결손이 사라지지 않는다는 주장이다. 실제로 closed/mixed-data 모델 일부는 높은 공간·시간 정확도를 보이므로 아키텍처의 불가능성보다 데이터 구성의 차이가 더 설득력 있는 설명이다.

따라서 VLM 데이터 파이프라인은 caption 수나 토큰 수만 세지 말고, 목표 능력별로 **이미지에서 확인 가능하며 텍스트에 명시된 감독 신호의 coverage**를 측정해야 한다. 데이터 수집 지침, 합성 caption 검증, benchmark 설계가 하나의 닫힌 루프로 연결되어야 한다는 것이 실무적 결론이다.

# 다음에 연결해서 읽을 논문

- [What’s “up” with vision-language models? Investigating their struggle with spatial reasoning](https://aclanthology.org/2023.emnlp-main.568/): 이 논문이 공간 평가에 사용한 What’sUp benchmark의 원 연구다.
- [TallyQA: Answering Complex Counting Questions](https://arxiv.org/abs/1810.12440): reasoning-aware fine-tuning 데이터의 계수 예제를 제공한 benchmark다.
- [DataComp: In Search of the Next Generation of Multimodal Datasets](https://arxiv.org/abs/2304.14108): 고정된 모델·평가 아래 데이터 큐레이션 자체를 비교하는 더 넓은 프레임이다.
- [UniBench: Visual Reasoning Requires Rethinking Vision-Language Beyond Scaling](https://arxiv.org/abs/2408.04810): VLM reasoning에서 단순 scale의 한계를 독립적으로 점검한 인접 연구다.
