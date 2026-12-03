---
title: "PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing"
date: 2026-12-03
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "document-understanding"
  - "OCR"
venue: "arXiv 2026 (venue 확인 필요)"
authors: "Cheng Cui, Zhichao Liu, Yubo Zhang, Mengjie Wang, Jiyu Zhuang, Yizhan Huang, Changda Zhou, Yannian Fu, Qunyi Xie, Xiaolong Ma, Hongbin Zhang, Yi Yang, Lei Jia"
paper: "https://arxiv.org/abs/2612.04209"
code: "https://github.com/PaddlePaddle/PaddleOCR"
project: "https://www.paddleocr.com"
thumbnail: "/papers/assets/vlm/paddleocr-vl-1-8-document-parsing/architecture.png"
---

# 한 줄 요약

PaddleOCR-VL-1.8은 문서 전체를 한 번에 생성하지 않고, 변형과 읽기 순서를 명시적으로 다루는 레이아웃 모델과 0.9B 영역 인식 VLM을 결합해 정확도·다국어 긴 꼬리·처리량을 함께 끌어올린 문서 파싱 시스템이다.

# 논문 정보

- 제목: PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing
- 저자: Cheng Cui, Zhichao Liu, Yubo Zhang, Mengjie Wang, Jiyu Zhuang, Yizhan Huang, Changda Zhou, Yannian Fu, Qunyi Xie, Xiaolong Ma, Hongbin Zhang, Yi Yang, Lei Jia
- 발표: arXiv:2612.04209v1, 2026-12-02 제출 (venue 확인 필요)
- 링크: [arXiv 초록](https://arxiv.org/abs/2612.04209), [HTML 원문](https://arxiv.org/html/2612.04209)
- 코드/프로젝트: [PaddleOCR 저장소](https://github.com/PaddlePaddle/PaddleOCR), [공식 웹사이트](https://www.paddleocr.com), [모델](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)
- 키워드: document understanding, OCR, document parsing, MLLM, reading order, geometric rectification, multilingual OCR

# 핵심 아이디어

이 논문의 핵심은 더 큰 범용 MLLM 하나로 페이지 전체를 읽게 하는 대신 오류가 생기는 지점을 역할별로 분리하는 것이다.

1. **PP-DocLayoutV4**가 한 번의 forward pass로 요소 종류, 사각형 경계, 읽기 순서를 예측한다. 이전 버전의 mask 기반 polygon 대신 네 꼭짓점을 직접 회귀해 인접 요소가 붙거나 배경이 복잡할 때 crop이 흔들리는 문제를 줄인다.
2. 별도 **deformation head**가 페이지의 90도 단위 방향, 잔여 회전, shear, perspective를 추정한다. 추정 신뢰도와 변형 크기가 임계값을 넘을 때만 보정해 불필요한 resampling을 피한다.
3. **D²RO(Dual-Relation Reading Order)**는 “바로 다음 요소”인 local successor와 페이지 전체의 global precedence를 따로 학습한 뒤 구조 decoder에서 합친다. 다단·다기사 문서에서 국소적인 연속성과 큰 블록 사이의 순서를 같은 관계 하나로 압축하지 않는다.
4. 잘린 영역은 유형별 prompt와 함께 **PaddleOCR-VL-1.8-0.9B**로 들어간다. NaViT식 동적 해상도 vision encoder, 2×2 token merge와 MLP projector, ERNIE-4.5-0.3B 언어 모델을 유지하되 3,874만 개 데이터 카탈로그에서 확장한 약 4,640만 학습 샘플로 가중치를 갱신한다.
5. 희귀 문자, 중국 소수민족 언어, 복잡한 표와 수식을 decontaminated mining, 합의 라벨링, 표적 합성, 오류 진단 반복으로 보강한다. 비동기 serving과 문서 단위 후처리는 여러 페이지의 제목 계층, 이어진 표와 문단까지 복원한다.

# VLM 관점에서 중요한 이유

- **문서 VLM의 병목을 언어 모델 크기만의 문제로 보지 않는다.** 좌표, 기하 변형, 읽기 순서 오류가 region recognition 이전에 전파된다는 점을 구조적으로 처리한다.
- **고해상도 페이지를 작은 의미 단위로 나누는 설계가 여전히 강력하다.** 0.9B recognizer가 범용 대형 모델보다 높은 end-to-end 점수를 낸 결과는, 문서 이해에서는 routing과 구조 복원이 모델 규모만큼 중요함을 보여준다.
- **긴 꼬리 다국어 성능이 데이터 루프와 연결된다.** 어떤 script·block type·화질·길이에서 hallucination, 누락, glyph 오류가 나는지 진단하고 다음 data round의 sampling으로 되돌리는 폐루프가 명확하다.
- **정확도와 시스템 처리량을 함께 보고한다.** 캐시를 끄고 동일한 A100 한 장에서 end-to-end 시간을 재어, 모델 정확도만 좋은 prototype이 아니라 실제 parser pipeline의 비용을 비교한다.

# Method

입력 페이지 (I)는 먼저 PP-DocLayoutV4의 HGNetV2 backbone과 AIFI+FPN/PAN hybrid encoder를 지난다. Transformer decoder의 shared element query (h_i)마다 category, quadrilateral, 두 종류의 읽기 순서 관계가 예측된다. 사각형은 중심과 네 꼭짓점 offset을 포함한 10차원 벡터로 표현하며, 학습 시 polygon clipping 대신 각 사각형을 2D Gaussian으로 근사한 differentiable overlap을 쓴다.

deformation head는 encoder feature에서 페이지 단위 회전·shear·perspective를 읽는다. 추론 시 quadrant confidence가 0.9보다 낮으면 보정하지 않고, 잔여 회전·shear·edge tilt 중 하나가 2도 이상일 때 homography로 각 영역을 resampling한다. 논문은 이 조건에서 최소 87%의 영역이 더 곧아졌다고 보고한다.

D²RO는 direct-successor 행렬 (P)와 global-precedence 행렬을 따로 만든다. 전자는 (o_j=o_i+1)인 한 단계 이동을, 후자는 멀리 떨어진 content path 사이의 앞뒤를 나타낸다. structural decoder가 두 신호를 reconciliate해 최종 순열 \(\pi\)를 만들고, 그 순서로 영역 crop을 VLM에 보낸다.

영역별 VLM은 text, table, formula 등 유형에 맞는 prompt로 결과를 생성한다. 표는 OTSL, 수식은 LaTeX로 출력하며, 인식 결과와 이미지 asset을 순서대로 Markdown 또는 JSON으로 조립한다. 여러 페이지에서는 lightweight tree model과 deterministic rule이 heading hierarchy, cross-page table, 끊긴 문단을 이어 붙인다.

# 핵심 그림

![촬영되거나 변형된 문서 페이지가 PP-DocLayoutV4의 요소 분류·사각형 검출·이중 관계 읽기 순서와 변형 보정을 거쳐, 영역별 PaddleOCR-VL-1.8-0.9B 인식 후 Markdown 또는 JSON으로 조립되는 전체 아키텍처](/papers/assets/vlm/paddleocr-vl-1-8-document-parsing/architecture.png)

> 그림 2. PaddleOCR-VL-1.8 전체 아키텍처. 출처: [논문 HTML Figure 2](https://arxiv.org/html/2612.04209#S2.F2), 저자 원본 이미지, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 입력 → 레이아웃·기하·순서 → 영역 인식 → 구조화 출력의 전체 흐름과 학습 시 deformation head를 나중에 분리 학습하는 지점까지 한 장에 있어 핵심 그림으로 골랐다.

그림의 왼쪽 입력 페이지는 중앙의 PP-DocLayoutV4로 들어가 요소 category와 quadrilateral crop 후보를 만든다. D²RO의 local successor와 global precedence가 최종 읽기 순서를 결정하고, deformation head는 필요할 때만 페이지 homography를 제공한다. 오른쪽의 0.9B VLM은 보정된 영역과 task prompt를 받아 text·table·formula를 생성하며, 시스템은 이를 \(\pi\) 순서대로 Markdown/JSON에 다시 배치한다. 이전 버전과 달라진 핵심은 recognizer 구조를 키운 것이 아니라 **mask 제거, 명시적 page geometry, 이중 관계 reading order**로 upstream 오류를 줄였다는 점이다.

학습 흐름은 두 단계다. 먼저 layout detection과 reading-order heads를 함께 학습한 뒤, 나머지를 freeze하고 synthetic deformation으로 deformation head를 학습한다. recognition VLM은 별도의 4,640만 샘플 mixture로 full-parameter SFT한다. 따라서 그림 아래쪽의 deformation branch와 오른쪽 recognition branch는 추론 때 연결되지만 같은 objective로 end-to-end 공동 학습된 단일 모델은 아니다.

# Experiments / Results

공개 문서 파싱 평가는 OmniDocBench v1.6, Real5-OmniDocBench, Wild-OmniDocBench, 17개 언어 MDPBench, CHAOS-Bench를 사용한다. 아래 첫 표는 논문 Table 1의 강한 전문 OCR 모델과 직전 버전을 같은 `v1.6_full` protocol에서 비교한 것이다. Overall은 text edit, formula CDM, table TEDS를 동일 비중으로 합성하며, reading order는 normalized edit distance라 낮을수록 좋다.

## 주요 실험 결과

| 모델 | OmniDocBench v1.6 Overall (점, ↑) | Text Edit (↓) | Formula CDM (점, ↑) | Table TEDS (점, ↑) | Reading-order Edit (↓) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OXR-1.0 (가장 높은 비교 전문 모델) | 97.03 | 0.0244 | 96.93 | 96.61 | 0.1216 |
| PaddleOCR-VL-1.6 | 96.33 | 0.0330 | 97.49 | 94.76 | 0.1270 |
| **PaddleOCR-VL-1.8** | **97.44** | 0.0258 | **98.35** | 96.56 | **0.1131** |

> 출처: 원 논문 Table 1, OmniDocBench v1.6 `v1.6_full` end-to-end protocol. OXR-1.0 행은 논문 저자들의 동일 protocol local evaluation이고, PaddleOCR-VL-1.6 행은 1.6 report에서 가져왔다. 서로 다른 출처 표식을 그대로 구분해야 한다.

PaddleOCR-VL-1.8은 가장 높은 비교 전문 모델 OXR-1.0보다 Overall이 **+0.41점** 높고, 직전 버전보다 **+1.11점** 높다. 직전 버전 대비 Table TEDS는 **+1.80점**, reading-order edit는 **0.0139 감소**한다. 다만 OXR-1.0은 text edit와 Table TEDS에서 각각 0.0014, 0.05만큼 더 좋으므로 모든 세부 지표를 지배하는 결과는 아니다.

| 모델 (동시성 160) | 동시성 단위 | 총 시간 (초, ↓) | 처리량 (page/s, ↑) |
| --- | --- | ---: | ---: |
| OvisOCR3 | page | 597.9 | 2.76 |
| GLM-OCR | region | 596.3 | 2.77 |
| DeepSeek-OCR 2 | page | 658.7 | 2.51 |
| **PaddleOCR-VL-1.8** | page | **380.3** | **4.34** |

> 출처: 원 논문 Table 8. OmniDocBench v1.6의 1,651개 pre-rendered page, 단일 NVIDIA A100 80GB, concurrency 160. image reading, request transfer, inference, post-processing, output을 포함하고 PDF rendering·service startup·warm-up은 제외하며 server-side cache는 껐다. GLM-OCR은 region-level concurrency라 page-level 모델과 단위가 다름을 표에 명시했다.

같은 page-level concurrency 모델 중 OvisOCR3 대비 처리량은 **1.57배**, 절대 차이는 **+1.58 page/s**다. 논문의 소수민족 8개 언어 CMLOCRBench에서도 1-CER 평균이 0.868로 가장 강한 비교 모델 Claude Opus 5.5의 0.703보다 **0.165(16.5%p)** 높다. 다중 페이지 후처리는 동일한 page output에서 단순 이어붙이기 79.02점, 이전 1.6 후처리 82.23점, 새 방식 87.80점(Table 9)을 기록한다.

# Limitations / Discussion

- 논문에는 독립된 Limitations 절이 없다. 아래 한계는 보고된 설정에서 직접 확인되는 범위를 정리한 것이다.
- page-level benchmark는 cross-page 후처리를 평가하지 않는다. MPDocBench 결과가 이를 보완하지만, 규칙·tree model이 다른 장르와 언어에서도 같은 일반성을 갖는지는 추가 검증이 필요하다.
- chart와 seal recognition은 기본적으로 꺼져 있고 해당 영역을 이미지로 유지한다. 따라서 “전체 문서 이해”라고 해도 모든 시각 요소를 텍스트 구조로 바꾸는 시스템은 아니다.
- rectification은 confidence와 2도 threshold에 의존한다. 잘못된 90도 회전이 큰 피해를 준다는 이유로 보수적으로 작동하므로, 낮은 신뢰도의 심한 변형은 그대로 recognizer에 전달될 수 있다.
- recognition data catalog는 3,874만 개, 확장 후 학습 샘플은 약 4,640만 개이며 64 GPU에서 3 epoch 학습한다. 0.9B 모델의 추론 효율과 별개로 재학습 비용과 데이터 구축 비용은 작지 않다.
- baseline 일부는 공식 leaderboard, 일부는 이전 report, 일부는 저자 local evaluation에서 왔다. 논문은 protocol을 맞췄지만 모든 시스템이 같은 code path와 backend를 쓰는 완전한 controlled comparison은 아니다.
- throughput은 단일 A100과 특정 vLLM/backend 최적화에서 측정했다. 다른 GPU, 작은 batch, interactive latency에서는 순위가 달라질 수 있다.

# 내가 이해한 핵심

이 논문에서 가장 중요한 메시지는 “문서 파싱용 VLM을 더 크게 만들기”가 아니라 **VLM이 잘 읽을 수 있는 단위와 순서를 먼저 만들어 주는 것**이다. 사각형 경계, page geometry, local/global reading relation이 인식 모델의 입력 분포를 정리하고, 0.9B recognizer는 자신이 잘하는 region transcription에 집중한다. 즉 성능 향상의 상당 부분이 decoder의 지식보다 upstream representation과 system scheduling에서 나온다.

또 하나의 포인트는 긴 꼬리를 모델 구조 하나로 해결하지 않았다는 것이다. 희귀 문자와 소수 script는 정답 glyph를 합성하고, 표와 수식은 구조 검증을 거치며, 개발 세트 오류를 다음 sampling round로 되돌린다. VLM 연구에서 흔히 뭉뚱그려지는 “data quality”를 실제 오류 유형과 coverage gap으로 operationalize한 사례다.

# 다음에 연결해서 읽을 논문

- [PaddleOCR-VL: Boosting Multilingual Document Parsing via a 0.9B Ultra-Compact Vision-Language Model](https://arxiv.org/abs/2510.14528) — 0.9B recognizer와 두 단계 parser의 출발점.
- [RT-DocLayout: Real-Time End-to-End Document Layout Analysis with Reading Order in the Wild](https://arxiv.org/abs/2606.23344) — PP-DocLayoutV3의 query-based detection과 기존 reading-order 설계를 비교하기 좋다.
- [OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations](https://arxiv.org/abs/2412.07626) — Overall score와 text·formula·table·reading-order 평가가 무엇을 측정하는지 확인할 수 있다.
- [MinerU2.5: A Decoupled Vision-Language Model for Efficient High-Resolution Document Parsing](https://arxiv.org/abs/2509.22186) — coarse-to-fine two-stage 문서 VLM의 다른 설계와 데이터 scaling을 비교할 수 있다.
