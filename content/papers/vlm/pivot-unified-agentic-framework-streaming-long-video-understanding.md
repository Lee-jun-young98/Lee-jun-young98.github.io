---
title: "PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding"
date: 2026-12-07
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "video-language-model"
  - "multimodal-agent"
venue: "NeurIPS 2026"
authors: "Qiushi Lyu et al."
paper: "https://arxiv.org/abs/2612.07981"
code: "https://github.com/AlfredLyu/PIVOT"
project: ""
thumbnail: "/papers/assets/vlm/pivot-unified-agentic-framework-streaming-long-video-understanding/pivot-architecture.svg"
---

# 한 줄 요약

PIVOT은 긴 영상을 순서대로만 보면서 제한된 구조화 메모리를 갱신하고, 질문별 planner가 기억 검색·현재 장면 분석·검증을 반복해 지금 답할지 더 기다릴지를 결정하는 streaming video agent다.

# 논문 정보

- 제목: PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding
- 저자: Qiushi Lyu, Qianlan Yang, Ziqi Pang, Dongxu Li, Wentao Wu, Aleksei Timofeev, Zhe Gan, Yu-Xiong Wang, Liang-Yan Gui
- 발표: **NeurIPS 2026**; arXiv:2612.07981v1, 2026-12-04 제출
- 링크: [NeurIPS 공식 포스터](https://neurips.cc/virtual/2026/poster/152042), [OpenReview](https://openreview.net/forum?id=VxtrscFTfw), [arXiv](https://arxiv.org/abs/2612.07981), [공식 HTML](https://arxiv.org/html/2612.07981), [공식 PDF](https://arxiv.org/pdf/2612.07981)
- 코드/벤치마크: [저자 공식 GitHub 저장소](https://github.com/AlfredLyu/PIVOT)
- 라이선스: 논문은 [arXiv perpetual non-exclusive license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html); 아래 그림은 원문을 복제하지 않고 직접 재구성
- 키워드: streaming long-video QA, bounded memory, multimodal agent, answer timing, Ref2Stream

# 핵심 아이디어

기존 long-video agent는 질문과 전체 영상을 미리 받고 필요한 장면을 탐색한다. 반대로 streaming 방식은 미래 프레임과 미래 질문을 알 수 없으므로, 관찰 당시부터 **질문 비종속 기억**을 남기고 이미 들어온 질문에는 필요한 evidence가 충분한지 계속 판단해야 한다. PIVOT은 이를 두 경로로 분리한다. memory manager는 짧은 video chunk를 frame buffer, scene log, character registry, question evidence로 압축하고, core planner는 활성 질문마다 memory retrieval, current-chunk analysis, reflection 중 필요한 action을 골라 answer 또는 defer를 출력한다.

논문은 평가 프로토콜도 함께 제안한다. Ref2Stream은 시간 구간 annotation이 있는 offline QA를 질문 시점 기준 past·present·future 문제로 바꾸며, LVBench에 적용한 LVBench-Ref2Stream은 977개 source QA에서 temporal variant 하나씩을 고정해 정확도와 정답 가능 시점 이후 지연을 함께 측정한다.

# VLM 관점에서 중요한 이유

이 논문은 streaming VLM을 단순한 KV-cache 압축 문제가 아니라 **부분 관찰 아래의 온라인 의사결정**으로 다시 정의한다. FIFO는 최근 장면에는 강하지만 먼 과거를 잊고, reservoir는 과거 coverage를 늘리는 대신 현재·미래 질문의 정확도와 지연을 손해 본다. PIVOT은 raw frame 보존 경쟁 대신 텍스트 구조화 기억과 질문별 action loop를 결합한다. 특히 질문 유형을 oracle label로 주지 않고, 답할 수 있는 상태인지 agent가 스스로 추론한다는 점이 실제 always-on assistant에 더 가깝다.

# Method

1. **엄격한 streaming 입력:** 영상은 연속 chunk $C_k$로만 읽고 지난 raw frame을 임의로 다시 열지 않는다. 질문은 각 query time에 공개되며 답할 때까지 active set에 남는다.
2. **구조화된 bounded memory:** memory manager가 현재 chunk와 짧은 overlap을 읽어 scene log를 추가하고, 반복 인물의 안정된 identity를 character registry에 유지하며, 이미 활성화된 질문에는 compact evidence note를 남긴다. frame buffer를 제외한 장기 기억은 token-budgeted reservoir sampling으로 제한한다.
3. **planner-controlled action loop:** 질문별 core planner가 관련 memory 검색, 현재 chunk와 검색 evidence의 공동 분석, candidate reflection을 선택적으로 호출한다. evidence가 충분하면 answer하고, 아직 미래 장면이 필요하면 defer한 뒤 다음 chunk에서 다시 평가한다.
4. **Ref2Stream 평가:** reference interval $[l,r]$를 이용해 query time을 evidence 뒤, 위, 앞으로 옮겨 past·present·future 문제를 만든다. 정답 가능 시점 $g_i$ 이후의 지연만 $\max(0,t_i^a-g_i)$로 계산하며, 답하지 않은 문항은 accuracy에서는 오답이지만 latency 평균에서는 제외한다.

# 핵심 그림

![영상 chunk가 구조화된 제한 메모리로 들어가고 질문별 planner가 검색·분석·검증을 거쳐 답변 또는 보류를 선택하는 PIVOT 구조](/papers/assets/vlm/pivot-unified-agentic-framework-streaming-long-video-understanding/pivot-architecture.svg)

> 그림 1. PIVOT의 streaming memory maintenance와 agentic question processing. [공식 논문 Figure 2와 Sections 5.1–5.2](https://arxiv.org/html/2612.07981#S5)를 바탕으로 한국어로 재구성했다. 원본 그림의 pixel이나 배치를 복제하지 않고, 입력 → 기억 모듈 → planner action → answer/defer 흐름과 학습 없는 inference-only 구성을 다시 그렸다.

정성 예시보다 architecture를 고른 이유는 이 논문의 핵심 기여가 특정 답변 사례가 아니라 **질문이 오기 전부터 유지되는 공통 기억**과 **질문이 온 뒤의 적응적 판단**을 분리한 데 있기 때문이다. 위쪽 경로는 매 chunk마다 먼저 실행되어 raw frame을 제한된 기억으로 바꾸고, 아래쪽 경로는 활성 질문마다 관련 기록과 현재 chunk를 읽는다. `defer`는 실패 출력이 아니라 미래 evidence를 기다리는 명시적 action이며, 다음 chunk에서 같은 질문을 다시 planner에 넣는다. 논문은 별도 학습·fine-tuning 없이 Gemini-3.1-Flash-Lite-Preview 호출만으로 전체 pipeline을 구성한다.

# Experiments / Results

주 실험은 LVBench-Ref2Stream에서 모든 방법에 동일한 **50K token-equivalent shared-memory budget**을 적용한다. PIVOT의 모든 모듈은 Gemini-3.1-Flash-Lite-Preview를 backbone으로 사용한다. 아래 표는 Table 1의 전체 지표 중 같은 streaming protocol에서 핵심 비교만 옮겼다.

## 주요 실험 결과

| 방법 | Backbone / 기억 방식 | Overall Acc. (%) ↑ | Overall Latency (초) ↓ | ARS ↑ | Past Acc. (%) ↑ | Present Acc. (%) ↑ | Future Acc. (%) ↑ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gemini FIFO | Gemini-3.1-Flash-Lite / 최근 frame | 44.8 | 97.2 | 0.461 | 31.4 | 79.4 | **53.2** |
| GPT-4o FIFO | GPT-4o / 최근 frame | 46.7 | 89.6 | 0.484 | 36.1 | 77.8 | 52.8 |
| Gemini reservoir | Gemini-3.1-Flash-Lite / 균등 표본 frame | 44.1 | 85.3 | 0.472 | 41.4 | 54.0 | 45.5 |
| Dispider | prior streaming method | 32.8 | 45.6 | 0.318 | 32.3 | 42.9 | 31.8 |
| TimeChat-Online | prior streaming method | 23.5 | 40.8 | 0.447 | 24.6 | 42.9 | 19.9 |
| **PIVOT** | **Gemini-3.1-Flash-Lite / 구조화 기억 + planner** | **56.6** | **37.6** | **0.574** | **56.9** | **81.0** | 53.0 |

출처: [공식 논문 Table 1과 Section 6.3](https://arxiv.org/html/2612.07981#S6.SS3). 전체 accuracy가 가장 높은 직접 MLLM baseline GPT-4o FIFO 대비 PIVOT은 **+9.9%p**이고 latency는 **52.0초 감소**한다. 같은 Gemini backbone의 FIFO 대비 accuracy는 **+11.8%p**, ARS는 **+0.113**이다. 다만 future accuracy만 보면 Gemini FIFO가 0.2%p 높으므로 모든 temporal slice를 지배한다고 해석하면 안 된다.

component ablation도 역할 분리를 뒷받침한다. structured memory를 plain-text buffer로 바꾸면 accuracy가 56.6%에서 50.2%로 **6.4%p 하락**하고 latency는 37.6초에서 70.9초로 늘어난다. modular question processing을 없애면 future accuracy가 53.0%에서 39.8%로 **13.2%p 하락**한다([Table 2](https://arxiv.org/html/2612.07981#S6.T2)). 외부 benchmark에서는 TimeChat-Online 대비 StreamingBench **+8.2%p**, OVO-Bench **+15.2%p**지만, 논문도 offline model과 strict-streaming model은 직접 비교가 아니라고 구분한다.

# Limitations / Discussion

- 평균 throughput은 실시간 가능성을 보이지만 hard per-chunk latency guarantee는 없다. 32초 chunk의 90백분위 처리 시간이 19.95초이고 96.7%만 chunk duration 안에 끝난다.
- chunk가 모일 때만 memory update와 질문 재평가를 하므로 chunk size 자체가 응답 지연의 하한을 만든다.
- 장기 memory가 주로 텍스트라 작은 물체, 정확한 색·수량, 미세 동작 같은 visual detail을 잃을 수 있다. future 질문에서 Gemini FIFO가 근소하게 앞선 결과도 이 위험과 맞닿아 있다.
- latency metric은 early answer에 벌점을 주지 않고 unanswered question을 latency 분모에서 제외한다. accuracy가 이를 일부 보완하지만, 성급한 오답과 미응답의 timing 품질을 한 숫자로 완전히 표현하지 못한다.
- 평균 영상당 491.2 API call, 2.26달러가 들며 proprietary Gemini backbone에 크게 의존한다. open model로 재현했을 때 planner 이득과 비용이 유지되는지는 별도 검증이 필요하다.

# 내가 이해한 핵심

PIVOT의 핵심은 더 큰 영상 cache가 아니라 **언제 무엇을 기억하고, 언제 답하지 않을 것인가**를 분리한 control plane이다. memory manager는 미래 질문을 모른 채 모두에게 쓸 수 있는 사건·인물 기록을 남기고, planner는 질문이 들어온 뒤 그 기록과 현재 관찰을 조합한다. `answer`와 `defer`를 같은 action space에 넣어 영상 QA를 정적 retrieval에서 evidence sufficiency 판단으로 확장했다는 점이 가장 중요하다.

# 다음에 연결해서 읽을 논문

- [StreamReady: Learning What to Answer and When in Long Streaming Videos](https://arxiv.org/abs/2603.08620): answer readiness 학습과 PIVOT의 planner 기반 defer를 비교할 수 있다.
- [OASIS: On-Demand Hierarchical Event Memory for Streaming Video Reasoning](https://arxiv.org/abs/2604.17052): 더 강한 event memory를 PIVOT의 agentic processor와 결합했을 때의 상보성을 논문 Table 3이 분석한다.
- [VideoAgent: Long-form Video Understanding with Large Language Model as Agent](https://arxiv.org/abs/2403.10517): 전체 영상을 미리 볼 수 있는 offline agent와 strict streaming agent의 가정 차이를 확인할 수 있다.
