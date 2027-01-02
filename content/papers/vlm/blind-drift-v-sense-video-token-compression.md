---
title: "Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing"
date: 2027-01-02
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요"
authors: "Kanghee Lee, JaeHyeong Bae, Seungmin Park, Seungjin Jung, Jongwon Choi"
paper: "https://arxiv.org/abs/2612.50011"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/blind-drift-v-sense-video-token-compression/v-sense.svg"
---

# 한 줄 요약

영상 토큰을 압축하면 전체 정답률이 비슷해도 모델의 응답이 영상 없는 예측에 가까워질 수 있다. V-Sense는 전체 입력에서 모델의 응답에 민감한 토큰 순위를 학습해 이런 변화를 줄인다.

# 논문 정보

- **제목** · Blind Drift: Visual Token Compression Pushes Video-LLMs Toward Answering Without Seeing
- **저자** · Kanghee Lee, JaeHyeong Bae, Seungmin Park, Seungjin Jung, Jongwon Choi
- **발표** · arXiv v1, 2026-12-31 제출. 학회 발표 여부는 확인 필요.
- **링크** · [arXiv](https://arxiv.org/abs/2612.50011), [PDF](https://arxiv.org/pdf/2612.50011)
- **코드/프로젝트** · arXiv v1 본문에서 공식 링크 확인되지 않음.
- **키워드** · video QA, visual token compression, visual grounding, gradient distillation

# 핵심 아이디어

같은 모델에 전체 영상(Full), 질문 텍스트만(Blind), 압축 영상(Compressed)을 각각 입력한다. Full과 Blind의 응답이 갈리는 문항에서 압축 응답이 Blind 쪽으로 바뀌면 시각 입력의 영향이 약해졌다는 신호다. 영상 덕분에 맞히던 문항과 영상 없이 맞히던 문항의 변화가 상쇄되면 전체 정확도만으로는 이 현상을 포착하기 어렵다. 저자들은 응답과 중간 표현이 함께 텍스트 전용 조건에 가까워지는 현상을 **Blind Drift**라고 부른다.

# VLM 관점에서 중요한 이유

동일한 토큰 예산이라도 장면의 대표성을 기준으로 토큰을 고르는 방식과 현재 질문의 응답에 민감한 토큰을 고르는 방식은 남기는 정보가 다르다. 예를 들어 장면 대부분이 정적이어도 질문에 필요한 물체 상태 변화가 잠깐 나타날 수 있다. 압축기를 비교할 때 전체 정확도와 함께 영상 유무에 따른 응답 변화를 측정하면 이런 손실을 드러낼 수 있다.

# Method

V-Sense는 시각 인코더가 만든 영상 토큰과 질문을 함께 읽고, 고정된 Video-LLM 디코더 앞에서 시간 구간별로 남길 토큰을 정한다. Figure 5의 학습과 추론 흐름을 아래에 정리했다.

# 핵심 그림

![학습 시 Full 모델에서 토큰 민감도를 추출해 선택기에 증류하고, 추론 시 질문과 영상 토큰에서 구간별 상위 토큰을 골라 고정된 Video-LLM에 전달하는 흐름](/papers/assets/vlm/blind-drift-v-sense-video-token-compression/v-sense.svg)

> V-Sense의 학습과 추론. [논문 Figure 5와 §4](https://arxiv.org/html/2612.50011v1#S4)를 바탕으로 재구성.

이 구조도를 고른 이유는 학습에서만 쓰는 역전파와 추론에서 실행되는 토큰 선택을 한눈에 구분할 수 있기 때문이다.

1. **학습에서 민감도 추출.** 전체 영상과 질문으로 구한 모델 응답 $y_F$를 고정한다. 모든 디코더 층과 헤드에서 토큰 $j$의 attention logit에 더한 편향 $b_j$에 대해 $g_j=\partial[-\log P(y_F\mid X_F;\beta)]/\partial b_j$를 $\beta=0$에서 계산한다(식 1–2). $|g_j|$는 해당 토큰에 배정되는 attention의 작은 변화에 모델 응답이 얼마나 민감한지 나타낸다. 절댓값 순위를 영상 전체와 구간 내부에서 각각 정규분포 분위수로 바꾸고 softmax를 적용해 교사 분포를 만든다(식 3).
2. **선택기 학습.** 디코더의 앞 네 층을 복사해 양방향 attention으로 바꾼다. 이로써 시각 토큰은 뒤에 붙는 질문과 이후 프레임을 함께 참조할 수 있다. 토큰 은닉 상태의 MLP 점수와 해당 구간 평균 은닉 상태의 MLP 점수를 합한 $s_j$를 사용한다(식 4). 전체·구간별 학생 분포와 교사 분포 사이의 KL 손실로 학습한 뒤, 층마다 중요한 attention 헤드 네 개를 남기고 FFN을 제거해 동일한 손실로 재학습한다(식 5).
3. **추론에서 압축.** 선택기가 한 번의 순전파로 $s_j$를 구한다. 유지율 $\rho$에서 전체 예산 $K=\operatorname{round}(\rho N)$을 구간마다 균등하게 배분하고 구간별 상위 토큰을 원래 순서로 복원해 질문과 함께 고정 디코더로 보낸다. 이때 선택 기준은 압축 전 모델의 응답 민감도를 근사한 점수다.

# Experiments / Results

기본 백본은 Qwen2.5-VL-7B다. 저자들은 같은 입력과 토큰 유지율로 압축기를 비교했다. 아래 두 표 모두 Video-MME의 32프레임·자막 미사용 설정이다. Preserve와 Reg.는 Full과 Blind의 예측이 다르던 문항에서 각각 Full 응답을 유지한 비율과 Blind 응답으로 돌아간 비율이다.

## 주요 실험 결과

| 평가              | 지표            | 유지율 |               비교 방법 | V-Sense |    차이 | 출처                                                 |
| ----------------- | --------------- | -----: | ----------------------: | ------: | ------: | ---------------------------------------------------- |
| Video-MME 전체    | 정확도 ↑        |    20% |         FlashVID 59.19% |  60.56% | +1.37%p | [Table 1](https://arxiv.org/html/2612.50011v1#S4.T1) |
| Video-MME 전체    | Full Preserve ↑ |    20% |         FlashVID 81.87% |  85.48% | +3.61%p | [Table 1](https://arxiv.org/html/2612.50011v1#S4.T1) |
| Video-MME 전체    | Blind Reg. ↓    |    20% |         FlashVID 10.53% |   8.37% | −2.16%p | [Table 1](https://arxiv.org/html/2612.50011v1#S4.T1) |
| Video-MME MustSee | 정확도 ↑        |    10% | FlashVID·OTT-Vid 59.07% |  63.46% | +4.39%p | [Table 2](https://arxiv.org/html/2612.50011v1#S4.T2) |

MustSee는 별도의 판별 모델이 텍스트만으로 틀리고 영상을 제공하면 맞힌 문항을 골라 만든다. Video-MME의 이 부분집합에서 토큰을 10%만 유지해도 V-Sense는 공동 2위보다 4.39%p 앞섰다. 전체 Video-MME에서 20%를 유지했을 때도 Full 응답 보존율 개선 폭이 전체 정확도 개선 폭보다 컸다.

# Limitations / Discussion

- 민감도는 고정된 모델의 자체 응답에서 나온다. Full의 응답이 잘못된 경우에도 그 응답에 민감한 토큰을 보존할 수 있으므로 Preserve와 정답률을 함께 봐야 한다.
- MustSee 문항 선별은 특정 판별 모델의 텍스트 전용·영상 입력 능력에 의존한다. 다른 모델과 입력 설정에서 같은 문항이 영상 의존적일지는 별도 검증이 필요하다.
- 구간별 균등 예산은 영상 전반의 토큰을 남기지만, 단서가 한 구간에 몰릴 때 구간 간 예산 재배분의 이점은 이 비교에서 확인하기 어렵다.

# 내가 이해한 핵심

압축 전후 정답률이 비슷하면 먼저 어떤 문항에서 답이 바뀌었는지 확인한다. 전체 정확도, Full 응답 보존율, Blind 회귀율을 같이 보면 영상 토큰을 줄였을 때 어떤 응답이 유지되고 어떤 응답이 텍스트 전용 예측으로 이동했는지 구체적으로 볼 수 있다.

# 다음에 연결해서 읽을 논문

- [Not All Tokens Are Worth Seeing](/papers/vlm/not-all-tokens-are-worth-seeing-halotok) · 다른 시각 토큰 선택 기준이 무엇을 보존하는지 비교한다.
- [Grounding Video Understanding in 4D Motion Evidence](/papers/vlm/grounding-video-understanding-in-4d-motion-evidence) · 영상 토큰 선택을 개선하는 접근과 시각적 근거 자체를 입력에 보강하는 접근을 함께 살펴본다.
