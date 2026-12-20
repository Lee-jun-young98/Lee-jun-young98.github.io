---
title: "HierGeo: Place-Aware Image-Text Retrieval for Earth Observation"
date: 2026-12-20
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요"
authors: "Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan"
paper: "https://arxiv.org/abs/2612.29418"
code: "https://github.com/mbzuai-oryx/HierGeo"
project: "https://mbzuai-oryx.github.io/HierGeo/"
thumbnail: "/papers/assets/vlm/hiergeo-place-aware-image-text-retrieval/hiergeo-pipeline.svg"
---

# 한 줄 요약

장소명이 포함된 위성영상 검색을 하나의 임베딩 점수에 맡기지 않고, 질의에서 국가·도시를 먼저 해석해 검색 공간을 지리 shard로 제한한 뒤 VLM으로 시각 의미를 순위화하는 계층형 검색 프레임워크다.

# 논문 정보

- 제목: HierGeo: Place-Aware Image-Text Retrieval for Earth Observation
- 저자: Shubham Patle, Muhammad Zaigham Zaheer, Salman Khan
- 발표: 확인 필요 (arXiv v1, 2026-12-17)
- 링크: [arXiv:2612.29418](https://arxiv.org/abs/2612.29418)
- 코드/프로젝트: [GitHub](https://github.com/mbzuai-oryx/HierGeo), [공식 프로젝트 페이지](https://mbzuai-oryx.github.io/HierGeo/), [데이터](https://huggingface.co/datasets/shubhampatle/HierGeo-Data)
- 키워드: image-text retrieval, Earth observation, geographic routing, CLIP, SigLIP2, metadata filtering

# 핵심 아이디어

기존 EO 이미지–텍스트 검색은 `산업 지역 in Izmir, Turkey` 같은 질의를 통째로 임베딩해 전 세계 갤러리를 순위화한다. 하지만 이 방식은 장면 범주는 잘 맞춰도 장소 제약을 쉽게 무시한다. HierGeo는 질의를 `loc`(장소)와 `prop`(범주·가시 속성)으로 분리한다. 결정적 parser가 `loc`을 국가와 도시로 정규화하고, geo-indexed vector database에서 해당 shard만 남긴다. 그 뒤 CLIP 또는 SigLIP2가 `prop`과 미리 계산한 이미지 임베딩의 cosine similarity로 후보를 정렬한다.

이를 위해 저자들은 140개국, 2,460개 국가–도시 쌍의 464,553개 위성 패치와 캡션으로 구성된 **HierGeo-Train**을 만들었다. 캡션의 장소명은 픽셀에서 추측하지 않고 POI 메타데이터에서 복사하며, 범주와 가시 속성만 생성한다. **HierGeo-Bench**는 전체 464,553개 갤러리 위에서 장소와 장면 범주를 함께 요구하는 23,470개 질의를 제공한다.

# VLM 관점에서 중요한 이유

이 논문은 구조화된 제약을 VLM 표현 안에 모두 압축하는 것이 항상 최선이 아님을 보여 준다. 전역 검색에서 모든 VLM의 nDCG@10이 0.003 이하였지만, 같은 임베딩을 국가·도시 shard 안에서 사용하면 0.45–0.51까지 오른다. 즉 **확실한 메타데이터 제약은 symbolic routing으로 처리하고, 모호한 시각 의미만 VLM에 맡기는 구성**이 훨씬 강하다.

또한 metadata-only lexical ranker가 0.626으로 모든 visual ranker를 이긴다는 결과를 숨기지 않는다. 이는 메타데이터로 relevance를 정의한 벤치마크에서 VLM 점수만 보고 모델 능력을 과대평가하지 않도록 하는 중요한 평가 원칙이다.

# Method

1. 자연어 질의 `q`에서 가장 긴 국가명 또는 별칭과, 그 국가에 속한 도시명을 결정적으로 찾아 `loc`과 `prop`으로 분리한다.
2. `loc`이 corpus에 있으면 국가 shard, 가능하면 국가–도시 shard를 선택한다. 지원하지 않는 국가거나 장소가 없으면 global search로 abstain한다.
3. 선택한 shard의 이미지 임베딩만 남기고, CLIP/SigLIP2 text encoder가 만든 `prop` 임베딩과 cosine similarity로 top-k를 정렬한다.
4. gallery에 장소 라벨이 없으면 이미지 임베딩 위의 linear router가 국가 또는 도시를 예측한다. 일부 라벨만 있을 때는 알려진 패치는 filter하고 나머지만 router로 보낸다.
5. CLIP ViT-L/14와 SigLIP2-L/16을 HierGeo-Train의 419,554개 training pair로 3 epoch fine-tuning한다. 같은 source scene의 여러 캡션은 multi-positive contrastive loss에서 모두 positive로 처리한다.

# 핵심 그림

이 연구의 핵심은 새 vision encoder보다 **질의 해석 → 지리 routing → shard 내부 VLM ranking**의 역할 분리에 있으므로, 원문 Figure 2의 전체 검색 아키텍처와 라벨이 없을 때의 router 분기를 함께 재구성했다.

![장소 제약이 포함된 자연어 질의를 장소와 시각 속성으로 분리하고, 국가·도시 shard를 선택한 뒤 CLIP 또는 SigLIP2로 후보 위성영상을 순위화하는 HierGeo 파이프라인](/papers/assets/vlm/hiergeo-place-aware-image-text-retrieval/hiergeo-pipeline.svg)

_HierGeo의 장소 우선 검색 구조. [원문 Figure 2와 §3.1–3.5](https://arxiv.org/html/2612.29418)를 바탕으로 재구성했다._

입력 질의는 `loc`과 `prop`으로 나뉜다. `loc`은 검색 결과의 점수에 섞이는 대신 어느 vector shard를 열지 결정하고, `prop`만 text encoder로 들어가 이미지 임베딩과 비교된다. 따라서 장소 constraint는 hard filter로 보장되고 VLM은 shard 안에서 장면 범주와 가시 속성을 구별하는 데 집중한다. 장소 라벨이 없을 때만 image embedding 기반 router가 shard 확률을 추정한다. 학습에서는 두 dual encoder를 장소가 명시된 캡션으로 fine-tuning하지만, 추론의 결정적 parser와 metadata filter는 학습 파라미터가 없다.

# Experiments / Results

## 주요 실험 결과

아래는 원문 **Table 7**의 routing ablation이다. 모든 값은 HierGeo-Bench의 positive가 있는 4,454개 질의에 대한 nDCG@10이며, 같은 ranker에서 검색 범위만 바꾼다. Global은 장소명을 ranker에 주지 않고 범주만으로 전체 464,553개 패치를 검색하고, Country 및 Country+city는 같은 질의를 해당 metadata shard로 제한한다.

| Ranker              | Global nDCG@10 ↑ | Country nDCG@10 ↑ | Country+city nDCG@10 ↑ | Global 대비 Country+city 차이 |
| ------------------- | ---------------: | ----------------: | ---------------------: | ----------------------------: |
| CLIP ViT-L/14       |           0.0025 |             0.243 |                  0.463 |                       +0.4605 |
| CLIP-(Ours)         |           0.0028 |             0.261 |                  0.497 |                       +0.4942 |
| RemoteCLIP ViT-L/14 |           0.0024 |             0.238 |                  0.449 |                       +0.4466 |
| SigLIP-L/16         |           0.0020 |             0.246 |                  0.457 |                       +0.4550 |
| SigLIP2-L/16        |           0.0023 |             0.267 |                  0.498 |                       +0.4957 |
| SigLIP2-(Ours)      |           0.0023 |             0.273 |              **0.513** |                   **+0.5107** |

출처: [원문 Table 7](https://arxiv.org/html/2612.29418). 이 값은 성공률(%)이 아니라 `[0,1]` 범위의 nDCG이므로 차이를 %p로 바꾸지 않았다. 가장 강한 SigLIP2-(Ours)도 global에서는 0.0023에 그치지만 country+city routing 뒤에는 0.513이 된다. 성능의 대부분이 더 큰 VLM이 아니라 올바른 검색 공간을 고르는 데서 나온다는 뜻이다.

- 동일한 country+city routing 아래 Table 6에서 SigLIP2-(Ours)는 0.513으로 pretrained SigLIP2의 0.498보다 +0.015 높다. CLIP fine-tuning의 증가는 +0.034다.
- metadata-only lexical match는 같은 shard 안에서 0.626을 기록해 모든 VLM ranker를 앞선다. relevance가 POI/category metadata로 정의된 만큼 반드시 함께 봐야 하는 참조선이다.
- SigLIP2-(Ours)는 외부 EO 7개 분류 benchmark 평균을 58.47%에서 61.96%로 높여 **+3.49%p** 개선했다. 다만 FMoW에서는 36.05%에서 33.30%로 **-2.75%p** 하락했다.
- scene-disjoint patch의 국가 top-1은 pretrained SigLIP2 23.9%에서 53.4%로 **+29.4%p** 올랐다. 하지만 이 patch의 97%가 training patch 1 km 이내라는 점을 함께 고려해야 한다.
- place label이 없을 때 learned router는 country filter 이득의 70–80%, country+city filter 이득의 63–72%를 회복했다. 라벨을 절반 숨긴 혼합 설정에서 filter-only 0.431보다 높은 0.562를 기록했지만, 전체 라벨 filter의 0.660에는 못 미쳤다.

# Limitations / Discussion

- HierGeo-Train은 POI 밀도가 높은 도시·주거·상업 지역에 편향되며, Residential과 Park가 전체의 58.1%를 차지한다.
- benchmark relevance가 학습 캡션을 만든 것과 같은 POI/category metadata에서 나오므로, metadata-only ranker가 구조적으로 유리하다.
- 전체 corpus의 약 90%가 fine-tuning split에도 포함되는 transductive benchmark다. scene-disjoint 분석이 이를 완화하지만 완전히 독립적인 인간 relevance 판단은 아니다.
- 질의는 template 기반이고 canonical place name을 쓴다. 공개 parser는 free-form 변형에서 0.037 nDCG@10에 그쳤고, gazetteer와 fuzzy matching을 추가해야 0.473까지 회복했다.
- learned router는 이미 라벨된 동일 지역 imagery가 있는 상황을 전제로 한다. 5 km 이내 training patch를 제거하면 country-filter 이득 회복률이 35–45%로 떨어진다.
- 장소 filter가 사용하는 국가·도시 필드가 틀리거나 오래되면 정확한 visual match도 검색 후보에서 제거될 수 있다.

# 내가 이해한 핵심

HierGeo의 가장 중요한 메시지는 “VLM이 장소를 더 잘 이해하게 만들자”보다 “확실한 장소 제약을 VLM이 무시할 수 없는 시스템 구조로 옮기자”에 가깝다. 장소와 시각 의미를 하나의 cosine similarity에 섞으면 작은 신호가 묻히지만, 먼저 검색 공간을 줄이면 기존 dual encoder도 실용적인 결과를 낸다.

동시에 이 논문은 routing의 큰 효과와 VLM fine-tuning의 작은 추가 효과를 분리해서 보고한다. 실제 검색 시스템을 평가할 때도 end-to-end 점수만 보지 말고 constraint resolver, candidate generator, semantic ranker, metadata baseline을 각각 측정해야 한다.

# 다음에 연결해서 읽을 논문

- [GeoCLIP: Clip-Inspired Alignment between Locations and Images for Effective Worldwide Geo-localization](https://arxiv.org/abs/2309.16020): 장소를 외부 filter가 아니라 learned coordinate representation으로 넣는 보완적 접근이다.
- [RemoteCLIP: A Vision Language Foundation Model for Remote Sensing](https://arxiv.org/abs/2306.11029): EO 전용 image-text pretraining과 HierGeo의 routing-first 설계를 비교하기 좋다.
- [CLOSP: A Unified Semantic Space for SAR, MSI, and Text in Remote Sensing](https://arxiv.org/abs/2507.10403): 좌표 조건을 포함한 원격탐사 cross-modal retrieval의 인접 연구다.
