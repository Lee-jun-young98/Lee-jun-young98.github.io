---
title: "MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search"
date: 2026-12-12
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "multimodal-agent"
  - "benchmark"
venue: "확인 필요 (arXiv preprint)"
authors: "Kartik Narayan et al."
paper: "https://arxiv.org/abs/2612.17347"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/mi-mmsearch-multi-image-vision-centric-benchmark/mi-mmsearch-pipeline.svg"
---

# 한 줄 요약

서로 다른 1~3개 이미지가 각각 필수 단서를 제공하도록 만든 339문항 벤치마크에서, 최고 검색 에이전트도 3이미지 정확도가 67.01%에 그치고 이미지 하나를 빼면 29.21~39.43%p 하락해 현재 멀티모달 에이전트의 병목이 검색 자체보다 교차 이미지 grounding과 증거 결합에 있음을 보인다.

# 논문 정보

- 제목: MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search
- 저자: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan
- 소속: Johns Hopkins University, Apple
- 발표: **확인 필요**; arXiv:2612.17347v1, 2026-12-10 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.17347), [공식 HTML](https://arxiv.org/html/2612.17347), [공식 PDF](https://arxiv.org/pdf/2612.17347)
- 코드/프로젝트: 공식 링크 없음; arXiv 메타데이터에는 데이터셋 공개 예정이라고만 명시
- 라이선스: arXiv perpetual non-exclusive license
- 키워드: multimodal agent, multi-image VQA, visual grounding, agentic search, benchmark

# 핵심 아이디어

기존 multimodal search benchmark는 이미지를 하나만 주거나, 여러 이미지를 주더라도 같은 범주의 대상을 collage로 묶는 경우가 많다. 그러면 에이전트는 첫 visual search로 대상을 식별한 뒤 나머지를 text search로 풀 수 있어 진짜 교차 이미지 추론을 측정하기 어렵다.

MI-MMSearch는 서로 다른 실세계 entity를 담은 이미지들을 독립 제약으로 만든다. 각 문항은 모든 이미지를 식별하고, 이미지에서 얻은 단서를 연결한 뒤, 최종 이미지 entity에서 다시 1~2 hop 떨어진 답을 웹에서 찾아야 한다. 따라서 어느 이미지 하나를 무시하거나 질문 문장만 검색하는 shortcut을 어렵게 한다.

벤치마크 생성도 text-first가 아니라 graph-first·vision-centric 방식이다. Wikidata에서 시각적으로 grounding 가능한 seed를 고르고, Wikidata·Wikipedia link·LLM densification을 결합한 MasterGraph를 만든다. 여기서 path, star, triangle/tetrahedron subgraph를 뽑아 질문을 만들고, entity 이름 누출 제거와 image-mandatory rewrite를 거쳐 네 단계 검증을 통과한 문항만 남긴다.

# VLM 관점에서 중요한 이유

이 논문은 멀티모달 에이전트의 성능을 단순한 “검색 가능 여부”와 분리한다. 검색 도구를 주면 Gemini-3-Flash-Preview는 29.49%에서 72.27%로 크게 오르지만, 이미지 수가 1개에서 3개로 늘면 같은 에이전트도 75.51%에서 67.01%로 떨어진다. 질문 난도와 모델 효과를 통제해도 3이미지 문항의 정답 odds는 1이미지의 0.53배다.

또한 도구 호출 순서를 강제로 `image → text` 블록으로 제한하면 자유롭게 image/text search를 교차할 때보다 정확도가 4.48%p 낮아진다. 즉 visual grounding은 처음 한 번 하고 끝나는 전처리가 아니라, 텍스트 검색 결과에 따라 이미지를 다시 확인하는 반복적 추론 연산이어야 한다.

# Method

1. Wikidata 전체 snapshot에서 관계 수, 이미지가 있는 이웃 비율, statement 수, sitelink 수를 조합한 점수로 시각적·구조적으로 풍부한 seed entity를 선별한다.
2. Seed마다 깊이 2의 BFS를 수행하고 Wikidata relation, Wikipedia hyperlink, LLM이 검증한 추가 relation을 합쳐 방향성 MasterGraph를 만든다.
3. Graph에서 path, star, convergent triangle 또는 fully connected subgraph를 표본화한다. 각 topology는 순차 multi-hop, 다중 제약 결합, 교차 source 추론을 유도한다.
4. Wikipedia에서 node별 fact sheet를 추출하되 정답과 중간 entity 이름은 제거한다. Graph topology, fact sheet, 이미지를 함께 넣어 후보 질문을 생성한다.
5. 질문을 visual-first로 다시 써서 모든 이미지가 서로 다른 필수 entity가 되게 하고, 마지막 이미지 단서에서 정답까지 1~2개의 추가 web hop을 남긴다.
6. 정확 문자열 누출, LLM 기반 암시적 누출, 단일 정답성, 외부 검색 필요성의 네 필터와 사람 검증을 통과한 339문항을 구성한다.
7. 평가는 같은 ReAct prompt, tool schema, 50-turn budget, retrieval backend와 GPT-4o judge를 사용해 direct inference와 agent inference를 비교한다.

# 핵심 그림

![Wikidata seed에서 topology-enriched MasterGraph를 만들고 visual-first VQA를 검증한 뒤 멀티모달 검색 에이전트를 평가하는 MI-MMSearch 전체 파이프라인](/papers/assets/vlm/mi-mmsearch-multi-image-vision-centric-benchmark/mi-mmsearch-pipeline.svg)

> 그림 1. MI-MMSearch의 benchmark 생성과 agent 평가 흐름. [공식 논문 Figure 1–2와 Section 2](https://arxiv.org/html/2612.17347)를 바탕으로 재구성했다.

대표 문제 예시보다 전체 파이프라인을 고른 이유는 논문의 핵심 기여가 특정 모델 아키텍처가 아니라 **모든 이미지가 필수 제약이 되도록 만드는 생성·검증 구조**이기 때문이다. 입력은 Wikidata/Wikipedia snapshot과 entity 이미지이며, MasterGraph의 topology가 질문의 reasoning 구조를 결정한다. 이후 visual-first rewrite와 네 단계 validation이 text-only shortcut을 제거하고, 출력된 1~3이미지 문항은 image search, text search, web visit을 오가는 에이전트에 들어간다. 별도 학습 단계는 없으며 평가 시 direct/agent 조건과 이미지 제거·도구 순서 intervention을 비교한다.

# Experiments / Results

339문항은 1이미지 98개, 2이미지 144개, 3이미지 97개로 구성된다. Agent inference 최고 전체 성능은 Gemini-3-Flash-Preview의 72.27%이고, Claude-4.7-Opus 69.61%, Claude-4.6-Sonnet 69.02%가 뒤를 잇는다. 반면 전문 공개 multimodal search agent는 Vision-DeepResearch-8B 14.74%, WebWatcher-7B 14.15%에 그쳐 큰 격차를 보인다.

이미지 수 증가의 영향도 크다. Vision-DeepResearch-8B는 1이미지 30.61%에서 3이미지 5.15%로 **25.46%p** 하락하고, WebWatcher-7B는 24.48%에서 7.21%로 **17.27%p** 하락한다. 강한 proprietary agent도 Gemini-3-Flash-Preview가 8.50%p, Claude-4.6-Sonnet이 8.53%p 떨어진다.

## 주요 실험 결과

Table 2의 agent inference 결과 중 대표 모델을 같은 50-turn·tool·judge 설정에서 비교했다. 정확도 단위는 `%`이며 높을수록 좋다.

| 모델 | 전체 정확도 | 1이미지 (n=98) | 2이미지 (n=144) | 3이미지 (n=97) | 1→3이미지 변화 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Gemini-3-Flash-Preview | **72.27** | 75.51 | 73.61 | **67.01** | -8.50%p |
| Claude-4.6-Sonnet | 69.02 | 72.44 | 70.13 | 63.91 | -8.53%p |
| GPT-5.2 | 57.52 | 57.14 | 61.11 | 52.57 | -4.57%p |
| Vision-DeepResearch-8B | 14.74 | 30.61 | 10.41 | 5.15 | -25.46%p |
| WebWatcher-7B | 14.15 | 24.48 | 11.80 | 7.21 | -17.27%p |

출처: [공식 논문 Table 2](https://arxiv.org/html/2612.17347). 서로 같은 agent-inference 조건의 값만 비교했으며, 변화는 3이미지 정확도에서 1이미지 정확도를 빼 계산했다.

Table 3의 leave-one-image-out 검증은 각 이미지가 실제로 필요한지를 더 직접 보여준다. Claude-4.6-Sonnet에서 3이미지 전체 입력은 63.91%지만 하나를 비우면 28.70~34.70%로 **29.21~35.21%p** 하락한다. 2이미지는 70.13%에서 30.70~34.00%로 **36.13~39.43%p** 하락한다. 모든 단일 제거 차이는 exact McNemar test에서 유의하며, 이미지를 전부 제거하면 각각 6.19%, 16.67%만 남는다.

# Limitations / Discussion

- 벤치마크는 339문항으로 작고, entity 중심 Wikidata/Wikipedia에 의존한다. 문서·차트·일상 장면처럼 graph entity로 표현하기 어려운 시각 추론을 대표하지 못한다.
- 질문 생성, relation densification, 누출 감사, 정답 유일성 판단에 LLM을 사용한다. 사람 검증을 거치지만 생성 모델의 편향과 미세한 누출을 완전히 배제할 수 없다.
- GPT-4o semantic judge를 모든 모델에 공통 적용해 비교 조건은 맞췄지만, exact answer와 장문 응답 간 판정 오류 가능성이 남는다.
- 평가가 웹 retrieval backend와 시점에 의존하므로 검색 결과 변화가 재현성에 영향을 줄 수 있다. 논문은 cache와 공통 harness를 설명하지만 dataset/code는 아직 공개되지 않았다.
- 이미지 제거 후에도 약 30% 정확도가 남는다. 남은 이미지로 추측하거나 검색 결과가 누락 이미지의 entity를 노출할 수 있어 “각 이미지가 정보 이론적으로 절대 필요하다”는 더 강한 주장을 보장하지는 않는다.
- 최신 proprietary model 이름과 결과는 API 버전 변화에 민감하다. 이 표는 논문의 2026년 실험 snapshot으로 읽어야 한다.

# 내가 이해한 핵심

멀티이미지 agent benchmark에서 중요한 것은 이미지 개수가 아니라 **단서의 독립성과 결합의 필수성**이다. 같은 개 품종 세 장을 붙인 collage와, 서로 다른 세 entity를 식별해 관계를 연결해야 하는 문제는 모델에 요구하는 계산이 다르다. MI-MMSearch는 graph topology와 leave-one-image-out 검증으로 이 차이를 측정 가능하게 만들었다.

결과는 현재 에이전트가 검색 도구를 갖췄다고 해서 multimodal research를 잘하는 것은 아님을 보여준다. 강한 모델은 필요한 시각 evidence를 찾아도 마지막 aggregation에서 실패하고, 공개 agent는 그보다 앞선 entity grounding에서 무너진다. 다음 개선점은 단순히 더 많은 tool call이 아니라 이미지별 belief state, 출처가 붙은 evidence memory, 검색 뒤 재-grounding하는 계획 정책에 가깝다.

# 다음에 연결해서 읽을 논문

- [MMSearch: Benchmarking the Potential of Large Models as Multi-modal Search Engines](https://arxiv.org/abs/2409.12959): single-image 중심의 초기 multimodal search 평가와 비교할 수 있다.
- [MMSearch-R1: Incentivizing LMMs to Search](https://arxiv.org/abs/2506.20670): 검색 trajectory를 강화학습하는 공개 agent가 MI-MMSearch에서 왜 낮은지 연결해 볼 수 있다.
- [Vision-DeepResearch: Incentivizing DeepResearch Capability in Multimodal Large Language Models](https://arxiv.org/abs/2601.22060): vision-centric deep research agent의 학습 목표와 교차 이미지 병목을 비교한다.
