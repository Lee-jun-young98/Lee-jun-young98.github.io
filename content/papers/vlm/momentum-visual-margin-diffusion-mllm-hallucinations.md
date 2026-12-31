---
title: "Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models"
date: 2026-12-31
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "arXiv (학회 확인 필요)"
authors: "Yanyu Qian, Yue Tan, Yiming Xu, Xin Zheng, Enguang Zuo, Yixin Liu"
paper: "https://arxiv.org/abs/2612.48331v1"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/momentum-visual-margin-diffusion-mllm-hallucinations/decoding-flow.svg"
---

# 한 줄 요약

확산형 VLM에서 원본 이미지가 지지하는 토큰을 먼저 확정하고, 근거가 약한 위치는 이후 단계에서 다시 평가한다.

# 논문 정보

- 제목 — Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models
- 저자 — Yanyu Qian, Yue Tan, Yiming Xu, Xin Zheng, Enguang Zuo, Yixin Liu
- 발표 — arXiv v1, 2026년 12월 30일(UTC) 제출, 12월 31일 목록 공개. 학회 확인 필요.
- 원문 — [arXiv](https://arxiv.org/abs/2612.48331v1) · [HTML](https://arxiv.org/html/2612.48331v1) · [PDF](https://arxiv.org/pdf/2612.48331v1)
- 코드·프로젝트 — arXiv 기록과 원문에서 저자 공개 링크를 확인하지 못했다.
- 키워드 — diffusion MLLM, visual grounding, object hallucination, training-free decoding

# 핵심 아이디어

확산형 언어 모델은 답변의 여러 빈칸을 동시에 예측한 뒤 일부 위치의 토큰을 확정한다. 이때 모델이 이미지와 무관하게 자신 있어 하는 토큰이 먼저 확정되면, 그 토큰이 이후 빈칸을 채우는 문맥으로 남는다. 저자들은 원본 이미지가 1위 후보의 우세를 얼마나 키우는지 측정하고, 그 신호를 각 위치의 확정 순서에 반영했다.

# VLM 관점에서 중요한 이유

이미지 속 객체를 잘못 언급하는 문제는 토큰 후보의 순위뿐 아니라 어떤 예측이 먼저 문맥에 들어가는지와도 관련된다. 같은 백본에서 비교한 VCD도 원본과 교란된 이미지를 사용하지만, 토큰 분포를 조정한다. Momentum Visual Margin은 원본 이미지에서 뽑은 위치별 1위 후보를 유지한 채 어느 위치를 먼저 채울지 바꾼다. 이 차이 덕분에 확산형 VLM의 위치 선택 자체를 시각적 근거에 맞출 수 있다. [원문 §4와 Appendix D](https://arxiv.org/html/2612.48331v1#S4)

# Method

추가 학습 없이 고정된 백본에서 실행한다. 아래 구조도처럼 이미지와 같은 크기의 회색 기준 영상을 한 번씩 인코딩한다. 각 디노이징 단계에서는 동일한 질문과 부분 응답을 두 이미지 조건으로 평가한다.

# 핵심 그림

전체 추론 흐름을 골랐다. 두 번의 모델 평가가 어떤 값을 비교하고, 그 값이 다음 단계의 부분 응답을 어떻게 바꾸는지 한눈에 볼 수 있다.

![원본 이미지와 회색 기준 영상을 같은 질문과 부분 응답에 넣는다. 원본의 상위 두 후보로 시각 마진을 계산하고 후보 쌍이 같을 때만 이전 마진을 섞는다. 가중 점수로 일부 위치를 확정하고 남은 마스크는 다음 단계에서 다시 평가한다.](/papers/assets/vlm/momentum-visual-margin-diffusion-mllm-hallucinations/decoding-flow.svg)

> 원문 Figure 2와 Appendix B의 알고리즘을 바탕으로 재구성한 추론 흐름. 원문의 arXiv 배포 라이선스는 비독점 배포 허가다. [Figure 2](https://arxiv.org/html/2612.48331v1#S2.F2) · [Appendix B](https://arxiv.org/html/2612.48331v1#A2)

1. **시각 마진.** 원본 이미지 분기에서 각 마스크 위치의 1위 후보 $a$와 2위 후보 $b$를 고른다. 식 (3)의 $\Delta=(z_a-z_b)-(\tilde z_a-\tilde z_b)$는 같은 후보 쌍의 로짓 격차가 원본에서 얼마나 커졌는지 나타낸다. 양수면 장면 정보가 1위 후보의 상대 우세를 키웠다는 뜻이다.
2. **후보가 같을 때만 누적.** 식 (4)는 순서까지 같은 $(a,b)$가 직전 단계에도 있었을 때 $\bar\Delta_t=\beta\bar\Delta_{t-1}+(1-\beta)\Delta_t$로 마진을 평활화한다. 후보 중 하나가 바뀌거나 순서가 뒤집히면 현재 마진으로 초기화한다.
3. **남은 마스크 비율로 강도 조절.** 식 (5)의 $s_i=p_i(a)\,\sigma(\bar\Delta_i)^{\lambda r_t}$에서 $r_t$는 초기 마스크 수 대비 남은 마스크 비율이다. 초반에는 이 비율이 높아 시각 마진이 위치 순위에 더 크게 작용한다. 후반에는 가중 항이 1에 가까워져 신뢰도의 영향이 커진다. 단계마다 점수 상위 $k_t$개 위치의 $a$를 확정하고, 나머지 위치는 갱신된 문맥에서 다시 예측한다. [원문 식 (1)–(5)](https://arxiv.org/html/2612.48331v1#S4)

# Experiments / Results

POPE는 이미지에 지정된 객체가 있는지 묻는 이진 평가다. COCO, GQA, A-OKVQA 각각에서 Random, Popular, Adversarial 음성 샘플링을 평가한다. 표의 각 설정은 객체 존재와 부재가 각각 1,500문항이다. 두 백본 모두 생성 길이 128, 디노이징 32단계, 온도 0으로 평가했다. MME Figure 6에서도 두 백본의 Existence, Count, Position, Color 점수가 Vanilla와 VCD보다 높았다. [실험 설정](https://arxiv.org/html/2612.48331v1#A4) · [Figure 6](https://arxiv.org/html/2612.48331v1#S4.F6)

## 주요 실험 결과

| POPE 설정과 지표 (%, ↑) | 백본    | Momentum Visual Margin | 비교 기준         |    차이 | 출처                                                 |
| ----------------------- | ------- | ---------------------: | ----------------- | ------: | ---------------------------------------------------- |
| GQA Adversarial 정확도  | LaViDa  |                  72.27 | Vanilla 67.57     | +4.70%p | [Table 1](https://arxiv.org/html/2612.48331v1#S4.T1) |
| GQA Adversarial F1      | LaViDa  |                  71.89 | Vanilla 63.02     | +8.87%p | [Table 1](https://arxiv.org/html/2612.48331v1#S4.T1) |
| GQA Adversarial F1      | LaViDa  |                  71.89 | VCD 64.80         | +7.09%p | [Table 1](https://arxiv.org/html/2612.48331v1#S4.T1) |
| COCO Adversarial 정확도 | LLaDA-V |                  85.10 | 마진만 적용 83.27 | +1.83%p | [Table 2](https://arxiv.org/html/2612.48331v1#S4.T2) |
| GQA Popular 정확도      | LLaDA-V |                  83.53 | 모멘텀 제외 82.07 | +1.46%p | [Table 2](https://arxiv.org/html/2612.48331v1#S4.T2) |

GQA Adversarial은 실제 등장 객체와 자주 함께 나오는 부재 객체를 음성 사례로 쓴다. 이 설정에서 LaViDa의 F1은 VCD보다 7.09%p 높았다. COCO Adversarial에서는 마진만 적용한 정확도(83.27%)가 Vanilla(83.40%)보다 0.13%p 낮았다. 두 보완 요소를 적용한 전체 방식에서 85.10%가 나왔으므로, 이 설정에서는 시각 마진을 계산하는 것만으로 정확도가 개선되지는 않았다.

# Limitations / Discussion

- 회색 기준 영상은 장면 내용을 제거하는 간단한 대조 입력이다. 측정값은 이 입력을 기준으로 한 상대 신호여서, 회색 영상이 일으키는 분포 변화와 장면 정보 제거의 효과를 따로 읽기 어렵다.
- 두 이미지 임베딩을 재사용해도 매 단계에서 기준 이미지로 백본을 한 번 더 평가한다. Appendix C는 연산량을 분석하지만, 표에 실측 지연 시간과 처리량은 제시되지 않았다. [Appendix C](https://arxiv.org/html/2612.48331v1#A3)
- 주요 정량 비교는 두 백본의 객체 존재 및 지각 평가에 집중돼 있다. 자유 응답에서는 오류가 생기는 단계와 사례를 보여 주므로, 긴 답변 전체의 사실성이 얼마나 개선되는지는 별도로 확인해야 한다. [Figure 5와 §5](https://arxiv.org/html/2612.48331v1#S4.F5)

# 내가 이해한 핵심

원본 이미지에서 현재 가장 그럴듯한 답도 바로 확정할 필요는 없다. 예를 들어 원본과 회색 영상이 모두 같은 이유로 보이는 듯한 후보를 강하게 지지한다면, 그 위치는 잠시 비워 둘 수 있다. 그사이 시각적 지지가 더 강한 위치가 채워지면 다음 단계에서 달라진 문맥으로 후보를 다시 평가할 수 있다.

# 다음에 연결해서 읽을 논문

- [LaViDa](https://arxiv.org/abs/2505.16839) — 양방향 문맥과 병렬 마스크 채우기를 이용하는 백본의 기본 추론 구조를 볼 수 있다.
- [LLaDA-V](https://arxiv.org/abs/2505.16933) — 시각 인코더의 출력이 확산 언어 모델에 전달되는 방식과 원래의 디코딩 절차를 비교할 수 있다.
- [Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922) — 원본과 교란 이미지의 출력을 대조하는 공통 발상에서, 토큰 분포 조정과 위치 선택이 어떻게 갈리는지 살펴볼 수 있다.
