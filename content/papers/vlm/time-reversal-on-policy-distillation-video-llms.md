---
title: "Time-Reversal On-Policy Distillation for Video LLMs"
date: 2026-12-02
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요"
authors: "Samyak Jha, Harshvardhan Saini, Junho Kim, James M. Rehg"
paper: "https://arxiv.org/abs/2612.01875"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/time-reversal-on-policy-distillation-video-llms/trod-architecture.svg"
---

# 한 줄 요약

TROD는 같은 비디오의 정방향·역방향을 frozen teacher의 대조적 token-level 신호로 사용해, 내용·언어처럼 시간 순서에 불변인 성분은 유지하면서 행동 방향 성분만 증폭하여 다섯 Video-LLM의 8개 temporal 지표 평균을 모두 높인다.

# 논문 정보

- 제목: Time-Reversal On-Policy Distillation for Video LLMs
- 저자: Samyak Jha, Harshvardhan Saini, Junho Kim, James M. Rehg
- 발표: arXiv:2612.01875v1, 2026-12-01 제출; 학회 게재 여부는 확인 필요
- 링크: [arXiv](https://arxiv.org/abs/2612.01875), [공식 PDF](https://arxiv.org/pdf/2612.01875), [공식 HTML](https://arxiv.org/html/2612.01875)
- 코드/프로젝트: arXiv metadata와 논문 본문에서 공식 공개 링크를 확인하지 못함
- 키워드: Video-LLM, temporal reasoning, arrow of time, on-policy distillation, counterfactual supervision, time reversal

# 핵심 아이디어

Video-LLM은 물체와 장면은 잘 알아도 같은 frame을 거꾸로 재생했을 때 `fold`와 `unfold`처럼 **시간 방향에 따라 의미가 바뀌는 동작**을 잘 구분하지 못한다. 저자들은 이 실패가 정보 부재보다 출력 실패에 가깝다고 본다. Qwen2.5-VL-7B의 RTime 중간 hidden state에 linear probe를 붙이면 정·역방향 구분 정확도가 최대 72%지만, 모델 자체 출력은 55%에 머문다.

TROD(Time-Reversal On-Policy Distillation)는 정답 label이나 외부 judge 대신 원본 $V$와 정확히 뒤집은 $R(V)$를 서로의 counterfactual로 쓴다. student가 $V$에서 생성한 각 token distribution은 같은 $V$를 본 frozen teacher 쪽으로 당기고(pull), $R(V)$를 본 teacher로부터는 밀어낸다(push). 역방향 rollout에도 대칭적으로 같은 손실을 적용한다.

핵심은 teacher의 두 분포가 대부분의 시각 내용과 문법에서는 비슷하지만 시간 방향을 나타내는 token에서만 달라진다는 점이다. 따라서 두 분포를 단순 모방하는 대신 같은 순서에는 가까워지고 반대 순서에서는 멀어지게 하면, 공통 내용은 남고 `folds/unfolds`, `opens/closes` 같은 방향 신호가 커진다.

# VLM 관점에서 중요한 이유

이 논문은 temporal reasoning 실패를 더 많은 frame이나 새 temporal module의 문제로만 보지 않는다. **이미 language decoder 내부에 있는 방향 정보를 어떻게 출력 분포까지 끌어낼 것인가**로 문제를 바꾼다. 동일 frame 집합의 순서만 바꾼 counterfactual은 appearance, object, scene content를 통제한 채 시간 방향만 흔드는 intervention이므로 supervision의 의미가 명확하다.

또한 일반적인 RL temporal post-training은 응답 전체에 scalar reward 하나를 주지만 TROD는 full-vocabulary KL로 token마다 신호를 준다. 시간 방향에 민감한 동사 몇 개만 고치고 나머지 caption을 보존해야 하는 상황에 더 잘 맞는다. Qwen·LLaVA 계열과 RL-trained ArrowRL 모두에서 평균이 올라 architecture나 학습 단계에 덜 종속적이라는 점도 중요하다.

# Method

## 1. 동일 clip의 두 시간 순서

입력 비디오를 $V=(v_1,\ldots,v_N)$, 정확한 역순을 $R(V)=(v_N,\ldots,v_1)$로 둔다. student $\pi_\theta$와 frozen teacher $T$는 같은 초기 checkpoint에서 시작할 수 있으며, teacher는 학습 내내 고정된다. 각 video-question pair에서 student가 정방향 응답 $y$와 역방향 응답 $\tilde y$를 각각 on-policy로 생성한다.

## 2. token-level push-and-pull

정방향 rollout의 각 prefix $y_{<t}$에서 student 분포 $s_V$를 같은 순서의 teacher $\tau_V$로 당기고, 반대 순서의 teacher $\tau_{R(V)}$에서는 밀어낸다. 역방향 rollout에는 역할을 뒤집어 적용한다.

$$
\mathcal L_V=\frac{1}{|y|}\sum_t\left[D_{KL}(s_V\|\tau_V)-\lambda D_{KL}(s_V\|\tau_{R(V)})\right]
$$

$$
\mathcal L_{R(V)}=\frac{1}{|\tilde y|}\sum_t\left[D_{KL}(s_{R(V)}\|\tau_{R(V)})-\lambda D_{KL}(s_{R(V)}\|\tau_V)\right]
$$

KL은 full vocabulary에서 계산한다. 논문의 모든 실험은 $\lambda=0.5$를 쓰며, vision encoder는 고정하고 LLM decoder만 24.2K clip, 1,512 step 동안 학습한다. 한 step에는 16개 clip의 두 playback, 총 32개 sequence가 들어간다.

## 3. 불변 성분 보존과 방향 성분 증폭

teacher log-probability를 두 playback에 공통인 $f_{inv}$와 부호가 바뀌는 $f_{dir}$로 정확히 분해한다.

$$
f_{inv}=\tfrac12[f(V)+f(R(V))],\qquad f_{dir}=\tfrac12[f(V)-f(R(V))]
$$

두 손실의 점별 최적해는 다음과 같다.

$$
\log s^*_{V/R(V)}=f_{inv}\pm\rho f_{dir}+C,\qquad \rho=\frac{1+\lambda}{1-\lambda}
$$

$\lambda=0.5$이면 $\rho=3$이다. 즉 순서에 무관한 object·scene·language 성분은 그대로 두고, reversal에 따라 달라진 log-probability 성분만 이론상 세 배로 키운다. pull만 쓰면 $\rho=1$이라 teacher를 복제할 뿐이고, push만 쓰면 공통 내용에서 이탈할 수 있어 두 힘과 두 방향 rollout이 모두 필요하다.

# 핵심 그림

![원본과 역방향 비디오에서 student가 각각 rollout하고 frozen teacher의 동일 순서 분포로는 당겨지며 반대 순서 분포에서는 밀려나 방향 성분만 증폭하는 TROD 학습 구조](/papers/assets/vlm/time-reversal-on-policy-distillation-video-llms/trod-architecture.svg)

_논문 내용을 바탕으로 재구성._ 출처: [공식 HTML Figure 3와 식 (3), (6)](https://arxiv.org/html/2612.01875), [공식 PDF Figure 3](https://arxiv.org/pdf/2612.01875). 원본 도판을 복사하지 않고 전체 학습 흐름을 한국어 SVG로 다시 그렸다. 이 논문의 기여가 새 video encoder보다 **같은 frozen teacher의 두 시간 순서 분포를 token-level로 대조하는 학습 구조**에 있으므로 architecture/method overview를 선택했다.

왼쪽에서 같은 16개 sampled frame을 정방향 $V$와 역방향 $R(V)$로 만든다. 가운데 student는 각 순서에서 자기 응답 prefix를 생성하고, frozen teacher는 그 동일 prefix를 유지한 채 video 순서만 바꿔 두 분포를 계산한다. 같은 순서 teacher와의 KL은 줄이고 반대 순서 teacher와의 KL은 $\lambda$만큼 늘리는 push-and-pull을 두 rollout에 대칭 적용한다. 그 결과 object와 문법처럼 두 순서에 공통인 $f_{inv}$는 유지되고, `접기↔펼치기`처럼 부호가 바뀌는 $f_{dir}$만 $\rho=(1+\lambda)/(1-\lambda)$배 증폭된다. 이 구분은 학습에만 필요하며 추론은 추가 module 없이 학습된 student 하나로 수행한다.

# Experiments / Results

- 학습 data: LLaVA-Video-178K open-ended question 11.8K, RTime caption clip 11.3K, UCF101 forward/reverse multiple-choice 1.1K를 합친 24.2K clip. 평가 video와 겹치는 항목은 제거했으며 TROD는 label을 사용하지 않는다.
- backbone: Qwen2.5-VL-7B, ArrowRL, LLaVA-OV-2-8B, Qwen3-VL-8B, Qwen3.5-9B.
- temporal 평가: AoTBench RTime T2V/V2T/AoT-VQA, TempCompass, TVBench, Vinoground Text/Video/Group의 8개 지표.
- 일반 video 평가: Video-MME와 MVBench. 모두 동일 frame 설정, bf16, batch 1, greedy decoding으로 평가한다.
- 학습 자원: RTX PRO 6000 Blackwell GPU 4장, 1,512 step 한 run 약 18시간.

## 주요 실험 결과

아래 값은 [공식 HTML/PDF Table 1](https://arxiv.org/html/2612.01875)의 동일 평가 설정을 옮겼다. 각 점수는 논문이 보고한 benchmark 점수(%, ↑)이고, 평균은 8개 temporal measure의 단순 평균이다. 차이는 같은 backbone에서 TROD 적용 후의 절대 변화이므로 %p로 계산했다.

| Backbone / 지표 (%, ↑) | TROD 적용 전 | + TROD | 차이 | 출처 |
| --- | ---: | ---: | ---: | --- |
| Qwen2.5-VL-7B, 8개 평균 | 47.8 | **51.7** | **+3.9%p** | Table 1 |
| ArrowRL, 8개 평균 | 52.1 | **54.5** | **+2.4%p** | Table 1 |
| LLaVA-OV-2-8B, 8개 평균 | 53.1 | **56.1** | **+3.0%p** | Table 1 |
| Qwen3-VL-8B, 8개 평균 | 50.7 | **53.5** | **+2.8%p** | Table 1 |
| Qwen3.5-9B, 8개 평균 | 56.9 | **59.7** | **+2.8%p** | Table 1 |
| Qwen2.5-VL-7B, Vinoground Text | 47.0 | **53.6** | **+6.6%p** | Table 1 |
| Qwen3.5-9B, Vinoground Text | 61.8 | **70.2** | **+8.4%p** | Table 1 |

다섯 backbone 모두 평균이 **+2.4~+3.9%p** 상승한다. Qwen2.5-VL에서는 Base+TROD 평균 51.7이 같은 조건의 CRPO 45.6, Temple 48.4, TC-GRPO 43.7보다 높고, ArrowRL에 TROD를 더하면 52.1에서 54.5로 올라 가장 높다(Table 2). 방향에 직접 민감한 Vinoground Text의 상승이 특히 커 이론의 $f_{dir}$ 증폭과 맞는다.

다만 일반 video 이해는 거의 그대로다(Table 4). 예를 들어 Qwen2.5-VL은 Video-MME/MVBench 평균이 63.2에서 63.1로 -0.1%p, Qwen3.5는 66.5에서 65.9로 -0.6%p다. 이는 공통 내용을 보존한다는 주장과 대체로 양립하지만, 모든 능력이 무손실이라고 단정할 정도의 대규모 일반성 검증은 아니다.

# Limitations / Discussion

- TROD가 얻는 신호는 teacher가 reversal에 실제로 반응할 때만 존재한다. waving·swinging·정지 장면처럼 시간 대칭적인 사건에서는 두 분포가 거의 같아 개선 신호가 없다.
- 캔 따기나 액체 붓기를 역재생하면 물리적으로 부자연스럽다. teacher의 강한 언어 prior가 시각 증거보다 크면 반대 순서 분포 자체가 틀릴 수 있고 TROD가 그 잘못된 방향 신호를 증폭할 수 있다.
- camera pan/zoom과 object motion이 함께 있으면 어느 움직임의 방향이 바뀌었는지 혼동할 수 있다. 이 방법은 motion source를 명시적으로 분리하지 않는다.
- 이론은 token distribution을 prefix마다 독립적으로 최적화할 수 있다는 가정을 포함한다. 실제 shared-parameter transformer와 유한 data 최적화에서는 정확히 성립하지 않는다.
- $\lambda$가 커질수록 방향 증폭은 세지지만 teacher anchor가 약해진다. 부록에서 $\lambda=0.9$는 caption을 짧고 덜 유창하게 만들며 일부 언어까지 바꾼다.
- 학습에는 student와 frozen teacher가 각각 두 playback을 평가해야 하므로 단순 SFT보다 memory와 compute 부담이 크다. 저자 설정도 GPU 4장으로 약 18시간이 걸린다.
- 평가가 temporal benchmark와 24.2K recipe에 집중되어 있으며 long video, dense temporal localization, audio-visual event 순서로의 확장은 검증되지 않았다.
- 공식 code와 checkpoint가 확인되지 않았고 venue도 확인 필요라 재현성은 공개 이후 다시 점검해야 한다.

# 내가 이해한 핵심

TROD의 가장 좋은 지점은 “정방향을 맞히라”는 label을 만들지 않고도 **동일한 모델의 두 조건부 분포 차이를 signed supervision으로 바꾼 것**이다. 단순히 $V$와 $R(V)$의 답을 다르게 만들라는 divergence objective라면 배경 설명까지 달라질 수 있다. 반대로 같은 순서 teacher를 anchor로 두고 반대 순서 teacher에서만 멀어지게 하면, 두 view가 동의하는 token은 움직이지 않고 의견이 갈리는 token만 커진다.

linear probe 72% 대 native output 55%의 격차도 중요하다. temporal capability를 평가할 때 최종 정답만 보고 encoder가 정보를 전혀 못 배웠다고 결론 내리면 안 된다. representation에 존재하지만 decoder가 읽어내지 못하는 정보라면 새 architecture보다 post-training objective가 더 싸고 직접적인 해법일 수 있다.

다만 reversal은 매우 특수한 intervention이다. forward/backward가 모두 그럴듯하고 semantic inverse가 명확한 동작에는 강하지만, 비가역적 사건이나 시간 대칭 운동에서는 supervision 품질이 무너진다. 다음 단계는 reversal 외에 속도 변화, 부분 순서 교환, causal masking 같은 변환도 각각 어떤 semantic 성분을 보존·반전하는지 명시해 같은 원리를 확장하는 것이다.

# 다음에 연결해서 읽을 논문

- [Seeing the Arrow of Time in Large Multimodal Models](https://arxiv.org/abs/2506.03340): AoTBench와 ArrowRL을 제안했으며 TROD가 그 RL checkpoint 위에 추가 적용된다.
- [Self-Distilled Reasoner: On-Policy Self-Distillation for Large Language Models](https://arxiv.org/abs/2601.18734): privileged teacher와 student rollout을 결합하는 OPSD의 출발점이다.
- [COMET: Contrastive Motion-Enhanced Temporal Reasoning for Video Multimodal Large Language Models](https://arxiv.org/abs/2608.21030): frame-order contrast를 쓰는 temporal post-training과 token-level TROD를 비교하기 좋다.
- [V-JEPA-LM: Video-Language Models That Read Dynamics Beyond Static, Text-Aligned Representations](/papers/vlm/v-jepa-lm-video-language-models-read-dynamics): temporal representation을 architecture와 pretraining 단계에서 강화하는 반대 방향의 접근이다.
- [Thinking in Streams: Proactive Spatial Reasoning with Vision-Language Models](/papers/vlm/thinking-in-streams-proactive-spatial-reasoning): streaming video에서 언제 답하고 언제 보류할지를 다루므로 시간 순서 이해의 downstream 의미를 연결해 볼 수 있다.
