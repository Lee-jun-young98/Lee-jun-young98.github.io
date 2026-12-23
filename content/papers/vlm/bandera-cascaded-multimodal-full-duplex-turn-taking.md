---
title: "Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking"
date: 2026-12-23
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요 (Technical report)"
authors: "Zeyuan Yang, Jiaben Chen, Yuncong Yang, Haoyu Zhen"
paper: "https://arxiv.org/abs/2612.37717"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/bandera-cascaded-multimodal-full-duplex-turn-taking/bandera-architecture.svg"
---

# 한 줄 요약

Bandera는 무거운 VLM이 대화 의미와 감시할 시각 조건을 만들고, 공유 가중치의 저지연 오디오·비디오 턴테이킹 모듈이 비동기로 말하기·대기·중단 시점을 결정하게 해 AV-DuplexBench 전체 점수 70.4를 달성한 모듈식 full-duplex 시스템이다.

# 논문 정보

- 제목: Bandera: A Cascaded Multimodal Full-Duplex System with Audio-Visual Turn-Taking
- 저자: Zeyuan Yang, Jiaben Chen, Yuncong Yang, Haoyu Zhen
- 발표: arXiv:2612.37717v1, 2026-12-22 공개; arXiv에는 Technical report로 기재되어 있으며 학회 게재 여부는 확인 필요
- 링크: [arXiv](https://arxiv.org/abs/2612.37717), [공식 HTML](https://arxiv.org/html/2612.37717), [공식 PDF](https://arxiv.org/pdf/2612.37717)
- 코드/프로젝트: 논문과 arXiv metadata에서 공식 공개 저장소를 확인하지 못함
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: multimodal full-duplex dialogue, visual turn-taking, streaming VLM, proactive assistant, audio-visual agent

# 핵심 아이디어

실시간 멀티모달 대화에는 서로 다른 시간척도의 두 문제가 섞여 있다. 사용자의 요청과 장면을 이해해 “무엇을 말하고 무엇을 기다릴지” 정하는 일은 강한 VLM의 의미 추론이 필요하지만, 매 순간 “지금 말할지, 기다릴지, 재생 중인 음성을 멈출지” 판정하는 일은 빈번하고 저지연이어야 한다.

Bandera는 이를 한 end-to-end 모델에 모두 맡기지 않는다. 중앙 VLM은 답변 텍스트와 필요할 때의 짧은 시각 guidance를 생성한다. 한편 동일한 turn-taking checkpoint를 공유하는 오디오·비디오 분기가 비동기로 사용자 발화 경계, 끼어들기, 장면의 목표 사건을 감시한다. controller는 이 신호와 현재 음성 재생 상태를 결합해 speak/wait/stop을 결정한다.

핵심은 대화 속 요청을 실행 가능한 감시 조건으로 바꾸는 것이다. 예를 들어 “물이 끓으면 알려 줘”라는 요청은 VLM에 의해 무엇을 볼지와 어떻게 반응할지를 적은 guidance로 변환되고, 이후 비디오 분기는 VLM을 계속 호출하지 않고 최근 frame에서 그 조건을 검사한다.

# VLM 관점에서 중요한 이유

이 연구는 streaming VLM을 단순히 더 빠르게 만드는 대신, **의미 추론과 상호작용 timing을 분리**한다. 중앙 VLM은 드물지만 어려운 판단을 담당하고, 작은 local monitor는 연속 영상과 음성을 계속 읽는다. 따라서 hosted VLM이나 새 VLM으로 reasoning component를 교체해도 ASR·TTS·turn-taking을 다시 학습할 필요가 없다.

또 하나의 중요한 지점은 VLM 출력이 최종 답변만이 아니라 downstream perception module을 위한 자연어 제어 신호가 된다는 점이다. guidance 제거 시 direct gesture 적시 응답이 34.0%에서 20.0%, 시각적 중단 성공이 44.0%에서 17.8%로 떨어진다. 즉 자연어는 대화 기록을 압축하는 동시에 저지연 시각 판정기의 task specification 역할을 한다.

# Method

## 1. 중앙 VLM과 speech cascade

streaming ASR $\phi_A$가 현재 발화 $a_t$를 transcript $x_t^u$로 바꾸고, history와 합쳐 $D_t=H_t\oplus x_t^u$를 만든다. 중앙 VLM $\phi$는 최근 frame $F_t^\phi$와 대화를 보고 답변을 생성한다.

$$
x_t^r=\phi(D_t,F_t^\phi)
$$

TTS $\phi_T$는 이를 음성으로 바꾼다. latency를 줄이기 위해 pause 중 답변을 미리 생성해 buffer에 둘 수 있으며, 사용자가 다시 말하면 controller가 pending reply를 취소한다. 답변이 중간에 끊기면 forced alignment로 실제 재생된 prefix만 history에 기록하므로, 다음 turn이 사용자가 듣지 못한 텍스트를 본 것으로 가정하지 않는다.

## 2. 비동기 audio/visual turn-taking

오디오 분기 $\theta_A$와 비디오 분기 $\theta_V$는 같은 Qwen3-Omni-30B-A3B-Instruct LoRA checkpoint를 공유하지만 서로 기다리지 않고 실행된다. $\theta_A$는 pause가 turn 종료인지, 재생 중 발화가 실제 interruption인지 판정한다. ECAPA-TDNN speaker embedding cosine이 threshold $\gamma$ 이상일 때만 사용자 interruption을 받아 background speaker를 거른다.

$\theta_V$는 2 fps로 받은 최근 네 frame, 대화, 최근 음성, VLM guidance를 입력으로 yes/no first-token probability를 계산한다. 점수가 threshold $\tau=0.8$ 이상이면 assistant가 말하는 중에는 stop, 침묵 중에는 reply initiation 신호가 된다.

$$
\theta_V(D_t,C_t,F_t^V,x_t^g)\ge \tau
$$

## 3. 자연어 visual guidance

중앙 VLM은 현재 요청이 이후 장면 감시를 요구하는지 함께 판단한다. 필요하면 $x_t^g$에 감시할 사건과 반응을 짧게 적고, 아니면 빈 문자열을 낸다. guidance 갱신과 frame monitoring은 비동기이므로 expensive VLM call 사이에서도 사건을 포착할 수 있다. guidance 없이도 손바닥을 드는 stop gesture 같은 익숙한 cue는 직접 감지할 수 있다.

# 핵심 그림

![사용자 오디오와 비디오가 ASR·중앙 VLM·공유 턴테이킹 모델의 비동기 분기를 거쳐 controller의 speak, wait, stop 결정과 TTS 출력으로 이어지는 Bandera 구조](/papers/assets/vlm/bandera-cascaded-multimodal-full-duplex-turn-taking/bandera-architecture.svg)

> 그림 1. Bandera의 전체 architecture. 원 논문 Figure 3과 Method §3.1–3.3을 바탕으로 한국어로 재구성했다. 출처: [공식 HTML Figure 3](https://arxiv.org/html/2612.37717#S2.F3), [공식 PDF](https://arxiv.org/pdf/2612.37717). 원문은 CC BY 4.0이다.

구조 그림을 고른 이유는 이 논문의 기여가 특정 visual encoder가 아니라 서로 다른 시간척도의 reasoning과 monitoring을 어떻게 연결하는지에 있기 때문이다. 입력은 streaming audio/video와 대화 history다. 중앙 VLM은 답변 $x_t^r$과 시각 guidance $x_t^g$를 만들고, 동일 checkpoint를 공유하는 두 비동기 분기는 audio turn boundary와 visual event를 감시한다. controller는 playback state까지 함께 보고 답변을 release·cancel하거나 재생 중 음성을 stop한다.

학습과 추론 흐름도 다르다. 학습에서는 Qwen3-Omni turn-taking model만 LoRA로 2,000 step 조정하고 중앙 VLM은 full-duplex용으로 fine-tune하지 않는다. 추론에서는 중앙 VLM이 의미를 자연어 guidance로 압축하고, local $\theta_V$가 그 guidance와 최근 네 frame을 반복 평가한다. 기존처럼 VLM이 모든 frame을 직접 처리하는 것과 달리 고비용 reasoning 호출을 사건 판정 loop 밖으로 뺀 것이 핵심이다.

# Experiments / Results

기본 구성은 중앙 VLM으로 Qwen3.8-27B, ASR/TTS로 Qwen3-ASR/Qwen3-TTS를 사용한다. turn-taking checkpoint는 Qwen3-Omni-30B-A3B-Instruct를 NVIDIA B200에서 LoRA 2,000 step 학습했다. AV-DuplexBench는 공식 scorer로 845개 real-time replay를 평가하며, Omni-StreamingEval은 360개 Proactive Reminder sample을 동일한 GPT-5.6-sol judge와 공개 scorer로 비교한다.

## 주요 실험 결과

| 평가 / 지표 (단위, ↑/↓)                        | Bandera |             비교 기준 |          차이 | 출처                           |
| ---------------------------------------------- | ------: | --------------------: | ------------: | ------------------------------ |
| AV-DuplexBench OIS (점수, ↑)                   |    70.4 | GPT-Realtime-2.1 52.7 |       +17.7점 | Table 1, Qwen3.8-27B 구성      |
| AV-DuplexBench visual-cue ISR (%, ↑)           |    57.1 |     Gemini-4-Live 4.6 |       +52.5%p | Table 1, assistant speaking    |
| OmniInteract overall (점수, ↑)                 |    53.4 | GPT-Realtime-2.1 30.4 |       +23.0점 | Table 2, 동일 judge            |
| Omni-StreamingEval reminder 평균 성공률 (%, ↑) |    52.0 |    MiniCPM-o 4.5 46.1 |        +5.9%p | Table 3, 360 samples           |
| Gesture trial 시각 중단 성공률 (%, ↑)          |    44.0 |    guidance 제거 17.8 |       +26.2%p | Table 5, 같은 50 videos        |
| AV-DuplexBench stop latency P50 (초, ↓)        |    1.52 | GPT-Realtime-2.1 1.38 | +0.14초(느림) | Table 6, 성공한 interruption만 |
| AV-DuplexBench stop latency P80 (초, ↓)        |    2.22 | GPT-Realtime-2.1 2.39 | -0.17초(빠름) | Table 6, 성공한 interruption만 |

가장 큰 효과는 visual cue가 재생 중 답변을 끊어야 할 때 나타난다. Bandera의 57.1% ISR은 Gemini-4-Live보다 52.5%p 높다. 다만 모든 timing 지표에서 우세한 것은 아니다. 성공한 interruption만 비교할 때 median stop latency는 GPT-Realtime-2.1보다 0.14초 느리고, 긴 꼬리를 보는 P80에서는 0.17초 빠르다.

ablation은 자연어 guidance가 단순한 prompt decoration이 아님을 보여 준다. 같은 gesture video에서 guidance를 제거하면 direct response가 14.0%p, stop success가 26.2%p 감소하고 median decision time은 163 ms에서 525 ms로 늘어난다. 반면 frame window를 4장보다 줄이면 direct response는 좋아질 수 있지만 stop success는 낮아져 latency와 temporal context의 trade-off가 남는다.

# Limitations / Discussion

- AV-DuplexBench의 visual distractor false interruption rate는 기본 Qwen3.8-27B 구성에서 55.1%로 높다. Claude Opus 5로 VLM을 바꾸면 3.8%로 크게 줄지만 visual interruption success도 57.1%에서 29.2%로 떨어진다. 더 강한 VLM이 모든 interaction behavior를 단조롭게 개선하지 않는다.
- gesture reasoning trial은 6.0%에 불과하다. 대화에서 계산한 목표와 이후 frame을 연결하는 compositional visual monitoring은 여전히 약하다.
- stop latency는 cue onset부터 실제 audio cessation까지 성공 사례만 측정한다. 실패를 제외한 conditional latency이므로 전체 사용자 체감 지연으로 일반화하면 안 된다.
- 여러 benchmark가 LLM judge 또는 benchmark별 scorer를 사용하며, 비교 대상의 sampling rate·turn control·hosted API 내부가 완전히 같지 않다. OIS 같은 종합 점수는 개별 failure mode를 가릴 수 있다.
- hosted cascade도 네 대의 H200으로 여덟 session을 처리하고 local setup은 별도 H200을 사용한다. API token은 48% 줄지만 전체 시스템 자원과 engineering complexity는 작지 않다.
- 논문은 별도의 명시적 limitations section을 두지 않는다. 안전이 중요한 환경에서 잘못된 proactive interruption이나 missed event가 미치는 영향, privacy가 필요한 continuous camera monitoring 문제는 추가 평가가 필요하다.

# 내가 이해한 핵심

Bandera의 핵심은 “VLM을 실시간으로 만들기”보다 **VLM이 실시간 모듈에게 무엇을 기다릴지 말하게 만들기**다. 자연어 guidance는 느린 system-2 reasoning과 빠른 system-1 event detector 사이의 interface다. 이 interface 덕분에 heavy model은 드물게 호출되고, local monitor는 반복적으로 작동하며, 새 VLM을 꽂아도 나머지 stack을 유지할 수 있다.

하지만 모듈성은 failure를 없애기보다 분해한다. 중앙 VLM이 잘못된 guidance를 만들 수 있고, monitor가 올바른 guidance를 놓칠 수 있으며, controller가 감지와 playback을 잘못 연결할 수 있다. 따라서 후속 연구에서는 최종 OIS뿐 아니라 guidance correctness, event-detection calibration, controller action을 단계별로 평가해야 한다.

# 다음에 연결해서 읽을 논문

- [AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue](https://arxiv.org/abs/2612.11004): Bandera가 주 평가에 사용한 visual interruption·proactive response protocol의 정의를 확인하기 위해.
- [Gander: Multimodal Duplex Interaction Agent](https://arxiv.org/abs/2609.08977): full-duplex omni-modal model과 asynchronous reasoning agent의 결합을 Bandera의 cascade와 비교하기 위해.
- [StreamingVLM: Real-Time Understanding for Infinite Video Streams](https://arxiv.org/abs/2601.15051): continuous video memory와 Bandera의 짧은 frame window·text guidance가 어떤 trade-off를 갖는지 보기 위해.
- [VideoLLM-online: Online Video Large Language Model for Streaming Video](https://arxiv.org/abs/2406.11816): streaming frame 처리와 응답 시점 학습의 초기 설계를 연결해서 보기 위해.
