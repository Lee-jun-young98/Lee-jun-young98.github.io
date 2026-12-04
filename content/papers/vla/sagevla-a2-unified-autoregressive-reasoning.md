---
title: "SageVLA-A2: Unified Autoregressive Reasoning for Zero-Shot Manipulation"
date: 2026-12-04
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Haoxiang Ma, Jiahao Jiang, Liqun He, Xiaoxu Xu, Yuxiang Zhou, et al."
paper: "https://arxiv.org/abs/2612.06090"
code: "https://github.com/Sage-PhysicalAI/SageVLA-A-series"
project: "https://sage-physicalai.github.io/sagevla-a2/"
thumbnail: "/papers/assets/vla/sagevla-a2-unified-autoregressive-reasoning/architecture.svg"
---

# 한 줄 요약

SageVLA-A2는 긴 시각 이력·구조화 텍스트 추론·미래 이미지·이산 행동을 하나의 자회귀 VLM 토큰열로 학습하고 flow-matching expert로 연속 제어를 복원해, task-specific fine-tuning 없이 4개 실제 zero-shot 조작 평균 80.7%를 기록한다.

# 논문 정보

- 제목: SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning
- 저자: Haoxiang Ma, Jiahao Jiang, Liqun He, Xiaoxu Xu, Yuxiang Zhou, Ziyan He, Jiafei Cao, Jiaqi Peng, Hangxu Liu, Guosheng Li, Zhaxizhuoma, Hongtao Zhang, Yili Tang, Yunsong Zhou, Yang Tian, Junhao Cai, Yangkun Zhu, Yuan Gao, Xing Gao, Dongzhan Zhou, Ming Zhou, Chunhua Shen, Yao Mu, Weinan Zhang
- 발표: 확인 필요 (arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.06090) · [HTML](https://arxiv.org/html/2612.06090)
- 코드/프로젝트: [프로젝트](https://sage-physicalai.github.io/sagevla-a2/) · [코드](https://github.com/Sage-PhysicalAI/SageVLA-A-series) · [모델](https://huggingface.co/Sage-PhysicalAI)
- 키워드: unified autoregressive VLA, visual history, embodied reasoning, future-image prediction, flow matching, zero-shot manipulation

# 핵심 아이디어

로봇 데이터를 짧은 관측→행동 회귀 쌍으로 자르지 않고, 긴 visual history와 현재 multi-view observation, 언어 지시, proprioception 뒤에 `Memory → Scene → Subtask → future image/action`을 하나의 causal sequence로 붙인다. 미래를 먼저 상상한 뒤 행동을 예측하는 IDM 순서와 행동 뒤 미래를 예측하는 FDM 순서를 1:1로 섞어 goal-directed planning과 forward dynamics를 같은 backbone에 내재화한다.

# VLA 관점에서 중요한 이유

VLA의 일반화를 모델 크기만의 문제가 아니라 **학습 시퀀스가 보존하는 시간·모달 구조의 문제**로 본다. 4B VLM 안에서 reasoning, visual world modeling, discrete action을 next-token prediction으로 공동 학습하고, 825M action expert는 backbone의 full-attention K/V를 읽어 연속 chunk만 빠르게 복원한다. 따라서 추론 때는 reasoning과 future image 생성을 필요에 따라 생략하면서도 사전학습에서 배운 dynamics를 action representation에 남길 수 있다.

# Robot / Embodied Setting

사전학습은 9개 출처의 210만 robot episode, 약 18,000시간·17억 frame과 300만 multimodal QA를 사용한다. 실제 zero-shot 평가는 사전학습 embodiment인 ARX-ACONE과 ARX-LIFT2에서 수행하지만, 평가 task·instruction·multi-step composition·randomized placement는 사전학습과 겹치지 않고 대부분의 물체도 미관측이다. 추가로 X2Real, RoboDojo, WET-OP Bench, cable untangling, MOF 실험 준비, Wuji dexterous hand bottle uncapping을 평가한다.

# Method

1. **Context prefix:** 최대 16초 visual history, optional human demonstration, instruction, control mode, output specification, 현재 multi-camera view, state token을 구성한다.
2. **Unified tokenization:** 입력 이미지는 native vision encoder로 읽고, 미래 이미지는 frozen IBQ code, action chunk는 FAST token으로 이산화해 VLM vocabulary를 확장한다.
3. **Structured reasoning:** 매 step에서 완료된 subtask 기억 $M_t$, 현재 scene 설명 $C_t$, 즉시 목표 $S_t$를 순서대로 생성한다.
4. **Bidirectional dynamics:** `future → action` IDM과 `action → future` FDM을 섞어 inverse planning과 forward consequence prediction을 함께 학습한다.
5. **Continuous decoding:** 825M flow-matching expert가 action marker 이전의 visible VLM K/V와 noisy action을 받아 연속 제어 chunk를 생성한다.
6. **선택적 추론:** direct mode는 text/image decoding을 건너뛰어 RTX 5090에서 chunk당 128.6 ms, text reasoning mode는 764.5 ms를 사용한다.

아래 그림은 원 논문 Figure 2의 전체 architecture를 선택했다. 이 논문의 차별점은 단일 backbone 안에서 history·reasoning·future·action의 순서와 attention 범위를 통합하고, 별도 expert가 연속 행동만 읽어 내는 데 있기 때문이다.

# 핵심 그림

![긴 시각 이력과 구조화 추론, 미래 이미지와 이산 행동을 한 자회귀 토큰열로 결합하고 flow-matching expert가 연속 행동을 복원하는 SageVLA-A2 구조](/papers/assets/vla/sagevla-a2-unified-autoregressive-reasoning/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 §2.1–2.4](https://arxiv.org/html/2612.06090#S2). 캡션: visual history·instruction·현재 관측을 받은 VLM이 `Memory → Scene → Subtask`를 생성한 뒤, future-first IDM 또는 action-first FDM 순서로 미래와 행동을 공동 모델링하고 action expert가 continuous chunk를 복원한다.
>
> 입력은 visual history·human demo·instruction·multi-view image·state이고, 주요 모듈은 Qwen3.5-4B causal VLM과 825M flow-matching expert이며, 출력은 continuous robot action이다. 학습에서는 IDM/FDM 두 순서를 모두 teacher forcing하지만, 추론에서는 text와 future-image decoding을 생략해도 expert가 사전학습된 K/V 표현에서 바로 행동을 만들 수 있다.

# Experiments / Results

## 주요 실험 결과

| 동일 protocol / 지표 (↑)                  | SageVLA-A2 |              비교 기준 |     차이 | 출처                         |
| ----------------------------------------- | ---------: | ---------------------: | -------: | ---------------------------- |
| 실제 4-task zero-shot 평균 task score (%) |       80.7 |       $\pi_{0.5}$ 40.9 |  +39.8%p | Figure 9 / 프로젝트 Figure 8 |
| 실제 sandwich assembly progress (%)       |       70.0 |    reasoning 제거 10.0 |  +60.0%p | Figure 9                     |
| X2Real Mobile SR (%)                      |      76.67 | Wall-OSS-preview 58.33 | +18.34%p | Table 3                      |
| RoboDojo Memory SR (%)                    |      58.67 |             VPP2 55.56 |  +3.11%p | Table 4                      |
| WET-OP zero-shot progress score (%)       |       22.8 | InternW0-$\Delta$ 15.5 |   +7.3%p | Table 5                      |

실제 zero-shot 4-task 평균은 multi-step task당 15회, target picking은 7개 물체×3개 배치의 21회로 계산한다. $\pi_{0.5}$와 OpenWAM은 target robot/object 노출을 맞추기 위해 동일 InternVLA-real corpus로 20만 step 추가 학습했지만 task-specific SFT는 하지 않았다. text reasoning은 target picking 47.6→85.7%(+38.1%p), cup stacking 68.3→85.0%(+16.7%p), sandwich 10.0→70.0%(+60.0%p)를 개선하지만 pouring은 91.1→82.2%(-8.9%p)로 낮아진다.

# Limitations / Discussion

"zero-shot"은 새 task에 대한 fine-tuning이 없다는 뜻이지 새 embodiment에 대한 완전한 zero-shot은 아니다. 두 평가 robot은 사전학습 600시간·35,445 demonstration에 포함된다. 추론 reasoning은 chunk latency를 128.6 ms에서 764.5 ms로 약 5.9배 늘리고, 언제 reasoning이 필요한지 자동으로 결정하지 않는다. RoboDojo에서는 14B VPP2보다 generalization·precision·long-horizon이 낮고, WET-OP zero-shot 성공률도 2.5%라 실제 장기 과학 workflow의 완전 수행에는 큰 간극이 남는다.

# 내가 이해한 핵심

핵심은 미래 이미지 생성 자체보다 **같은 token stream에서 행동의 원인과 결과를 양방향으로 예측하게 한 데이터 조직 방식**이다. 그 표현을 continuous expert가 읽으므로 비싼 명시적 reasoning을 매번 실행하지 않아도 control에 이득이 남는다. 동시에 semantic/multi-step task에서는 reasoning을 켜는 선택지가 있다.

# 다음에 연결해서 읽을 논문

- [SageVLA-D0](https://arxiv.org/abs/2612.02556): 느린 semantic policy와 빠른 force controller의 dual-system 설계
- [$\pi_{0.7}$ 검색](https://arxiv.org/search/?query=pi_0.7&searchtype=all): history·reasoning·visual prediction을 결합하는 비교 계열
- [InternVLA-A1.5](https://arxiv.org/abs/2607.04988): 같은 연구 계열의 이전 VLA
- [OpenWAM 검색](https://arxiv.org/search/?query=OpenWAM&searchtype=all): 동일 robot corpus로 추가 학습한 WAM 비교선
