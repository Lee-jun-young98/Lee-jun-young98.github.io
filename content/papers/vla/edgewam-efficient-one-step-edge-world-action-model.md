---
title: "EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation"
date: 2026-12-08
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Dake Zhong, Choo Sin Wai, Jingye Zhang, Zhifang Liu, Siyao Xiao, Zirong Ding, Yuhong Zhang, Kangjie Chen, Dongbin Zhang, Guorui Song, Guocun Wang, Peng Jiao, Haoqian Wang"
paper: "https://arxiv.org/abs/2612.08581"
code: ""
project: ""
thumbnail: "/papers/assets/vla/edgewam-efficient-one-step-edge-world-action-model/architecture.svg"
---

# 한 줄 요약

EdgeWAM은 video DiT의 앞 16개 block만 남기고 모든 중간 feature를 GDLM으로 모은 뒤 action chunk를 한 번에 복호화해, RoboTwin 2.0 C2C 80.4%를 유지하면서 Jetson Orin NX에서 122 ms·6 GB로 실제 양팔 조작을 실행한다.

# 논문 정보

- 제목: EdgeWAM: An Efficient One-Step World Action Model for Low-Cost Edge Device Manipulation
- 저자: Dake Zhong, Choo Sin Wai, Jingye Zhang, Zhifang Liu, Siyao Xiao, Zirong Ding, Yuhong Zhang, Kangjie Chen, Dongbin Zhang, Guorui Song, Guocun Wang, Peng Jiao, Haoqian Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-05; 2026-12-08 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.08581) · [HTML](https://arxiv.org/html/2612.08581)
- 코드/프로젝트: 논문에서 공개 링크를 확인하지 못함
- 키워드: world action model, edge deployment, one-step action decoding, video DiT, bimanual manipulation, GDLM

# 핵심 아이디어

EdgeWAM은 WAM의 물리 prior를 버리지 않고 **추론에 필요한 계산만 분리**한다. Wan2.2-TI2V-5B의 30개 block 전체는 future video flow matching과 pointmap supervision으로 학습하지만, 배포 시에는 현재 frame을 앞 16개 block에 한 번만 통과시킨다. 인접 layer가 projection·cross-attention·LayerNorm을 공유하는 Grouped Dynamic Layer Mixing(GDLM)이 16개 hidden state를 action feature로 합치고, kinematics-aware MLP가 반복 denoising 없이 action chunk 전체를 한 번에 출력한다.

# VLA 관점에서 중요한 이유

WAM은 video pretraining의 dynamics prior 덕분에 복잡한 양팔 작업에서 강하지만, 거대한 video backbone과 iterative action decoder 때문에 온로봇 배포가 어렵다. EdgeWAM은 action에 필요한 representation이 video rendering에 필요한 깊이와 같지 않음을 보이고, 학습 시 geometry·future supervision을 유지하면서 추론 graph만 얕게 만든다. 즉 VLA/WAM 효율화에서 단순 양자화보다 **학습용 world model과 실행용 policy path를 다르게 설계**하는 방향을 제시한다.

# Robot / Embodied Setting

시뮬레이션은 LIBERO 40개 task, LIBERO-Plus 7개 perturbation setting, RoboTwin 2.0 C2C 50개 task를 사용한다. 실제 환경은 AgileX PiPER 양팔 로봇, 고정 Orbbec Femto Bolt 3인칭 카메라, Jetson Orin NX 16 GB이며 `Bottle to Plate`, `Stack Blocks`, `Pour Water` 세 task를 각각 50 trajectory로 학습하고 20회씩 평가한다. EdgeWAM과 $\pi_{0.5}$ 모두 3-view 입력과 action chunk 32를 사용한다.

# Method

1. **Video-WAM 공동 학습:** multi-view image를 frozen video VAE로 latent화하고 language·proprioception과 함께 Wan2.2 video DiT에 넣는다. 전체 30개 block은 first-frame-causal mask 아래 future-frame flow matching을 학습한다.
2. **Training-only spatial supervision:** 현재 frame에서 pseudo-RGB pointmap을 예측해 shallow representation에 geometry를 주입하지만, pointmap head는 추론 때 제거한다.
3. **Backbone truncation:** 배포 시 noisy future token과 deep 14개 block을 제거하고 clean current-frame token을 처음 16개 block에 한 번만 통과시킨다. 논문 Figure 3에서는 16개 유지가 24개와 비슷하고 8개에서는 성능이 붕괴한다.
4. **GDLM:** 두 인접 block을 한 group으로 묶어 projection·cross-attention·normalization을 공유한다. action query가 각 layer의 current-frame token을 읽고 group feature들을 concat/fusion한다.
5. **Kinematics-aware one-step decoder:** lightweight MLP가 action chunk를 단일 forward로 출력한다. joint-space action loss와 forward-kinematics pose auxiliary loss를 함께 써 joint별 동일 가중치가 end-effector 오차를 제대로 반영하지 못하는 문제를 줄인다.
6. **Edge optimization:** single-frame causal Conv3d를 Conv2d로 접고, VAE와 여섯 policy-core component를 TensorRT FP16으로 변환한 뒤 전체 pipeline을 CUDA Graph로 재사용한다.

아래 그림은 결과 장면보다 **학습 때 30개 block을 쓰고 추론 때 16개만 남기는 비대칭 경로**와 GDLM·one-step decoder의 연결이 이 논문의 기여를 가장 잘 보여 주므로 원 논문 Figure 2를 중심으로 재구성했다.

# 핵심 그림

![다중 시점 영상과 언어·proprioception을 video DiT에 입력하고 학습 시 미래 영상과 pointmap으로 감독한 뒤 추론 시 앞 16개 block, GDLM, one-step decoder만 사용하는 EdgeWAM 구조](/papers/assets/vla/edgewam-efficient-one-step-edge-world-action-model/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.4](https://arxiv.org/html/2612.08581#S3). 캡션: 학습 경로는 30-block video DiT에 future video flow loss와 현재 frame pointmap loss를 적용하지만, 추론 경로는 clean current frame의 앞 16개 hidden state만 GDLM으로 모아 action chunk를 한 번에 출력한다.
>
> 입력은 multi-view RGB, instruction, proprioception이다. Video VAE와 context encoder 뒤 30개 DiT block은 학습에서 dynamics·geometry를 배우며, 추론 시 deep block·future token·pointmap head는 모두 제거된다. GDLM은 인접 layer별 공유 readout으로 여러 깊이의 action 정보를 보존하고, one-step MLP는 forward-kinematics loss로 보정된 joint action chunk를 출력한다. 기존 Fast-WAM이 full backbone과 iterative ActionDiT를 실행하는 것과 달리 EdgeWAM의 실행 path는 `16 blocks → GDLM → 1-step MLP`다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (↑, latency·memory는 ↓) |  EdgeWAM |             비교 기준 |                   차이 | 출처    |
| --------------------------------------------- | -------: | --------------------: | ---------------------: | ------- |
| RoboTwin 2.0 C2C 평균 성공률, H800            |    80.4% |        Fast-WAM 77.8% |                 +2.6%p | Table 1 |
| RoboTwin 2.0 C2C latency, H800                |  26.3 ms |     Fast-WAM 295.6 ms | -269.3 ms (11.2× 빠름) | Table 1 |
| 실제 PiPER 3-task 평균 성공률, Orin NX        |    71.7% |     $\pi_{0.5}$ 76.7% |                 -5.0%p | Table 4 |
| 실제 PiPER latency, Orin NX                   | 122.0 ms | $\pi_{0.5}$ 1044.4 ms |  -922.4 ms (8.6× 빠름) | Table 4 |
| 실제 PiPER peak memory, Orin NX               |   6.0 GB |    $\pi_{0.5}$ 8.1 GB |                -2.1 GB | Table 4 |

Table 1은 text embedding을 미리 계산한 동일 H800 protocol이다. EdgeWAM은 embodied pretraining 없이 Fast-WAM보다 +2.6%p 높고 latency는 295.6→26.3 ms로 줄인다. 실제 Table 4는 두 방법 모두 같은 3-view·chunk 32 조건에서 task당 20회 평가했다. EdgeWAM은 평균 성공률을 5.0%p 내주는 대신 latency를 1044.4→122.0 ms, memory를 8.1→6.0 GB로 낮춘다. 따라서 `8.6×`는 성공률 향상이 아니라 **동일 edge 장치에서의 속도 향상**이다.

# Limitations / Discussion

실제 평가는 단일 PiPER 플랫폼, 세 task, task당 20 trial이라 일반적인 edge 배포를 입증하기에는 좁다. 실제 평균 성공률은 $\pi_{0.5}$보다 5.0%p 낮고 `Bottle to Plate`와 `Stack Blocks`에서 각각 15%p, 10%p 뒤진다. 16-block 절단점은 Wan2.2와 현재 task distribution에 맞춘 경험적 선택이며 다른 backbone에도 그대로 적용되는지는 불명확하다. 저자도 object가 policy 계산 중 계속 움직이는 dynamic manipulation은 향후 과제로 남긴다.

# 내가 이해한 핵심

EdgeWAM의 중요한 관찰은 "world model을 가볍게 만들려면 world modeling 능력 자체를 없앨 필요는 없다"는 것이다. 학습에서는 깊은 video model로 dynamics와 geometry를 주입하고, 실행에서는 그 지식이 일찍 나타나는 hidden state만 읽는다. 핵심 trade-off는 평균 성공률 5%p가 아니라, 온보드 폐루프 제어가 가능한 latency·memory 영역으로 WAM을 옮겼다는 점이다.

# 다음에 연결해서 읽을 논문

- [Fast-WAM](https://arxiv.org/search/?query=Fast-WAM&searchtype=all): EdgeWAM이 full-depth backbone과 iterative action expert를 비교하는 직접 기준
- [UniWAM](https://arxiv.org/search/?query=UniWAM&searchtype=all): 대형 WAM의 성능·계산량 비교
- [$\pi_{0.5}$](https://arxiv.org/search/?query=pi0.5&searchtype=all): 실제 Orin NX 배포에서 사용한 VLA 기준
- [SpikeFlowVLA](https://arxiv.org/abs/2612.00997): 다른 방향의 저전력 flow-matching VLA
