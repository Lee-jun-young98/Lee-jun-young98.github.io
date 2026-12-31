---
title: "VLA 시각 강건성 논문 리뷰 | 같은 크기의 영상 변화가 다른 행동을 만드는 이유"
date: 2026-12-31
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "ICLR 2027 (저자 표기, 학회 결정 확인 필요)"
authors: "Matthew H. Taylor, Hongzhan Yu, Sicun Gao"
paper: "https://arxiv.org/abs/2612.47505v1"
thumbnail: "/papers/assets/vla/robustness-margins-flow-matching/overview.png"
---

_Robustness Margins for Local Visual Perturbations in Vision–Language–Action Policies with Flow Matching_

Matthew H. Taylor, Hongzhan Yu, Sicun Gao · ICLR 2027 채택 표기(저자 원문), 학회 결정 확인 필요 · [논문 PDF](https://arxiv.org/pdf/2612.47505v1) · [OpenReview 제출 기록](https://openreview.net/forum?id=QZ2L5vOWsu)

같은 관측에서 손목 카메라 영상만 바꿨을 때, $\pi_{0.5}$가 생성하는 행동 묶음의 분포가 얼마나 달라지는지 추정한 논문이다. 작은 교란에서는 변화 방향을 반영한 상한 추정치가 실측 분포 거리를 잘 따라갔다. 큰 교란에서는 행동이 거의 그대로여도 수치 상한이 크게 불어났다.

## 1. 검은 그릇을 집기 직전의 손목 영상

로봇이 접시와 라메킨 사이에 놓인 검은 그릇을 집으려 한다. 손목 화면에 작은 노이즈 패치가 생긴 경우와 화면 전체의 대비가 바뀐 경우를 비교해 보자. 저자들은 두 교란이 VLM 내부 조건 표현을 같은 크기만큼 바꾸도록 강도를 맞췄다. 그런데 정책의 행동 분포가 이동한 거리는 각각 1.2와 0.20이었다. 변화량은 정규화된 행동 좌표에서 잰 값이다. 조건 표현의 변화량은 같았는데 로봇이 받을 행동은 왜 다르게 흔들렸을까?

정책은 카메라를 한 번 읽고 여러 제어 시점의 명령을 생성한다. 다음 관측을 읽기 전까지는 그중 앞부분을 실행하므로 영상의 작은 변화도 여러 명령에 묶여 들어갈 수 있다. 게다가 동일한 관측에서도 초기 노이즈가 다르면 여러 행동이 나올 수 있다. 저자들은 장면을 고정한 뒤 영상 교란이 행동 생성의 각 단계를 어떻게 거치는지 추적한다. 조건 변화의 크기와 함께 방향까지 알면 행동 분포의 이동을 더 좁게 제한할 수 있다는 가설이다.

## 2. 연속 행동을 샘플링하는 정책

Diffusion Policy는 관측을 조건으로 여러 시점의 연속 행동을 함께 생성하고 일부를 실행한 뒤 새 관측에서 다시 계획한다. $\pi_{0.5}$도 연속 행동 묶음을 생성하며 별도의 Action Expert가 학습한 속도장과 초기 노이즈를 사용한다. 원래 $\pi_{0.5}$의 사전학습은 로봇과 웹 데이터를 섞고 이산 행동 토큰과 언어 예측으로 VLM을 학습한다. 연속 행동을 담당하는 전문가에는 flow matching 손실을 적용한다. 원 논문의 후속 학습은 선별된 로봇 시연을 사용한다. 이번 강건성 논문은 LIBERO에 이미 미세조정된 체크포인트를 고정하고 샘플링 단계의 민감도를 재는 연구다. [Diffusion Policy §3](https://arxiv.org/html/2303.04137v5) · [$\pi_{0.5}$ §IV](https://arxiv.org/html/2504.16054#S4) · [분석에 사용한 체크포인트](https://huggingface.co/lerobot/pi05_libero_finetuned_v044)

Flow matching에 쓰이는 시간은 행동이 실행되는 시간과 별개다. 원문 식 (1)–(2)의 표준 설명에서 $x$는 정답 행동 묶음, $z_0$는 초기 노이즈, $t$는 노이즈와 정답 사이의 보간 위치다. 아래 두 식 사이에서 $z_t$의 $t$에 대한 변화율은 $x-z_0$다. 학습은 그 변화율을 조건 $c$에 따라 맞히는 회귀 문제가 된다. 부록 A.6에 따르면 실제 $\pi_{0.5}$는 학습 시각에 비균등 분포를 쓴다.

$$
z_t=(1-t)z_0+tx,\qquad
\mathcal L_{\mathrm{CFM}}=\mathbb E\big[\|u_t^\theta(z_t\mid c)-(x-z_0)\|_2^2\big].
$$

## 3. 영상의 변화가 행동 묶음에 들어가는 경로

관측 $o=(I_{1:M},\ell,q)$에는 카메라 영상 $I_{1:M}$, 언어 지시 $\ell$, 로봇 고유수용감각 $q$가 들어간다. VLM이 이를 층별 key-value 표현 $c$로 바꾸면 Action Expert는 이를 참조해 각 단계의 속도를 계산한다. 손목 영상만 바꿔 다시 실행한 VLM이 $c'=c+\Delta c$를 만든다. Figure 1의 갈라지는 두 선은 이 조건 차이가 행동 생성에 미치는 효과다.

![같은 가우시안 노이즈에서 출발하는 깨끗한 흐름과 교란 흐름, 교란 경로의 1차 예측을 둘러싼 초록색 범위, 최종 행동 묶음](/papers/assets/vla/robustness-margins-flow-matching/overview.png)

_Figure 1. 동일한 노이즈가 두 조건에서 서로 다른 행동으로 바뀐다. [원문 p. 2](https://arxiv.org/pdf/2612.47505v1#page=2) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · arXiv 원본 PNG, 무변경._

가로축은 노이즈 제거 시간이다. 아래 경로는 깨끗한 영상의 조건 $c$, 위 경로는 교란 영상의 조건 $c'$를 사용한다. 노란 점선은 위 경로의 1차 예측이며 초록색 영역은 예측 오차를 제한한다. 맨 오른쪽의 $P_N,Q_N$은 생성한 전체 묶음의 분포다. 실제로 실행할 행동은 $a=Sz_N$처럼 선택 연산 $S$를 적용해 얻는다. LIBERO 분석에서 전체 출력은 $50\times32$였고 $S$는 앞 10시점의 7개 좌표를 골랐다. 본문과 부록에서 수행한 Euler 적분 10단계는 출력에서 고르는 10개 제어 시점과 별개다. [부록 A.2.1 p. 15](https://arxiv.org/pdf/2612.47505v1#page=15)

### 깨끗한 궤적에서 변화율을 읽는다

아래는 원문 식 (3)과 (8)이다. 한 단계의 폭은 $h=1/N$, $u^\theta$는 학습한 속도장, $\delta_k=z'_k-z_k$는 단계 $k$의 상태 차이다. 두 경로가 노이즈를 공유하므로 $\delta_0=0$이다.

$$
\psi_k(z\mid c)=z+h\,u^\theta_{t_k}(z\mid c),\qquad
\delta_{k+1}=J^z_k\delta_k+J^c_k\Delta c+e_k .
$$

$J^c_k$는 그 단계에서 조건 차이 $\Delta c$가 얼마만큼 새로 들어오는지를 나타낸다. $J^z_k$는 이미 생긴 상태 차이가 다음 단계로 얼마나 전달되는지 정한다. 두 Jacobian은 모두 깨끗한 궤적 위에서 구한다. 방향이 다른 두 $\Delta c$는 같은 길이여도 $J^c_k$를 통과한 뒤 크기와 방향이 달라질 수 있다. 뒤쪽 단계에서 $J^z_k$가 앞에서 생긴 차이를 더 키우거나 줄일 수도 있다. 비선형 잔차 $e_k$를 빼고 이 계산을 반복하면 원문 식 (13)의 1차 예측 $\hat\delta_k$가 된다.

### 비선형 오차를 감싸는 반경

저자들은 깨끗한 상태에서 교란 상태 후보까지 잇는 선분을 생각한다. 후보는 $\hat\delta_k$ 주위 반경 $r_k$ 안에 두고 조건 방향은 관측한 $\Delta c$로 고정한다. 이 선분들을 따라 상태와 조건을 함께 바꿀 때 생기는 방향 이차미분의 최대 크기가 $M_k(r_k)$다. 원문 식 (15)의 갱신은 다음과 같다.

$$
r_0=0,\qquad
r_{k+1}=\|J^z_k\|_{\mathrm{op}}r_k+\frac h2 M_k(r_k).
$$

첫 항은 기존 오차가 한 단계에서 증폭될 수 있는 양이다. 둘째 항은 그 단계의 곡률 때문에 새로 허용하는 오차다. 실제 교란 상태가 현재 반경 안에 있으면 Taylor 나머지 정리로 다음 단계에서도 반경 안에 있음을 보인다. 부록 A.1.1의 증명은 여기에 속도장의 국소적인 2회 연속 미분 가능성과 유한한 곡률, 상태 분포의 유한한 2차 모멘트를 가정한다. 주 분석은 교란 영상의 VLM 출력까지 직접 계산한다. 영상 입력에서 조건 변화까지 선형화하는 부록 A.7의 경우에는 조건 방향 자체의 오차도 따로 제한한다. [원문 pp. 4–5](https://arxiv.org/pdf/2612.47505v1#page=4) · [부록 A.7 p. 26](https://arxiv.org/pdf/2612.47505v1#page=26)

### 행동 분포가 이동할 수 있는 거리

$W_2(P,Q)$는 깨끗한 분포 $P$에서 교란 분포 $Q$로 확률 질량을 옮길 때 가능한 최소 제곱 이동 비용의 제곱근이다. 같은 초기 노이즈로 나온 행동끼리 짝짓는 방법도 가능한 수송 계획이다. 그 짝에서 계산한 RMS는 최적 짝짓기의 거리보다 작을 수 없다. 정리 1은 쌍별 이동을 1차 예측과 잔차로 나누고 각 잔차가 끝까지 전파되는 크기를 합한다. 아래는 식 (17)에 §4.3의 실행 좌표 선택 $S$를 적용한 형태다. $T_{N,j+1}$은 $j+1$부터 최종 단계까지 이어지는 상태 Jacobian의 곱이다. 기댓값은 공유 초기 노이즈에 대해 취한다.

$$
W_2(P,Q)\le B=
\big(\mathbb E\|S\hat\delta_N\|_F^2\big)^{1/2}
+\frac h2\left[\mathbb E\left(\sum_{j=0}^{N-1}
\|ST_{N,j+1}\|_{\mathrm{op}}\,M_j(r_j)\right)^2\right]^{1/2}.
$$

기준 영상에서 흔히 나오는 행동의 영역을 $A_\tau$라고 하자. 영역 안의 행동이 경계에서 멀수록 바깥으로 옮기는 데 비용이 많이 든다. 영역 바깥까지의 거리를 $d(a)$라고 하면 원문 식 (21)은 아래처럼 전체 수송 예산 $B^2$를 영역 안에 남는 확률의 하한으로 바꾼다. $\lambda$를 조절하며 가장 높은 하한을 찾는다.

$$
Q(A_\tau)\ge \sup_{\lambda\ge0}
\left\{\mathbb E_{a\sim P}\big[\min(1,\lambda d(a)^2)\big]-\lambda B^2\right\}.
$$

따름정리 1은 1차 예측의 평균 $m=\mathbb E[S\hat\delta_N]$만큼 이동하는 성분을 따로 반영한다. 영역 경계까지의 거리를 $d(a+m)$에서 다시 재고 수송 예산에는 평균 이동을 뺀 잔차 상한 $b^2$를 쓴다. 행동 묶음이 대체로 한 방향으로 움직일 때 전체 이동 비용을 최악의 방향에 모두 쓸 수 있다고 가정하는 것보다 덜 보수적이다. 논문은 냄비나 그릇에 닿는지 같은 물리 상태 대신 깨끗한 행동의 주성분 밀도로 $A_\tau$를 정했다. [원문 §4.3 pp. 6–7](https://arxiv.org/pdf/2612.47505v1#page=6)

## 4. 검은 그릇과 크림치즈에서 달라진 순서

저자들은 언어 지시와 로봇 상태를 고정한 두 LIBERO 관측을 썼다. Spatial의 검은 그릇은 접시 위로 옮기는 과제이며 Object의 크림치즈는 바구니에 넣는 과제다. 두 관측은 시뮬레이션에서 각각 20, 10 환경 스텝을 지난 시점이다. LIBERO는 시뮬레이션에서 Panda 로봇 팔을 사용한다. 등각 카메라와 손목 카메라 영상은 $224\times224$로 전처리했고 주 실험에서는 등각 카메라를 고정했다. 밝기와 대비는 손목 영상 전체에 적용하고 나머지 네 교란은 $28\times28$ 패치에 적용했다. [원문 §5 p. 7](https://arxiv.org/pdf/2612.47505v1#page=7) · [부록 A.5 p. 25](https://arxiv.org/pdf/2612.47505v1#page=25) · [LIBERO 공식 로봇 모델](https://github.com/Lifelong-Robot-Learning/LIBERO/blob/master/libero/libero/envs/robots/on_the_ground_panda.py)

![위쪽 검은 그릇과 아래쪽 크림치즈의 손목 영상. 조건 변화 크기 250과 500에서 밝기, 대비, 패치 노이즈, 흐림, 채도, 왜곡을 나란히 비교한다.](/papers/assets/vla/robustness-margins-flow-matching/perturbations.png)

_Figure 2. 두 관측에 적용한 여섯 가지 교란. [원문 p. 7](https://arxiv.org/pdf/2612.47505v1#page=7) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · arXiv 원본 PNG, 무변경._

행은 관측과 조건 변화 크기를 나타낸다. 같은 행에서 교란 전후의 VLM 출력 차이는 비슷하지만 픽셀 변화의 모양과 위치는 다르다. 그림의 점선 사각형은 패치의 범위다. 아래 표의 수치는 Table 1에서 가져왔다. 경험적 $W_2$는 양쪽의 행동 샘플을 최적으로 짝지어 계산했다.

| 고정 관측 | $\|\Delta c\|_F$ | 손목 교란   | 경험적 $W_2$ | 정리 1 수치 추정 |
| --------- | ---------------: | ----------- | -----------: | ---------------: |
| 검은 그릇 |              100 | 대비        |        0.051 |            0.058 |
| 검은 그릇 |              100 | 패치 노이즈 |        0.041 |            0.044 |
| 검은 그릇 |              500 | 대비        |         0.20 |             0.69 |
| 검은 그릇 |              500 | 패치 노이즈 |          1.2 |              1.6 |
| 크림치즈  |              500 | 대비        |         0.54 |              6.0 |
| 크림치즈  |              500 | 패치 노이즈 |         0.25 |              1.1 |
| 크림치즈  |              500 | 패치 채도   |         0.12 |               79 |
| 크림치즈  |              500 | 패치 왜곡   |         0.18 |              120 |

_Table 1 발췌. 거리 단위는 정규화 행동 좌표의 Frobenius 노름. [원문 p. 9](https://arxiv.org/pdf/2612.47505v1#page=9) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 비교 행을 골라 텍스트 표로 옮김._

검은 그릇에서는 크기 500의 패치 노이즈가 대비 교란보다 약 6배 큰 이동을 일으켰다. 표의 반올림 값으로 계산한 비율이다. 같은 크기의 크림치즈 사례에서는 대비가 패치 노이즈보다 크게 움직였다. 이 비교는 장면마다 정책이 민감한 방향이 달라질 수 있음을 보여준다. 패치 왜곡이 만든 0.18의 이동에 수치 상한 120이 붙은 경우에는 상한의 해석이 달라진다. 그 값은 실제 행동의 이동 크기나 위험 순위로 쓰기엔 느슨하다.

![검은 그릇의 교란 여섯 종류에서 조건 변화 크기가 커질 때 실측 W2, 공유 노이즈 쌍 RMS, 정리 1 추정값을 비교한 그래프](/papers/assets/vla/robustness-margins-flow-matching/wasserstein.png)

_Figure 3. 검은 그릇 관측에서 교란 크기별 행동 분포 이동. [원문 p. 8](https://arxiv.org/pdf/2612.47505v1#page=8) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · PDF 그래프 영역만 발췌해 PNG로 변환._

가로축은 조건 변화의 Frobenius 노름, 세로축은 실행 행동의 이동 거리다. 범례의 경험적 $W_2$는 최적 짝짓기, paired RMS는 공유 노이즈의 짝을 고정한 값, Theorem 1은 곡률을 이용한 추정치다. 작은 크기에서는 세 곡선이 가깝다. 큰 크기에서 패치 채도와 왜곡의 추정치가 크게 벌어지는 모습이 보인다. Figure 3에 신뢰구간은 표시되지 않았다. 부록의 계산은 1차 항에 노이즈 128개, 경험적 $W_2$의 최적 짝짓기에 양쪽 512개 샘플을 사용했다. 유한 표본과 탐색 근사가 들어가므로 세 값의 순서까지 항상 보장하는 실험은 아니다. [부록 A.2.1 p. 17](https://arxiv.org/pdf/2612.47505v1#page=17) · [전체 수치 Table 9](https://arxiv.org/pdf/2612.47505v1#page=28)

### 교란 방향을 모를 때 커지는 추정치

곡률 비교 실험에서는 두 카메라에 전역 교란을 주었다. 같은 조건 아래 네 가지 곡률 계산을 비교한다. 제안 방식은 조건 방향을 측정하고 상태 변화 방향을 반경 안에서 탐색한다. 오라클은 실제 교란 궤적으로 상태 방향을 얻는다. 나머지 둘은 깨끗한 상태에서 상태 방향만 또는 상태와 조건의 결합 방향을 더 넓게 탐색한다.

![밝기, 픽셀 노이즈, 대비, 줌, 가우시안 흐림, 채도에 대해 로그 축에서 네 곡률 계산과 경험적 W2를 비교한 그래프](/papers/assets/vla/robustness-margins-flow-matching/curvature.png)

_Figure 4. 같은 전역 교란에서 곡률 계산에 남겨 둔 방향 정보의 차이. [원문 p. 9](https://arxiv.org/pdf/2612.47505v1#page=9) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · PDF 그래프 영역만 발췌해 PNG로 변환._

가로축은 조건 변화 크기고 세로축은 정규화 행동 거리다. 두 축 모두 로그 눈금이다. 경험적 $W_2$에 정리 1과 실제 방향 오라클이 가까운 구간은 주로 왼쪽에 있다. 상태 또는 결합 방향을 제한하지 않은 추정치는 크기가 늘면서 더 빠르게 높아진다. 오라클도 잔차의 크기와 전파를 각각 상계하므로 측정 거리보다 여유가 생긴다. 이 그래프에도 신뢰구간은 없다. 부록 Table 5는 정리의 반경을 유한 탐색으로 근사하자 허용 오차 $10^{-5}$를 넘는 사례가 8,640건 중 6건 있었다고 기록한다. 모두 조건 크기 10 또는 25의 중간 생성 단계였다. 오라클과 가깝다는 결과와 이러한 반경 초과는 함께 읽어야 한다. 어느 경우든 수치 추정은 정리의 가정을 충족하는 정확한 상한을 계산한 값과 구별된다. [부록 A.2.3 p. 20](https://arxiv.org/pdf/2612.47505v1#page=20)

## 5. 94.4%가 뜻하는 범위

저자들은 작은 밝기 교란에서 깨끗한 행동이 대체로 모여 있던 밀도 영역에 교란 행동이 얼마나 남는지 잰다. Figure 5의 회색 영역과 점에는 행동을 주성분 공간으로 투영한 결과가 담겼다.

![밝기 교란 전후의 행동을 PC1, PC2, PC3 평면 조합에 표시하고 깨끗한 행동의 밀도 영역 경계를 그린 산점도](/papers/assets/vla/robustness-margins-flow-matching/retention.png)

_Figure 5. 밝기 교란 후 관측된 영역 잔류율 94.4%와 이동을 보정한 수치 하한 82%. [원문 p. 10](https://arxiv.org/pdf/2612.47505v1#page=10) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · arXiv 원본 PNG, 무변경._

그림의 세 패널에는 $P$와 $Q$에서 뽑은 점과 영역 $A_\tau$가 주성분 두 축씩 표시된다. 실제 영역을 정한 것은 깨끗한 행동 분산의 64.3%를 설명하는 주성분 5개다. 부록 A.4에서 PCA와 밀도 적합, 95% 기준점 보정, 평가에 깨끗한 행동 샘플 2,048개씩 서로 다른 집합을 사용한다. 관측된 94.4%는 밝기를 바꾼 카메라 조건에서 이 영역에 남은 샘플 비율이다. 하한 추정치 82%는 수송 예산과 경계 거리를 대입해 얻은 값이다. 모집단 신뢰구간이나 물체를 성공적으로 집을 확률로 해석할 근거는 없다. [부록 A.4 pp. 24–25](https://arxiv.org/pdf/2612.47505v1#page=24)

![양쪽 카메라를 교란한 여섯 조건에서 가로축 조건 이동 크기, 세로축 행동 잔류율과 세 하한 추정치를 표시한 그래프](/papers/assets/vla/robustness-margins-flow-matching/retention-ablation.png)

_Figure 12. 큰 교란에서 평균 이동 보정이 유효한 경우와 하한이 0으로 떨어지는 경우. [원문 p. 26](https://arxiv.org/pdf/2612.47505v1#page=26) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · PDF 그래프 영역만 발췌해 PNG로 변환._

Figure 12는 별도의 두 카메라 전역 교란에서 주성분 3개를 쓴다. 가로축은 로그 눈금의 조건 변화 크기, 세로축은 영역 잔류율의 백분율이다. 범례는 깨끗한 기준치, Monte Carlo 관측치, 보정 전후 하한, 실측 잔차 $W_2$를 대입한 비교선을 구분한다. 신뢰구간은 표시하지 않았다. Table 10에서 크기 253인 대비 교란의 실제 잔류율은 95.0%였고 보정으로 수치 하한이 0.0%에서 51.4%로 높아졌다. 51.4%p의 차이는 하한 추정 방식 사이의 차이다. 크기 254의 가우시안 흐림에서는 95.1%가 영역에 남았는데 두 방식의 하한이 모두 0.0%였다. 이때 0은 해당 수송 예산과 영역 경계 거리로 얻은 하한이 자명한 값에 그쳤음을 의미한다. [Table 10 p. 28](https://arxiv.org/pdf/2612.47505v1#page=28)

## 6. 실제 센서 영상으로 확인한 것

DROID 부록은 실제 로봇이 수건을 보는 장면을 가져와 DROID에 미세조정된 $\pi_{0.5}$로 분석했다. DROID 수집 장비는 Franka Panda 7자유도 팔, 외부 Zed 2 카메라, 손목 Zed Mini 카메라로 구성된다. [DROID 원문 §III-A](https://arxiv.org/html/2403.12945#S3.SS1) 기록된 관측 하나에서 생성한 행동 묶음의 15시점과 정규화 좌표 8개를 모두 사용했다. LIBERO와 행동 선택 범위가 다르므로 두 데이터셋의 거리 절댓값을 직접 견주는 데에는 한계가 있다.

![DROID 수건 관측의 외부 카메라와 손목 카메라 영상 및 손목 영상에 밝기, 대비와 네 가지 패치 교란을 적용한 모습](/papers/assets/vla/robustness-margins-flow-matching/droid-observation.png)

_Figure 10. 실제 수건 장면의 두 카메라와 손목 영상 교란 예시. [원문 p. 23](https://arxiv.org/pdf/2612.47505v1#page=23) · Matthew H. Taylor, Hongzhan Yu, Sicun Gao · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · arXiv 원본 PNG, 무변경._

Table 8에서 크기 250의 패치 흐림은 실측 $W_2$가 0.03320, 추정 상한이 0.03991이었다. 같은 장면의 전체 밝기 교란은 각각 0.06595와 0.11630이었다. 같은 크기의 교란이 서로 다른 이동을 만들고 상한의 여유도 달라진다는 것을 실제 센서 영상에서도 관찰했다. 이 실험의 증거 범위는 단일 관측과 별도 체크포인트에서 뽑은 행동까지다. 그 행동을 실행했을 때 수건이 어떻게 움직일지는 측정하지 않았다. [부록 A.3와 Table 8 pp. 22–24](https://arxiv.org/pdf/2612.47505v1#page=22)

제어에서는 재관측 사이에 실제로 내보내는 행동이 중요하다. 그릇을 들어 올리는 동안 손목 영상의 일부가 가려지면 다음 영상이 들어오기 전에 실행된 작은 오차도 그립 위치에 영향을 줄 수 있다. 이 분석은 그 시점의 좌표 이동을 진단하는 데 도움이 된다. 이후 접촉이나 카메라 자세 변화로 달라진 관측에서 다시 정책이 어떻게 반응할지는 폐루프 평가의 몫이다. 또한 Table 2의 RTX 5090에서 10회 power iteration에 든 1.40초는 10단계 궤적의 Jacobian 노름 추정 비용이다. 명시적 Jacobian과 SVD의 47.0초와 비교하는 값이며 정책의 이미지-행동 응답 시간으로 옮겨 읽을 수 없다. [부록 A.2.2 p. 18](https://arxiv.org/pdf/2612.47505v1#page=18)

## 결론

검은 그릇 앞에서 손목 영상의 노이즈와 대비를 같은 크기로 맞춰도 행동 분포 이동은 달랐다. 두 영상 교란이 VLM 조건을 서로 다른 방향으로 밀었다. Action Expert의 단계별 민감도가 그 차이를 증폭하는 정도도 달랐다. 국소적인 변화에서는 그 방향을 추적한 수치 상한이 경험적 거리에 가까웠다. 큰 교란에서는 탐색으로 계산한 곡률 항이 크게 늘어 예측이 둔해졌다. 논문의 정리는 고정 관측에서 한 번 생성한 행동 묶음을 다룬다. 카메라 관측이 계속 바뀌는 동안 로봇이 그릇을 집어 접시에 내려놓을 수 있는지는 여기서 잰 거리나 잔류율과 별도의 질문으로 남는다.

## 참고 문헌

- Taylor, Yu, Gao. _Robustness Margins for Local Visual Perturbations in Vision–Language–Action Policies with Flow Matching_. 본문과 부록, 원본 도판 및 라이선스. [arXiv HTML](https://arxiv.org/html/2612.47505v1) · [PDF](https://arxiv.org/pdf/2612.47505v1)
- Physical Intelligence. $\pi_{0.5}$: a Vision-Language-Action Model with Open-World Generalization. §IV의 학습 목표와 Action Expert. [원문](https://arxiv.org/html/2504.16054#S4)
- Chi et al. _Diffusion Policy_. 조건부 행동 생성과 이동 지평 제어. [원문](https://arxiv.org/html/2303.04137v5)
- Liu et al. _LIBERO_. 언어 조건 로봇 조작 벤치마크와 과제 구성. [원문](https://arxiv.org/abs/2306.03310)
- Blanchet and Murthy. _Quantifying Distributional Model Risk via Optimal Transport_. 수송 예산 아래의 최악 확률 계산. [원문](https://arxiv.org/abs/1604.01446)
