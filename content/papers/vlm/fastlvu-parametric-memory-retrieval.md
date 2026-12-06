---
title: "FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval"
date: 2026-12-06
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "long-video"
venue: "arXiv 2026 (venue 확인 필요)"
authors: "Chuiyun Wu et al."
paper: "https://arxiv.org/abs/2612.06169"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/fastlvu-parametric-memory-retrieval/fastlvu-architecture.svg"
---

# 한 줄 요약

FastLVU는 긴 영상을 한 번만 local/global parametric memory로 압축하고, 질문마다 그 memory가 생성한 LoRA로 관련 chunk를 찾은 뒤 원본 64프레임에서 답하게 해 정확도와 반복 질의 효율을 함께 얻는다.

# 논문 정보

- 제목: FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval
- 저자: Chuiyun Wu, Pengfei Chen, Lingxi Xie, Xinyue Huo, Jiannan Ge, Kaiwen Duan, Jincheng Yang, Jiemin Fang, Xinggang Wang, Wenyu Liu, Qi Tian
- 발표: arXiv:2612.06169v1, 2026-12-03 제출; 학회 venue는 **확인 필요**
- 링크: [arXiv](https://arxiv.org/abs/2612.06169), [공식 HTML](https://arxiv.org/html/2612.06169), [공식 PDF](https://arxiv.org/pdf/2612.06169)
- 코드/프로젝트: 2026-12-06 기준 arXiv metadata와 본문에서 공식 공개 링크를 확인하지 못함
- 라이선스: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- 키워드: long-video understanding, frame retrieval, parametric memory, recurrent hypernetwork, LoRA

# 핵심 아이디어

긴 영상 QA에서 “관련 장면을 찾는 일”과 “그 장면의 세부를 읽어 답하는 일”을 분리한다. recurrent hypernetwork는 frozen VLM의 중간 특징으로 각 chunk의 local memory와 전체 영상의 global memory를 한 번 만들어 캐시한다. 질문이 들어오면 parameter decoder가 local/global state와 query gate를 결합해 chunk별 LoRA를 생성하고, 시각 입력 없이 질문 NLL을 계산해 관련 chunk를 순위화한다. 최종 답변 때는 retrieval LoRA를 제거하고 선택된 top-4 chunk의 원본 64프레임을 base VLM에 넣는다.

# VLM 관점에서 중요한 이유

이 논문의 중요한 선택은 압축 memory가 세부 답변을 직접 생성하도록 강요하지 않는다는 점이다. Table 5에서 memory-only QA는 Qwen3-VL-4B 기준 30.6%지만 원본 프레임을 다시 읽는 방식은 56.9%다. 즉 parametric memory는 고밀도 사실 저장소라기보다 **재사용 가능한 시각 검색 인덱스**로 쓰일 때 강하다. 동일 영상에 질문이 반복되는 환경에서는 전체 visual prefill을 매번 되풀이하지 않으면서도 최종 reasoning은 원본 evidence에 근거한다.

# Method

1. **특징 추출과 memory 쓰기:** 영상을 chunk로 나누고 frozen VLM의 대상 LM layer hidden state를 뽑는다. GDN2 기반 writer가 decay·erase·write gate로 고정 크기 state를 갱신한다. chunk의 write term $S_j^{loc}=K_j^TU_j/n_j$은 local memory로, 희소 uniform overview의 마지막 recurrent state는 $S^{glob}$로 저장한다. 토큰 수에 대한 update 복잡도는 선형이며 영상별 gradient 최적화는 없다.
2. **두 단계 학습:** memory internalization 단계는 writer와 decoder를 response-token CE로 학습한다. retrieval adaptation 단계는 writer를 고정하고 decoder increment와 query gate만 listwise ranking, counterfactual, positive, anchor loss로 조정한다. base VLM은 두 단계 모두 frozen이다.
3. **질문별 LoRA와 검색:** query gate $g(q)$가 global branch만 조절해 $\Delta W_j(q)=(B_j^{loc}+g(q)B^{glob})\hat A$를 만든다. 각 candidate LoRA를 주입한 text-only VLM이 질문 NLL을 내고, NLL이 낮은 top-4 chunk를 선택한다.
4. **원본 evidence로 답변:** 선택된 chunk당 16프레임, 총 64프레임을 시간순으로 base VLM에 넣는다. 이때 retrieval용 LoRA는 사용하지 않으므로 압축 state의 세부 손실을 원본 영상으로 보완한다.

# 핵심 그림

![긴 영상을 local/global parametric memory로 한 번 쓰고 질문별 LoRA로 chunk를 검색한 뒤 원본 64프레임에서 답하는 FastLVU 구조](/papers/assets/vlm/fastlvu-parametric-memory-retrieval/fastlvu-architecture.svg)

> 그림 1. FastLVU의 memory construction → query-dependent retrieval → original-frame answering 흐름. [공식 논문 Figure 2, Figure 3, Equations 3·6–10](https://arxiv.org/html/2612.06169)을 바탕으로 한국어로 재구성했다. 원 구조도를 복제하지 않고 학습 시 고정/학습 모듈과 추론 시 재사용 경로가 한눈에 보이도록 다시 그렸다.

benchmark 결과 그림보다 architecture를 고른 이유는 기여의 핵심이 단일 점수보다 **memory는 위치를 찾고, 원본 프레임은 답한다**는 역할 분리에 있기 때문이다. 왼쪽의 영상별 쓰기는 질문과 무관하게 한 번 수행되고, 가운데의 질문 gate와 chunk별 LoRA만 질의마다 달라진다. 오른쪽의 최종 VLM은 retrieval adapter가 아니라 base parameter로 원본 프레임을 읽는다. 학습에서는 먼저 CE로 memory internalization을 하고, 이후 writer를 고정한 채 ranking 계열 loss로 retrieval decoder만 적응시킨다.

# Experiments / Results

Qwen3-VL-4B에서 2 fps로 최대 2,048프레임을 살펴본 뒤 64프레임으로 답하는 동일 설정을 중심으로 비교한다. 네 benchmark 모두에서 동일 backbone·64-frame budget의 가장 강한 frame selector OTFS를 넘는다.

## 주요 실험 결과

| 방법 (Qwen3-VL-4B) | 입력 → 답변 프레임 | LongVideoBench Acc. (%) ↑ | LVBench Acc. (%) ↑ | CG-Bench Mini Acc. (%) ↑ | MLVU M-Avg (%) ↑ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Uniform | 64 | 62.9 | 43.5 | 42.0 | 66.5 |
| Dense input | 2 fps (최대 2,048) | 64.1 | 55.3 | 47.9 | 73.4 |
| OTFS | 2 fps (최대 2,048) → 64 | 67.5 | 52.6 | 49.2 | 74.3 |
| **FastLVU** | **2 fps (최대 2,048) → 64** | **69.7** | **56.9** | **52.2** | **74.9** |
| FastLVU − OTFS | 동일 64-frame 답변 예산 | **+2.2%p** | **+4.3%p** | **+3.0%p** | **+0.6%p** |

출처: [공식 논문 Table 1과 Section 4.2](https://arxiv.org/html/2612.06169#S4). 비교 행은 backbone과 답변 frame budget이 같은 조건만 사용했다. 논문의 “0.6–4.3%” 개선 범위와 직접 대조했다.

반복 질의 효율은 단일 NVIDIA A800 80GB, LVBench 영상 5개와 질문 76개 조건이다. full-context recomputation의 amortized 100.5초/query, 64.9 GiB에서 FastLVU는 9.8초/query, 13.4 GiB로 줄었다. 이는 **10.3배 속도 향상**과 **79.4% peak-memory 감소**다. 다만 Uniform-64는 2.7초/query로 더 빠르므로 주장은 최저 지연 자체가 아니라 더 높은 QA 정확도를 유지하는 효율적 retrieval이다. 수치는 [Table 2](https://arxiv.org/html/2612.06169#S4.T2)에서 확인했다.

# Limitations / Discussion

- 고정 16-frame chunk는 사건 경계를 잘라 evidence를 분산시킬 수 있다. 저자도 content-aware chunking을 후속 과제로 명시한다.
- memory construction 80.5초/video가 선행되므로 질문이 하나뿐인 영상에서는 amortization 이점이 작다.
- 평가가 객관식 benchmark와 Qwen 계열 세 backbone에 집중되어 자유형 생성과 다른 VLM family 일반화는 더 확인해야 한다.
- top-4 chunk 고정 예산은 질문 난이도에 따라 많거나 부족할 수 있다. memory-only 30.6%는 압축 memory가 세부 답변을 대체하지 못함도 보여 준다.
- 코드가 아직 공개되지 않아 효율 수치와 학습 비용을 독립 재현하기 어렵다.

# 내가 이해한 핵심

FastLVU는 긴 영상을 작은 표현으로 완전히 요약하려 하지 않는다. parametric memory에는 답 자체가 아니라 **어디를 다시 봐야 하는지**를 저장한다. 가장 설득력 있는 결과는 memory-only 30.6%와 retrieved-frame 56.9%의 차이다. 압축 representation이 원본 관찰을 대체하기보다 원본 관찰을 호출하는 controller가 될 수 있음을 보여 준다.

# 다음에 연결해서 읽을 논문

- [From Content to Knowledge: Lightning Fast Long-Video Understanding with Neural Knowledge Representations](https://arxiv.org/abs/2606.11913): 영상을 parameter에 저장해 visual token 없이 답하는 NKR과 retrieval용 memory의 차이를 비교할 수 있다.
- [Frames2LoRA: Spatiotemporal Information Compression in Video LLMs](https://arxiv.org/abs/2606.01960): visual representation에서 adapter를 직접 생성하는 계열과 recurrent writer를 연결해 볼 수 있다.
- [StreamTTT: Test-Time Training with Streaming Visual Context](https://arxiv.org/abs/2608.01396): online fast weight와 KV cache 방식 대비 query-independent bank의 장단점을 볼 수 있다.
