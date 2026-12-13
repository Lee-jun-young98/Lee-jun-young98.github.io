---
title: "MiDiVLA: Multi-Scale Decoupled Latent Actions from Internet Videos"
date: 2026-12-13
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, Shuigen Wang, Qinglin Liu, Chenyang Wang, Shengping Zhang, Xiangyang Ji"
paper: "https://arxiv.org/abs/2612.16918"
code: ""
project: "https://weiyu0726.github.io/midivla/"
thumbnail: "/papers/assets/vla/midivla-multiscale-decoupled-latent-actions/architecture.svg"
---

# 한 줄 요약

MiDiVLA는 Internet video 변화량을 coarse action bottleneck과 fine appearance context로 분리해 latent action pseudo-label을 만들며, EgoDex pretraining 후 SimplerEnv 성공률을 LAPA의 52.1%에서 64.6%로, 실제 Franka 4-task 평균을 38.7%에서 61.7%로 높인다.

# 논문 정보

- 제목: MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos
- 저자: Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, Shuigen Wang, Qinglin Liu, Chenyang Wang, Shengping Zhang, Xiangyang Ji
- 발표: 확인 필요 (arXiv v1, 2026-12-10)
- 링크: [arXiv](https://arxiv.org/abs/2612.16918) · [HTML](https://arxiv.org/html/2612.16918)
- 코드/프로젝트: [프로젝트 페이지](https://weiyu0726.github.io/midivla/) · 코드 공개 확인 필요
- 키워드: latent action, Internet video pretraining, multi-scale residual quantization, action bottleneck, temporal composition, SimplerEnv

# 핵심 아이디어

video의 다음 frame을 복원해 latent action을 배우면 실제 motion뿐 아니라 texture·조명·배경 변화까지 action token에 섞인다. MiDiVLA는 coarse-to-fine residual quantization에서 가장 거친 첫 scale만 action bottleneck으로 지정한다. 첫 scale을 noise로 망가뜨렸을 때 decoder가 미래가 아니라 현재 frame으로 되돌아가게 학습해 transition 정보가 이 scale에 모이도록 하고, finer scale은 appearance/context residual을 담당시킨다. 인접한 두 coarse action을 더해 두 step 뒤를 예측하는 composition loss도 사용한다.

# VLA 관점에서 중요한 이유

이 접근은 외부 hand tracker, optical flow, robot action label 없이 web video에서 VLA supervision을 만든다. 단일-scale tokenizer가 “움직임처럼 보이는 모든 변화”를 action으로 흡수하는 문제를 architecture와 loss로 직접 제어한다. 또한 learned world model 전체를 deployment에 가져가지 않고 first-scale discrete index만 pseudo action label로 추출한 뒤, 실제 control은 소량 robot trajectory로 executable head를 붙인다.

# Robot / Embodied Setting

dynamics pretraining은 Something-Something V2 220K clips, EgoDex 829 hours, BridgeData V2 60K+ trajectories의 RGB만 사용한다. representation은 11 robot platforms를 포함하는 LARY에서 평가한다. policy 평가는 SimplerEnv의 Stack Green Block on Yellow, Carrot to Plate, Spoon to Towel, Eggplant to Basket 네 tasks와 Franka Research 3의 네 실제 tasks다. 실제 평가는 method당 3 seeds × task당 25 rollouts로 총 300 trials다.

# Method

1. **Multi-scale IDM/FDM:** frame pair $(S_x,S_{x+t})$를 inverse dynamics encoder가 transition feature로 만들고, shared codebook의 3×3, 4×4, 5×5 residual quantization으로 50 tokens를 만든다. FDM은 $S_x$와 이 hierarchy로 미래 frame을 복원한다.
2. **First-scale degeneration:** 3×3 first-scale pre-quantized feature에 variance-matched noise를 0.9 비율로 넣은 branch는 미래가 아니라 $S_x$를 복원한다. 이 scale이 없으면 transition이 사라지도록 하여 $a_{x,t}=r^{(1)}_{x,t}$를 action bottleneck으로 만든다.
3. **Temporal composition:** 연속 transition의 first-scale embedding을 $\tilde a_{x,2t}=a_{x,t}+a_{x+t,t}$로 더해 $S_{x+2t}$를 예측한다. appearance context는 첫 transition의 finer scales만 써서 두 번째 target의 shortcut을 막는다.
4. **Internet-video VLA pretraining:** trained IDM이 video에 붙인 first-scale code index만 pseudo action token으로 남긴다. visual/instruction token 뒤에서 action position만 autoregressive loss로 학습한다.
5. **Robot adaptation:** 소량의 low-level action trajectory로 executable action head와 전체 model을 fine-tune하고 latent-action head는 auxiliary supervision으로 유지한다.

아래 그림을 고른 이유는 latent action tokenizer 학습, pseudo-label 추출, VLA pretraining, 실제 robot action adaptation이라는 서로 다른 세 단계와 학습/추론 차이를 한 장에서 연결하기 때문이다.

# 핵심 그림

![Internet video frame pair를 multi-scale action과 context로 분해하고 coarse token으로 VLA를 pretrain한 뒤 robot action head를 학습하는 MiDiVLA 구조](/papers/assets/vla/midivla-multiscale-decoupled-latent-actions/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 4–5, §IV-A–E, Equations 4–15](https://arxiv.org/html/2612.16918#S4). 캡션: dynamics model은 first coarse scale을 action bottleneck으로 만들고 finer scales에 appearance context를 남긴다. video annotation 때는 coarse code만 추출해 VLA action target으로 쓰며, robot adaptation에서 executable head를 붙인다.
>
> Step 1 학습에서는 main reconstruction, corrupted-first-scale degeneration, adjacent-action composition이 shared FDM을 함께 훈련한다. Step 2에서는 dynamics decoder와 fine context를 버리고 first-scale discrete token만 Internet-video pseudo-label로 사용한다. Step 3에서는 실제 robot trajectory가 latent representation을 low-level command에 연결한다. appearance를 분리하는 tokenizer 학습과 실행 policy 학습을 분리한 점이 단일-scale latent-action pretraining과의 핵심 차이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                        | MiDiVLA |              비교 기준 |     차이 | 출처      |
| -------------------------------------------------------- | ------: | ---------------------: | -------: | --------- |
| EgoDex pretrain, SimplerEnv 4-task 성공률 (%, ↑)         |    64.6 |              LAPA 52.1 |  +12.5%p | Table IV  |
| EgoDex pretrain, SimplerEnv 성공률 (%, ↑)                |    64.6 |            UniVLA 57.3 |   +7.3%p | Table IV  |
| 실제 Franka 4-task 평균 성공률 (%, ↑), 300 trials/method |    61.7 |              LAPA 38.7 |  +23.0%p | Figure 9  |
| 실제 Franka 4-task 평균 성공률 (%, ↑)                    |    61.7 |            UniVLA 49.3 |  +12.4%p | Figure 9  |
| LARY Composite Robot 분류 정확도 (%, ↑)                  |   55.45 | best General LAM 34.19 | +21.26%p | Table I   |
| LARY VLABench stride 5/15/30 평균 MSE (↓)                |    0.34 |           villa-X 0.69 |    -0.35 | Table III |

실제 task별 MiDiVLA/LAPA 성공률은 Carrot 73.3/45.3%, Boxes 82.7/54.7%, Cups 36.0/12.0%, Fruits 54.7/42.7%로 모두 높다. 다만 LARY Composite Human에서는 MiDiVLA 46.71%가 frozen large visual backbone을 쓰는 LAPA-DINOv3 64.19%보다 낮고, 물리 MSE도 CALVIN 0.54와 VLABench 0.32에서 일부 General LAM보다 뒤진다. 따라서 모든 representation metric의 절대 최선이라기보다 robot-centric transfer에서 강점이 뚜렷하다.

# Limitations / Discussion

first-scale action localization은 degeneration loss와 perturbation sensitivity로 뒷받침되지만 완전한 disentanglement 보장은 아니다. action composition은 quantized embedding의 단순 덧셈이라는 설계 가정이며 codebook geometry에서 유도되지 않았다. 실제 Stack Cups가 36.0%에 머물러 tokenizer temporal stride가 정밀 contact alignment를 제한한다. web-video pretraining 후에도 executable control에는 low-level robot action이 있는 trajectory와 end-to-end fine-tuning이 필요하다. 실제 평가는 하나의 Franka embodiment와 네 tasks에 한정된다.

# 내가 이해한 핵심

MiDiVLA의 핵심은 latent action의 크기를 줄이는 것이 아니라 **action이 빠져나갈 우회로를 없애는 위치**를 고른 것이다. 가장 앞선 coarse scale은 이전 residual path가 없기 때문에, 여기를 망가뜨렸을 때 변화가 사라지게 만들면 finer scale이 motion을 대신 담기 어려워진다.

# 다음에 연결해서 읽을 논문

- [LAPA](https://arxiv.org/abs/2410.11758): Internet video에서 단일-scale latent action을 추출하는 직접 baseline
- [UniVLA](https://arxiv.org/search/?query=UniVLA&searchtype=all): language-conditioned latent action pretraining 비교축
- [DOLA](https://arxiv.org/abs/2612.06391): observation delta만으로 appearance leakage를 줄이는 latent-action 접근
- [GALA](https://arxiv.org/abs/2609.21948): geometry-aware latent action으로 embodiment transfer를 다루는 방법
