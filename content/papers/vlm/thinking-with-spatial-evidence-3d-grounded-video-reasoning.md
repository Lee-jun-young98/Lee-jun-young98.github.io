---
title: "Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding"
date: 2026-12-13
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "video-language-model"
  - "spatial-reasoning"
  - "visual-grounding"
venue: "확인 필요 (arXiv preprint)"
authors: "Deheng Zhang et al."
paper: "https://arxiv.org/abs/2612.17323"
code: ""
project: "https://insait-institute.github.io/EvidenceThinker/"
thumbnail: "/papers/assets/vlm/thinking-with-spatial-evidence-3d-grounded-video-reasoning/figure-2-method-overview.png"
---

# 한 줄 요약

비디오와 질문에서 관련 물체의 프레임별 3D box를 먼저 예측·융합하고 그 box 위에서 계산하도록 VLM을 감독해, 같은 Qwen3.5-9B의 직접 답변 학습보다 ReVSI를 13.1%p 높이고 데이터셋 간 성능 하락을 -12.6%p에서 +0.6%p로 줄인다.

# 논문 정보

- 제목: Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding
- 저자: Deheng Zhang, Letian Shi, Sayan Deb Sarkar, Runyi Yang, Yuqian Fu, Lei Sun, Kanzhi Wu, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel
- 소속: INSAIT, Stanford University, vivo Mobile Communication, KAUST
- 발표: **확인 필요**; arXiv:2612.17323v1, 2026-12-10 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.17323), [공식 HTML](https://arxiv.org/html/2612.17323), [공식 PDF](https://arxiv.org/pdf/2612.17323)
- 코드/프로젝트: [공식 프로젝트](https://insait-institute.github.io/EvidenceThinker/); 코드와 체크포인트는 공개 예정
- 라이선스: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- 키워드: video spatial reasoning, task-driven 3D evidence, visual grounding, multi-view consistency, chain-of-thought

# 핵심 아이디어

최종 답만 감독한 video VLM은 질문 형식, 물체 범주, 답 빈도 같은 데이터셋 편향으로도 정답을 맞힐 수 있다. 이 논문은 “무엇을 보았는가”와 “그 증거로 어떻게 계산했는가”를 분리해 둘 다 감독한다.

첫 단계 VLM은 비디오와 질문을 받아 답에 필요한 물체만 instance ID, frame index, 중심·크기·회전으로 직렬화한 oriented 3D box로 출력한다. VGGT가 추정한 camera pose로 box들을 첫 프레임 좌표계에 맞추고 같은 instance를 median fusion한다. 둘째 단계 VLM은 원 비디오, 질문, 융합된 box를 함께 읽고 deterministic rule executor가 만든 거리·변위·방향 계산 trace와 최종 답을 생성한다.

핵심은 범용 3D reconstruction을 잘하는 것보다 **질문에 충분한 증거를 빠짐없이, 중복 없이 회수하는 것**이다. 실제로 더 높은 mIoU를 가진 open-vocabulary detector pipeline은 중복 instance 때문에 rule-executor 정확도가 51.1%에 그쳤지만, 제안 모델 box는 74.3%를 기록했다.

# VLM 관점에서 중요한 이유

이 방법은 visual grounding을 설명용 부가 출력이 아니라 답변 계산의 입력 인터페이스로 만든다. box를 추론 시 제거하면 role-specific 모델의 ReVSI가 67.4%에서 48.6%로 18.8%p 떨어지고, 질문 물체가 보이는 frame만 제거하면 33점 넘게 하락한다. 즉 성능 향상이 language prior가 아니라 실제 시각 근거에 의존한다는 intervention 증거가 있다.

또한 latent geometry feature를 VLM에 주입하거나 point cloud를 직접 입력하지 않는다. RGB video에서 VLM이 텍스트 형식의 box를 예측하고, 외부 pose는 좌표 정렬에만 쓴다. 이 명시적 병목은 grounding 오류와 reasoning 오류를 따로 측정하게 해 주며, 어떤 모듈이 실패했는지 진단하기 쉽다.

# Method

1. 64개 frame을 표본화하고, Stage 1은 그중 32개와 질문을 받아 task-driven instance의 `ID, frame, center, size, orientation`을 텍스트로 예측한다.
2. Structured-output cross-entropy에 multi-view reprojection loss를 더한다. 같은 instance box의 8개 corner를 VGGT pose로 다른 view에 옮겼을 때 2D envelope가 일치하도록 orientation을 학습한다.
3. 추론 시 camera-local box를 첫 sampled frame 좌표계로 변환하고, 같은 ID의 관측을 median으로 융합해 물체당 box 하나를 남긴다.
4. Stage 2는 video, 질문, fused box를 입력으로 받는다. 학습 때는 ground-truth box와 rule executor가 만든 계산 trace를 사용하고, 추론 때는 Stage 1의 predicted box를 사용한다.
5. 두 stage는 하나의 모델을 이어 학습하는 shared 설정과 독립적으로 학습하는 role-specific 설정을 비교한다. 후자가 ReVSI 67.4%로 가장 높다.

Stage 1의 목적함수는 다음과 같다.

$$
\mathcal{L}_{\text{stage1}}=\mathcal{L}_{\text{CE}}+\lambda_{\text{reproj}}\mathcal{L}_{\text{reproj}},\qquad \lambda_{\text{reproj}}=0.05.
$$

여기서 reprojection 항은 동일 instance의 서로 다른 view box를 camera pose로 변환한 뒤 projected envelope의 $L_1$ 차이를 줄인다. Stage 2는 rule executor가 box에서 계산한 chain과 answer 전체에 next-token cross-entropy를 적용한다.

# 핵심 그림

![Stage 1이 질문 관련 물체의 프레임별 oriented 3D box를 학습하고 VGGT pose로 융합한 뒤 Stage 2가 box 기반 계산 trace와 답을 생성하는 두 단계 구조](/papers/assets/vlm/thinking-with-spatial-evidence-3d-grounded-video-reasoning/figure-2-method-overview.png)

> 그림 2. Evidence grounding 학습, evidence-conditioned answering 학습, 실제 두 단계 추론을 한 장에 나타낸 원 논문의 method overview. 출처: [공식 논문 Figure 2](https://arxiv.org/html/2612.17323), 저자 제공 원본. 라이선스: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

정성 예시보다 이 구조도를 고른 이유는 논문의 기여가 **box를 먼저 만들고 그 위에서 답을 계산하는 학습·추론 분해**에 있기 때문이다. 입력 video와 질문은 Stage 1 VLM과 VGGT로 갈라지고, 전자는 frame-local box를, 후자는 camera pose를 낸다. Evidence fusion이 같은 ID의 box를 frame 0에 정렬해 하나로 만든 뒤 Stage 2가 video·질문·box를 함께 읽어 계산과 답을 출력한다. 학습에서는 Stage 1의 재투영 손실과 Stage 2의 rule-generated trace가 서로 다른 역할을 맡고, 추론에서는 predicted box가 두 stage를 연결한다.

# Experiments / Results

주 평가는 64-frame ReVSI의 6,616개 질문으로, object count·absolute distance·object size·room size에는 mean relative accuracy(MRA), relative distance·relative direction·route planning에는 accuracy를 쓰고 일곱 task 평균을 전체 점수로 보고한다. 학습은 Qwen3.5-9B backbone, frozen vision encoder, Stage 1 grounding 6,882개, Stage 2 text-box CoT 10,695개와 box-free video QA 6,463개를 사용한다.

Role-specific 모델은 ReVSI 67.4%로 같은 backbone의 direct-answer fine-tuning 54.3%보다 **13.1%p** 높다. 강한 일반 모델 Gemini 3 Pro의 60.9%보다 **6.5%p**, explicit GT depth·pose를 쓰는 OneCanvas-8B의 59.1%보다 **8.3%p** 높다. 반면 VSI-Bench와 ReVSI의 task 구성은 완전히 같지 않으므로 `ΔVSI`는 순수한 domain shift 수치가 아니라 편향 분석과 함께 읽어야 한다.

## 주요 실험 결과

Table 1에서 64-frame protocol의 핵심 비교와 같은 role-specific 모델의 ablation만 옮겼다. 점수 단위는 `%`이며 높을수록 좋고, 괄호 차이는 full role-specific 모델의 ReVSI 67.4%를 기준으로 계산했다.

| 방법 | 기하 입력 | ReVSI 평균 | VSI-Bench 평균 | ΔVSI (ReVSI−VSI) | Full 대비 ReVSI |
| --- | --- | ---: | ---: | ---: | ---: |
| Direct-answer fine-tuning (같은 backbone) | 없음 | 54.3 | 66.9 | -12.6 | -13.1%p |
| Gemini 3 Pro | 없음 | 60.9 | 60.5 | +0.4 | -6.5%p |
| OneCanvas-8B | GT depth, GT pose | 59.1 | 70.0 | -10.9 | -8.3%p |
| Ours (Role-Specific) | VGGT pose | **67.4** | 66.8 | **+0.6** | 기준 |
| └ w/o reprojection loss | VGGT pose | 61.5 | 64.3 | -2.8 | -5.9%p |
| └ w/o Stage 2 CoT | VGGT pose | 64.2 | 66.2 | -2.0 | -3.2%p |
| └ Stage 2 inference w/o evidence | 없음 | 48.6 | 63.2 | -14.6 | -18.8%p |

출처: [공식 논문 Table 1](https://arxiv.org/html/2612.17323). Direct-answer와 ablation은 같은 backbone·학습 계열의 통제 비교다. Gemini 3 Pro와 OneCanvas는 각각 frame sampling과 GT geometry 조건이 달라 절대 성능 참고용으로만 제시하며, 같은 행의 공정한 controlled ablation으로 해석하지 않는다.

Table 2의 evidence 품질도 중요한 진단을 준다. Role-specific box는 instance F1 90.3%, multi-object retrieval 40.3%, rule-executor accuracy 74.3%다. Open-vocabulary detector+SAM2+VGGT는 mIoU가 16.7%로 더 높지만 rule accuracy는 51.1%여서 **23.2%p** 낮다. 정확한 box overlap만큼 필요한 instance 집합의 완전성과 중복 제거가 중요하다는 뜻이다.

# Limitations / Discussion

- Box evidence는 object counting, absolute distance, object size, relative distance, relative direction의 다섯 계열만 지원한다. Room size와 route planning은 video-only 경로로 fallback하며, 제안 모델은 이 두 task에서 강한 baseline보다 낮다.
- Box fusion은 외부 VGGT camera pose 추정에 의존한다. pose가 흔들리는 동적 장면, 저조도, motion blur에서는 grounding과 fusion 오류가 함께 커질 수 있다.
- Grounding과 answering을 두 번 실행하므로 direct-answer model보다 latency와 계산량이 늘어난다. 논문은 정확한 end-to-end latency나 FLOPs 비교를 보고하지 않는다.
- Stage 2 학습은 ground-truth box, 평가에는 predicted box를 사용해 train–test evidence gap이 있다. GT box rule-executor 상한 94.8%와 predicted box 74.3% 사이의 20.5%p가 남은 grounding 병목을 보여준다.
- ReVSI와 VSI-Bench는 task 구성과 평가 데이터가 달라 `ΔVSI`만으로 일반화 전체를 단정할 수 없다. 저자도 answer-prior·question-form intervention과 함께 해석한다.
- 코드와 checkpoint는 현재 프로젝트 페이지에서 “Coming soon”이다. 수치 재현은 공개 이후 다시 확인해야 한다.

# 내가 이해한 핵심

이 논문의 가장 좋은 설계는 3D를 “풍부한 latent feature”가 아니라 **검사 가능한 최소 계산 상태**로 쓴다는 점이다. 질문이 묻는 instance만 box로 만들고, 같은 좌표계에 놓은 다음 거리와 방향을 계산한다. 최종 답이 틀렸을 때도 box가 빠졌는지, fusion이 어긋났는지, 계산이 틀렸는지 구분할 수 있다.

실험은 geometric precision 하나만 최적화하면 충분하지 않다고 말한다. detector pipeline이 더 높은 mIoU를 얻고도 중복·누락 때문에 답 계산에는 약했다. VLM grounding에서 좋은 evidence는 “원 물체와 얼마나 겹치는가”뿐 아니라 “질문을 풀 instance 집합을 정확히 구성하는가”로 평가해야 한다.

# 다음에 연결해서 읽을 논문

- [ReVSI: Rebuilding Visual Spatial Intelligence Evaluation for Accurate Assessment of VLM 3D Reasoning](https://arxiv.org/abs/2604.24300): 이 논문의 주 평가셋이 어떤 annotation과 answer bias를 수정했는지 확인한다.
- [VG-LLM: How to Enable Multimodal LLMs to See and Ground in 3D?](https://arxiv.org/abs/2405.12989): frame-local 3D box serialization과 VGGT 기반 geometry 입력의 출발점을 비교한다.
- [SpatialReasoner: Towards Explicit and Generalizable 3D Spatial Reasoning](https://arxiv.org/abs/2504.20024): perception·computation·reasoning을 분해하는 다른 explicit-geometry 접근과 연결한다.
- [Reasoning in Space via Grounding in the World](https://arxiv.org/abs/2510.13800): GS-Reasoner의 point-cloud grounding 방식과 RGB-only evidence interface를 대비한다.
