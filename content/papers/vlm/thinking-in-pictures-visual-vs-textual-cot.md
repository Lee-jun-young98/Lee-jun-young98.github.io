---
title: "Thinking in Pictures: A Diagnostic Study of Visual vs. Textual Chain-of-Thought Reasoning in Vision-Language Models"
date: 2026-11-29
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ALVR 2026 (ACL Workshop)"
authors: "Ben Jenkins"
paper: "https://aclanthology.org/2026.alvr-main.1/"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/thinking-in-pictures-visual-vs-textual-cot/figure-3-cot-paradigms.png"
---

# 한 줄 요약

단순한 2D 시각 추론에서는 언어로만 풀이할 때 공간 상태가 무너질 수 있으며, 코드를 실행해 그린 결과를 VLM이 다시 보는 Visual CoT는 공간 변환 정확도를 Textual CoT보다 41.6%p 높이고 과제별 modality routing은 Visual CoT 고정보다 4.2%p 더 높였다.

# 논문 정보

- 제목: Thinking in Pictures: A Diagnostic Study of Visual vs. Textual Chain-of-Thought Reasoning in Vision-Language Models
- 저자: Ben Jenkins (Florida Atlantic University)
- 발표: Proceedings of the 4th Workshop on Advances in Language and Vision Research (ALVR), ACL Workshop, 2026-07-03, pp. 1–12
- 링크: [ACL Anthology](https://aclanthology.org/2026.alvr-main.1/), [공식 PDF](https://aclanthology.org/2026.alvr-main.1.pdf), [DOI](https://doi.org/10.18653/v1/2026.alvr-main.1)
- 코드/프로젝트: 공식 논문과 ACL Anthology 메타데이터에서 공개 링크를 확인하지 못했다.
- 키워드: visual chain-of-thought, multimodal reasoning, VLM, visual scratchpad, modality routing, spatial reasoning
- 상태 메모: ACL Anthology 사이트는 2026-11-27에 이 공식 항목을 공개 색인했다. 웹 초록의 일부 수치와 PDF가 다르며, Anthology가 PDF를 권위본으로 명시하므로 아래 수치와 구성은 PDF를 기준으로 했다.

# 핵심 아이디어

이 논문은 “VLM이 단계적으로 생각하게 만들면 항상 좋아지는가?”를 reasoning modality의 문제로 쪼갠다. 1,200개 문항으로 구성한 **VisCoT-Diag**에서 공간 관계(SR), 공간 변환(ST), 다중 객체 추적(MOT), 조합적 계수(CC), 기하 추론(GR)을 분리하고, 같은 모델에 다섯 가지 추론 방식을 적용한다.

핵심 비교는 `V-CoT-NF`와 `V-CoT`다. 둘 다 Python drawing code를 생성하고 실행하지만, 전자는 렌더링 결과를 모델에 돌려주지 않고 후자는 결과 이미지를 다시 visual encoder에 넣는다. 따라서 “코드를 쓰면서 생긴 명시적 구조화”와 “그려진 상태를 실제로 다시 본 효과”를 분리할 수 있다.

결과는 과제에 따라 다르다. Textual CoT는 계수·기하처럼 기호 분해가 중요한 과제에는 도움이 되지만, 연속된 공간 상태를 언어로 유지해야 하는 ST와 MOT에서는 직접 답변보다 나빠진다. 반대로 V-CoT는 렌더링된 이미지를 외부 visuospatial memory로 사용해 공간 상태 붕괴를 줄인다.

# VLM 관점에서 중요한 이유

VLM reasoning 연구는 흔히 더 긴 rationale이나 더 정교한 prompt를 성능 향상 수단으로 본다. 이 논문은 **추론 길이보다 중간 상태의 표현 형식이 먼저일 수 있다**는 통제된 증거를 준다. 공간 상태를 자연어 토큰으로 직렬화하면 모델이 그럴듯하지만 틀린 변환을 누적할 수 있고, image feedback은 그 상태를 다시 시각적으로 검증하게 한다.

또한 V-CoT의 이득을 단순한 Python 계산 위임으로 설명하지 못하게 하는 ablation이 중요하다. 공간 변환에서 code-only는 T-CoT 대비 전체 V-CoT 이득의 약 36%만 회복한다. 나머지는 렌더를 다시 인코딩해 보는 과정에서 나온다. 이는 multimodal agent가 도구 결과를 텍스트 요약으로만 받는 것과 실제 시각 observation으로 받는 것이 기능적으로 다를 수 있음을 시사한다.

# Method

입력 이미지와 질문은 다섯 경로 중 하나로 처리된다. Direct는 한 번에 답하고, T-CoT는 자유 형식 텍스트 reasoning을, ST-CoT는 `SUMMARY → OBSERVATION → REASONING → ANSWER` 템플릿을 쓴다. V-CoT-NF와 V-CoT는 같은 drawing code를 생성하지만, 오직 V-CoT만 렌더링된 이미지를 다시 관찰하며 최대 5회 `Act → Observe`를 반복한다.

# 핵심 그림

![Direct, Textual CoT, Structured Textual CoT, code-only Visual CoT, rendered-feedback Visual CoT의 입력·추론·출력 흐름 비교](/papers/assets/vlm/thinking-in-pictures-visual-vs-textual-cot/figure-3-cot-paradigms.png)

> 그림 3. 논문이 비교한 다섯 추론 파이프라인. 출처: [공식 PDF Figure 3](https://aclanthology.org/2026.alvr-main.1.pdf), p.4에서 원본 크롭. ACL Anthology의 2016년 이후 자료에 적용되는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)에 따라 사용했다.

이 논문의 새로움은 새 backbone보다 **중간 시각 상태를 모델에 되돌리는 시스템 흐름**에 있으므로, benchmark 구성 그림보다 Figure 3의 방법 파이프라인을 핵심 그림으로 골랐다. 입력은 동일한 `image + question`이고, 핵심 분기점은 중간 상태를 자연어로만 유지하는지, drawing code를 만들지만 렌더를 숨기는지, 렌더를 다시 visual encoder로 읽는지다.

V-CoT의 학습 과정은 없다. 추론 시 모델이 도형·선·화살표·텍스트와 affine transformation을 포함한 annotation code를 생성하고, 외부 Python 실행기가 이미지를 렌더링한다. 모델은 새 이미지를 다시 인코딩해 다음 행동이나 최종 답을 고른다. 반면 V-CoT-NF는 같은 실행을 하되 결과를 보지 못하므로, 두 경로의 차이가 visual feedback의 기여를 나타낸다.

Adaptive routing은 별도 DistilBERT classifier가 질문만 보고 T-CoT와 V-CoT 중 하나를 고른다. routing accuracy는 84.7%였고, 모든 문항에 비싼 V-CoT를 적용하는 것보다 평균 정확도가 높았다. 즉 최종 시스템은 `질문 분류 → modality 선택 → 선택된 reasoning loop → 답변`의 구조다.

# Experiments / Results

실험은 GPT-5, Claude Opus 4.6, Gemini 2.5 Pro, Qwen3-VL-72B에 temperature 0을 적용하고 exact-match accuracy를 측정한다. GR의 자유 형식 숫자는 ±1% 오차를 허용한다. 아래 표는 공식 PDF Table 1의 네 모델 평균이며, 같은 VisCoT-Diag 설정 안에서만 비교한다.

## 주요 실험 결과

| VisCoT-Diag 범주 / 정확도 (%, ↑) | Direct | T-CoT | ST-CoT | V-CoT-NF | V-CoT | 핵심 차이 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Spatial Relation | 66.1 | 70.4 | 72.0 | 69.0 | **78.2** | V-CoT vs Direct **+12.1%p** |
| Spatial Transformation | 51.7 | 35.2 | 38.1 | 50.3 | **76.8** | V-CoT vs T-CoT **+41.6%p** |
| Multi-Object Tracking | 59.0 | 46.3 | 50.3 | 53.6 | **73.0** | V-CoT vs T-CoT **+26.7%p** |
| Compositional Counting | 55.9 | 72.7 | **74.7** | 68.8 | 68.4 | ST-CoT vs V-CoT **+6.3%p** |
| Geometric Reasoning | 48.0 | 61.8 | 63.8 | 64.0 | **73.4** | V-CoT vs Direct **+25.4%p** |
| 평균 | 56.1 | 57.3 | 59.8 | 61.1 | **74.0** | V-CoT vs T-CoT **+16.7%p** |

출처: 공식 PDF Table 1. 표의 표시값으로 직접 계산한 차이다. 논문은 반올림 전 평균에 근거해 V-CoT의 Direct 대비 평균 차이를 +17.8%p로 보고하지만, 표시 셀 `74.0 - 56.1`은 +17.9%p다.

가장 중요한 비교는 Spatial Transformation이다. code-only인 V-CoT-NF는 50.3%로 Direct 51.7%에 거의 돌아오지만, 렌더를 실제로 다시 본 V-CoT는 76.8%다. 즉 동일한 code execution에서도 visual feedback이 **+26.5%p**를 추가한다. T-CoT 대비 전체 V-CoT 상승분 41.6%p 가운데 code-only가 회복한 값은 15.1%p로 약 36%다.

난도가 높아질수록 격차는 더 커진다. 공식 PDF Table 2에서 ST-Hard는 T-CoT 17.7%, V-CoT-NF 33.2%, V-CoT 73.0%로, V-CoT가 T-CoT보다 **55.3%p** 높다. 반대로 CC-Easy에서는 T-CoT 84.9%, V-CoT 72.8%로 text reasoning이 **12.1%p** 높다. 모든 과제에 한 modality를 고정하면 안 된다는 결론이다.

Adaptive routing은 78.2%로 V-CoT-everywhere 74.0%보다 **4.2%p**, T-CoT-everywhere 57.3%보다 **20.9%p** 높다. 동시에 V-CoT는 T-CoT보다 3.2배 많은 token과 turn마다 추가 image-encoder pass가 필요하므로, routing은 정확도뿐 아니라 비용 면에서도 합리적이다.

# Limitations / Discussion

- VisCoT-Diag는 2D 도형, grid world, CLEVR-style scene 중심이다. 실제 사진의 occlusion·조명·모호성이나 전문 지식이 필요한 문제로 바로 일반화할 수 없다.
- 영어 prompt와 synthetic/semi-synthetic 이미지에 한정된다. 공간 참조 체계가 다른 언어에서 같은 modality gap이 유지되는지 검증되지 않았다.
- V-CoT 성능은 모델의 code generation 품질에 의존한다. oracle annotation 실험이 없어 순수한 visual feedback 효과의 상한은 알 수 없다.
- 여기서 “그림으로 생각한다”는 내부 latent visual reasoning이 아니라, 외부 PNG buffer를 visual encoder로 다시 읽는 agentic loop다.
- 네 모델 중 세 모델은 폐쇄형이며, API/버전 변화에 따른 재현성 문제가 있다. 공개 코드와 benchmark release 링크도 공식 자료에서 확인되지 않았다.
- ACL 웹 초록은 73.1%/68.9% 등 PDF의 78.2%/74.0%와 다른 수치를 표시한다. 이 리뷰는 Anthology 지침에 따라 PDF를 권위본으로 사용했지만, 메타데이터 수정 여부를 추적할 필요가 있다.

# 내가 이해한 핵심

이 논문의 핵심은 “visual CoT가 좋다”보다 **reasoning state를 어떤 modality로 외부화하고 다시 읽게 할 것인가**다. 언어는 규칙과 산술을 분해하기 좋지만, 여러 객체의 위치·방향을 누적해서 보존하는 메모리로는 쉽게 손실된다. 그림은 그 반대의 장점을 가진다.

따라서 좋은 multimodal reasoning system은 하나의 고정된 CoT 형식보다 질문의 상태 표현 요구를 먼저 판단해야 한다. 공간 상태가 핵심이면 `draw → render → re-encode`, 기호 분해가 핵심이면 text chain을 쓰고, 혼합 과제에서는 두 표현을 오가는 것이 자연스럽다.

# 다음에 연결해서 읽을 논문

- [Visual Sketchpad: Sketching as a Visual Chain of Thought for Multimodal Language Models](https://arxiv.org/abs/2406.09403): 이 논문의 V-CoT agent loop가 직접 따르는 선행 방법이다.
- [Visualization-of-Thought Elicits Spatial Reasoning in Large Language Models](https://arxiv.org/abs/2404.03622): 외부 이미지 대신 ASCII visualization을 쓰는 접근과 modality 차이를 비교할 수 있다.
- [MMMU-Pro: A More Robust Multi-discipline Multimodal Understanding and Reasoning Benchmark](https://arxiv.org/abs/2409.02813): 통제된 synthetic 과제에서 관찰한 결론이 복잡한 실제형 문제에서도 유지되는지 연결해 볼 수 있다.
- [How VLMs Plan What's Next](/papers/vlm/how-vlms-plan-whats-next): VLM 내부의 선택·시선 이동 메커니즘과 외부 scratchpad routing을 함께 읽기 좋다.
