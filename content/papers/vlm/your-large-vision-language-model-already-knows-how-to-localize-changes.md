---
title: "Your Large Vision-Language Model Already Knows How to Localize Changes"
date: 2026-12-20
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "ICLR 2027 확인 필요 (arXiv 저자 코멘트 기준, 공식 proceedings 미확인)"
authors: "Jae-Woo Kim, Hyeongbeom Kim, Ue-Hwan Kim"
paper: "https://arxiv.org/abs/2612.28977"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/your-large-vision-language-model-already-knows-how-to-localize-changes/change-localization-pipeline.svg"
---

# 한 줄 요약

동결된 LVLM의 전체 attention head 중 최대 0.7%만 골라 양방향 변화 신호를 추출하고 vision-encoder affinity와 SAM으로 정제하면, 별도 학습 없이 InternVL3-14B의 ChangeVPR F1을 기존 좌표 생성 방식보다 최대 48.2%p 높일 수 있다.

# 논문 정보

- 제목: Your Large Vision-Language Model Already Knows How to Localize Changes
- 저자: Jae-Woo Kim, Hyeongbeom Kim, Ue-Hwan Kim
- 발표: ICLR 2027 확인 필요. arXiv 저자 코멘트에는 ICLR 2027로 적혀 있으나 공식 proceedings는 2026-12-20 기준 확인하지 못함. arXiv:2612.28977v1 (2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.28977) · [HTML](https://arxiv.org/html/2612.28977) · [PDF](https://arxiv.org/pdf/2612.28977)
- 코드/프로젝트: 논문은 게재 시 코드·설정·지원 자료를 공개할 예정이라고만 명시했으며, 현재 공개 저장소 링크는 확인되지 않음
- 키워드: visual change localization, LVLM, attention head, training-free grounding, semantic-guided attention diffusion, SAM

# 핵심 아이디어

LVLM은 두 이미지의 차이를 문장으로는 잘 설명하지만 좌표를 직접 생성하게 하면 변화 영역을 거의 못 찾는다. 저자들은 이를 시각 지식의 부재가 아니라 **출력 인터페이스의 병목**으로 본다. 최종 prompt token이 두 이미지 patch를 보는 attention을 조사하자, 중·후반부의 소수 head에는 이미 변화 위치가 남아 있었다.

핵심은 이 head를 pixel label 없이 찾는 두 기준이다.

1. **Attention Sum Deviation:** 실제 변화쌍의 attention에서 photometric perturbation으로 만든 동일 장면 self-reference의 attention을 빼, 단순한 물체 saliency가 아니라 변화로 인해 증가한 반응을 찾는다.
2. **Attention Spatial Consistency:** 이미지 순서를 `(Ia, Ib)`와 `(Ib, Ia)`로 뒤집어도 동일한 물리 영역을 가리키는 head만 남긴다.

선택된 top-3 head의 희소한 map은 vision encoder의 semantic affinity로 확산하고, 평균 threshold를 넘는 seed와 충분히 겹치는 SAM/MedSAM proposal을 최종 mask로 선택한다. backbone은 처음부터 끝까지 동결된다.

# VLM 관점에서 중요한 이유

- **언어 출력 실패와 내부 표상 실패를 분리한다.** bounding-box text decoding이 0점에 가까워도 같은 모델 내부 attention에서는 쓸 수 있는 공간 신호가 나온다.
- **관계적 grounding을 별도로 다룬다.** 단일 이미지의 명사 grounding head가 아니라, 두 이미지 순서를 바꿔도 유지되는 change-specific head를 찾는다.
- **prompt가 detector의 의미를 정의한다.** 같은 파이프라인을 자연 장면, 산업 이상, 뇌 MRI에 적용하되 `[context]`가 의미 있는 변화와 무시할 pseudo-change를 구분한다.
- **훈련 없이 여러 backbone에 적용된다.** 2B–14B의 10개 LVLM에서 동일한 top-3 원칙을 쓰며, 별도 grounding data fine-tuning보다 내부 표상 회수가 더 강할 수 있음을 보인다.

# Method

두 이미지의 vision token과 prompt token을 연결한 frozen LVLM에서 마지막 prompt token의 query가 각 image patch key에 주는 attention을 `a_1st`, `a_2nd`로 추출한다. 실제 변화쌍과 photometric self-reference의 차이를 합산한 `ΔS`로 변화 반응 head를 순위화하고, 입력 순서를 뒤집은 두 map의 cosine similarity로 공간 일관성을 검사한다. VL-CMU-CD 1,000쌍에서 정한 top-3 head는 모든 평가 데이터에 고정해 사용한다.

추론에서는 선택 head의 양방향 deviation map을 보간·합산한다. Semantic-guided Attention Diffusion(SAD)은 frozen vision encoder의 patch affinity로 강한 seed를 의미적으로 가까운 이웃에 퍼뜨린다. 마지막으로 평균 threshold의 response map과 겹치는 SAM 또는 MedSAM proposal을 모아 pixel-level change mask를 만든다. 학습 흐름과 달리, 추론 시 head 재선택이나 gradient update는 없다.

# 핵심 그림

![두 이미지와 context prompt를 frozen LVLM에 입력해 self-reference deviation과 순서 일관성으로 top-3 head를 고르고, vision affinity 확산과 SAM으로 변화 마스크를 만드는 파이프라인](/papers/assets/vlm/your-large-vision-language-model-already-knows-how-to-localize-changes/change-localization-pipeline.svg)

> 논문 Figure 5와 Sections 4.1–4.4를 바탕으로 재구성한 training-free change-localization 파이프라인. 원문: [Figure 5 및 Section 4.4](https://arxiv.org/html/2612.28977#S4.SS4). 원문 라이선스가 CC BY-NC-ND 4.0이므로 원본 그림을 포함하지 않고 새 도식으로 재구성했다.

구조 그림을 고른 이유는 성능의 핵심이 새 backbone이 아니라 **숨은 변화 head를 찾고 희소한 신호를 mask로 변환하는 순서**에 있기 때문이다. 오프라인 head 탐색은 변화쌍·self-reference·역순쌍을 함께 써서 `반응성 → 순서 불변성`을 검사한다. 실제 추론은 이미지쌍과 context prompt → 고정된 top-3 head map → SAD → SAM/MedSAM mask로 흐른다. 기존 방식이 LVLM에게 좌표 문자열을 생성시켰다면, 이 방법은 내부 attention을 직접 읽어 언어 디코딩 병목을 우회한다.

# Experiments / Results

## 주요 실험 결과

원문 Table 1은 동일 frozen backbone에 대해 `bounding box 생성 → SAM`인 기존 LVLM 방식과 제안한 내부-attention 방식의 F1-score(%, ↑)를 비교한다. 아래는 대표적으로 성능이 가장 강한 InternVL3-14B와, 제안법이 좌표 출력 붕괴를 가장 크게 회복한 LLaVA-OneVision-7B 결과다. 평가 조건이 같은 행에서만 %p 차이를 계산했다.

| Frozen backbone / 방식       | SF-XL F1 (%, ↑) | St Lucia F1 (%, ↑) | Nordland F1 (%, ↑) | 같은 backbone 대비 차이 | 출처    |
| ---------------------------- | --------------: | -----------------: | -----------------: | ----------------------- | ------- |
| InternVL3-14B, bbox→SAM      |            24.3 |               23.5 |                1.4 | —                       | Table 1 |
| InternVL3-14B, 제안법        |            69.7 |               71.7 |               48.4 | +45.4 / +48.2 / +47.0%p | Table 1 |
| LLaVA-OneVision-7B, bbox→SAM |             1.0 |                0.4 |                0.5 | —                       | Table 1 |
| LLaVA-OneVision-7B, 제안법   |            63.5 |               65.9 |               43.2 | +62.5 / +65.5 / +42.7%p | Table 1 |

InternVL3-14B는 전용 localization-only 방법 GeSCF의 67.6/64.6/50.1과 비교해 SF-XL에서 **+2.1%p**, St Lucia에서 **+7.1%p** 높고 Nordland에서는 **-1.7%p** 낮다. 즉 모든 split에서 우월하다는 결론은 아니지만, training-free LVLM 내부 신호가 전용 방법과 비슷한 수준에 도달한다.

도메인 이동 결과(Table 2)도 중요하다. InternVL3-14B의 기존 bbox 방식은 MVTecAD/Brain AD에서 13.5/20.7이지만 제안법은 40.8/78.3으로 **+27.3/+57.6%p** 오른다. 단순히 자연 장면 benchmark에 맞춘 head가 아니라 prompt context와 vision affinity가 산업·의료 이상에도 작동했다는 근거다.

Table 3–5의 ablation은 어느 단계가 필요한지 보여준다.

| 설정 (10개 LVLM·5개 dataset 평균) | F1-score (%, ↑) | 기본 대비 해석      | 출처    |
| --------------------------------- | --------------: | ------------------- | ------- |
| Random head, fixed                |            27.2 | —                   | Table 3 |
| Deviation 기준만, fixed           |            50.6 | +23.4%p             | Table 3 |
| 두 기준, sample-adaptive          |            43.8 | random 대비 +16.6%p | Table 3 |
| 두 기준, dataset-fixed top-3      |            52.6 | random 대비 +25.4%p | Table 3 |
| InternVL3-14B raw seed            |       24.8 평균 | SAD/SAM 전          | Table 5 |
| + SAD & SAM                       |       61.8 평균 | raw 대비 +37.0%p    | Table 5 |

top-k는 1/2/3/4/5에서 50.3/51.4/52.6/52.3/52.2로, 세 head에서 포화한다(Table 4). 논문이 말하는 `≤0.7%`는 바로 이 top-3 설정이다. context-aware prompt도 generic prompt보다 다섯 dataset에서 각각 +36.7/+28.4/+41.1/+21.9/+53.5%p 높아(Table 6), spatial seed만큼 “무엇을 변화로 볼지”를 정의하는 언어 조건이 중요하다.

# Limitations / Discussion

- head 선택에는 명시적인 paired images가 필요하다. 참조 영상이 없는 single-image anomaly detection이나 video stream에는 그대로 적용할 수 없다.
- 큰 viewpoint 변화에서 모든 change-localization 방법과 함께 성능이 떨어진다. self-reference subtraction이 조명·날씨 차이는 줄여도 기하 정렬 문제를 해결하지는 않는다.
- head는 VL-CMU-CD의 1,000쌍으로 고정 선택한다. pixel mask는 쓰지 않지만 dataset-level pair와 hyperparameter 탐색이 필요하므로 완전한 zero-data 방식은 아니다.
- SAD가 의미적으로 비슷하지만 변하지 않은 물체까지 신호를 퍼뜨릴 수 있고, SAM refinement도 MVTecAD 사례의 28.8%에서는 결과를 악화시켰다(Appendix Table 25).
- context prompt의 영향이 매우 크다. 잘못된 domain description은 모델의 world knowledge를 활용하기보다 변화 정의 자체를 왜곡할 수 있다.
- 저자들은 코드와 설정을 준비했다고 적었지만 현재 공개 URL은 없다. head index, prompt, SAM proposal threshold를 독립 재현하기 전에는 구현 재현성을 확정하기 어렵다.
- ICLR 2027 표시는 arXiv 저자 코멘트 기준이며 공식 proceedings 확인이 필요하다.

# 내가 이해한 핵심

이 논문의 가장 강한 메시지는 “말하지 못했다”를 “모른다”로 해석하지 말라는 것이다. 좌표 token 생성은 시각 관계 표상을 숫자 문자열로 바꾸는 별도 능력이며, 여기가 실패해도 내부 attention에는 위치 정보가 남을 수 있다. 특히 단일 이미지 saliency가 아니라 self-reference subtraction과 input reversal을 함께 쓴 덕분에, 단순히 눈에 띄는 물체 head를 change head로 오인하는 위험을 줄였다.

다만 공간 지식이 저절로 완전한 mask가 되는 것은 아니다. 성능은 top-3 head 자체보다 SAD와 SAM을 결합했을 때 크게 오른다. 따라서 정확한 해석은 “LVLM이 이미 segmentation을 한다”가 아니라, **LVLM이 가진 희소한 관계적 seed를 vision foundation model의 affinity와 proposal prior가 usable mask로 바꾼다**에 가깝다.

# 다음에 연결해서 읽을 논문

- [Looking Without Seeing: Visual Grounding Is Frozen at the Prompt in Vision-Language Models](/papers/vlm/looking-without-seeing-visual-grounding-frozen-at-prompt) — 생성 중 시각 정보가 갱신되는지와 prompt 시점 grounding을 causal tracing으로 분리한다.
- [Look Where It Counts: A Free, Label-Free Visual Evidence Signal for Fine-Grained Vision-Language Reasoning](/papers/vlm/look-where-it-counts-label-free-visual-evidence-for-fine-grained-vision-language-reasoning) — crop evidence gap을 이용해 VLM의 세밀한 시각 근거를 고르는 다른 training-free 접근이다.
- [Segment Anything](https://arxiv.org/abs/2304.02643) — 희소 seed를 최종 mask로 바꾸는 SAM proposal prior의 역할을 이해하는 기반 논문이다.
