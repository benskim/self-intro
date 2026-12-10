---
title: "Montero-Manso & Hyndman 2021: global model과 local model"
description: "서로 다른 시계열에 함수 하나를 쓰는 global model이 왜 local model보다 잘 맞는지, 논문의 논리를 한 줄기로 다시 정리했다."
date: "2026-11-09"
categories: [수요 예측]
toc: true
---

원문: Montero-Manso P, Hyndman RJ. Principles and Algorithms for Forecasting Groups of Time Series: Locality and Globality. Monash University Working Paper 45/20 (2020년 12월판). 학술지 게재본: International Journal of Forecasting 37(4), 2021. [doi.org/10.1016/j.ijforecast.2021.03.004](https://doi.org/10.1016/j.ijforecast.2021.03.004). 이 글은 워킹페이퍼판을 읽고 정리했고, 그림은 워킹페이퍼에서 가져왔다.

## 한 줄 요약

**global model은 local model보다 표현력이 모자라지 않고, 계열이 많을수록 overfitting에 강하다. 그래서 global model은 local보다 complexity를 높여도 된다.** 논문의 나머지는 이 문장의 근거와, complexity를 높이는 방법별 실험이다.

## 논리 정리

논문은 명제 두 개를 따로 증명하고, 두 번째 명제의 경계 식에서 나온 결과를 '원칙'으로 나열해 산만해 보인다. 하나의 질문에서 시작해 정리하면 다음과 같다.

| 단계 | 주장 | 근거 | 확인한 실험 |
| --- | --- | --- | --- |
| 질문 | 서로 다른 계열에 함수 하나를 쓰는 global model이 왜 잘 맞나 | M4 등에서 heterogeneous 계열 묶음에서도 global이 잘 됐다는 기존 결과 | — |
| ① 표현력 | global은 local이 낼 수 있는 예측을 모두 낼 수 있다. 계열끼리 비슷할 필요가 없다 | 명제 1 | — |
| ② 일반화 | 계열 묶음 전체로 보면 local의 complexity는 계열 수만큼 곱해지고, global은 하나뿐이다 | 명제 2 (generalization bound) | 그림 4: local은 in-sample error가 작지만 overfitting한다 |
| ③ 설계 원칙 | 그래서 global은 complexity를 높여도 된다. 높이는 방법은 세 가지다 | 명제 2의 complexity 항 | 아래 세 줄 |
| ③-1 model class | 선형 → 다항식·deep network | $\lvert J\rvert$를 키움 | 그림 2 |
| ③-2 memory | AR order를 늘림 | 같은 성능이면 local과 global의 총 memory가 같다 | 그림 1 |
| ③-3 partitioning | 계열을 몇 묶음으로 나눠 묶음마다 global | 나누는 수만큼 complexity가 곱해짐 | 그림 3 |

논문의 '세 가지 원칙'은 새 주장이 아니라, ②의 경계 식에서 **조절할 수 있는 항목**(complexity를 높이는 방법)을 하나씩 바꿔 본 것이다. 이렇게 읽으면 실험도 방법마다 결과 하나로 정리된다.

## 질문: local과 global

여러 시계열을 함께 예측해야 하는 일은 흔하다(소매점 상품 수요, 서버 부하, 구역별 차량 공유 건수).

- **local model**: 계열마다 따로 맞춘다. 가정은 가장 적지만 계열이 짧아 표본이 부족하고, 선형 모델도 overfitting하기 쉽다. 그래서 seasonality·외생변수·달력 효과 같은 사전 지식을 사람이 넣어야 한다.
- **global model**(cross-learning, pooled regression, [부록](#appendix-pooled) 참고): 모든 계열의 데이터를 모아 univariate 예측 함수 하나를 맞춘다. 표본이 커서 overfitting에 강하지만, 서로 다른 계열에 같은 함수를 써야 해 제약이 커 보인다. 그래서 "비슷한 계열끼리일 때만 쓸 만하다"는 통념이 있었다.

M4 대회 상위권이 global 요소를 썼고, 서로 관련 없는 계열 묶음에서도 global이 잘 됐다는 결과가 이어졌다. 그러나 설명은 모델마다 엇갈렸다. 저자들은 특정 모델에 묶이지 않는 일반 원리를 찾는다.

## ① 표현력: global의 표현력은 local에 뒤지지 않는다

**핵심:** 이론상 global은 local이 낼 수 있는 예측을 모두 흉내 낼 수 있고, 계열끼리 비슷할 필요도 없다. 다만 최근 몇 개 값만 보는 finite memory 모델에서는 local보다 긴 memory가 있어야 같은 표현력이 나온다.

### 명제 1

local 알고리즘은 계열마다 함수 $f_i$를 따로 만들고, global 알고리즘은 계열 K개 전체에 함수 $F$ 하나를 만든다.

1. 어떤 global 알고리즘이든 같은 예측을 내는 local 알고리즘이 있다($F$를 모든 계열에 그대로 쓰면 된다).
2. 어떤 local 알고리즘이든 같은 예측을 내는 global 알고리즘이 있다.

2가 핵심이다. 계열이 모두 다르면 입력은 K개뿐이므로, 입력 $x_i$마다 $f_i(x_i)$를 내도록 $F$ 하나를 맞출 수 있다(다항식·커널 같은 universal approximator로).

**왜 시계열에서만 성립하나.** global이 흉내 내는 것은 실제 미래값이 아니라 local의 예측값이고, 그 예측값은 입력(계열)만으로 정해진다. 그래서 같은 입력에 다른 답이 붙는 충돌이 없다. 일반 회귀에서는 같은 X에 다른 y가 관측될 수 있어 이 논리가 통하지 않는다. 따라서 global model에는 **계열끼리 비슷하다는 가정이 필요 없다.** 다만 이는 그런 함수가 '존재한다'는 결과다.

### finite memory에서는 global에 더 긴 memory가 필요하다

명제 1은 계열마다 입력이 서로 다르다는 조건에 기댄다. 실제로는 최근 M개 값만 쓰는 AR(M)을 주로 쓰므로 이 조건이 깨질 수 있다. 두 계열의 최근 M개 값이 같으면, local은 $f_A$와 $f_B$가 달라 다른 예측을 내지만 global은 $F$ 하나뿐이라 같은 예측을 낼 수밖에 없다. 창을 늘려 M개 이전 값까지 보면 두 입력이 다시 서로 달라진다. 그래서 **같은 표현력을 얻으려면 global은 local보다 긴 memory를 써야 한다.** 이것이 memory 원칙(③-2)과 AR order 실험으로 이어진다.

## ② 일반화: 계열이 많을수록 global이 유리하다

①은 두 방식이 같은 예측을 낼 수 있다는 것까지만 말한다. 실제로 어느 쪽이 처음 보는 데이터에서 더 잘 맞는지는 generalization error(out-of-sample error − in-sample error)로 본다.

### 기본 경계

표본 N개, hypothesis class H의 크기 |H|, 손실이 0~1로 제한될 때 확률 1 − δ 이상으로 다음이 성립한다.

$$
E_{out} < E_{in} + \sqrt{\frac{\log|H| + \log(2/\delta)}{2N}}
$$

- $E_{out}$(out-of-sample error): 처음 보는 데이터에서의 오차다. 실제로 낮추고 싶은 값이다.
- $E_{in}$(in-sample error): 학습 데이터에서의 오차다. 모델을 복잡하게 만들면 보통 줄어든다.
- 제곱근 항(complexity·표본 페널티): hypothesis class가 클수록(|H|가 클수록) 커진다. 후보 함수가 많을수록 우연히 학습 데이터에 딱 맞는 함수를 고를 가능성이 커져 overfitting 위험이 커지기 때문이다. 표본 수 N이 커질수록 작아진다.

분포 가정이 없는 worst-case 경계다. 시계열은 i.i.d.가 아니므로 N을 effective sample size로 본다. local과 global의 상대 비교가 목적이라 정확한 N은 필요 없고, "경계가 좋으면 더 좋은 방법"이라는 heuristic을 쓴다.

### 계열 하나만 보면 local이 유리하다

같은 hypothesis class라면 local은 그 계열만 맞추므로 in-sample error가 global보다 크지 않다. 나머지 항이 같으니 local의 경계가 더 좋다. local을 선호하는 직관이 여기서 나온다.

### 계열 묶음의 평균 오차를 보면 global이 유리하다 (명제 2)

계열들이 독립이고 전체 평균 오차를 본다고 하자. local은 계열마다 $H_i$를, global은 전체에 하나의 $J$를 쓴다. 표본은 NK개다.

$$
E^{Local}_{out} < E^{Local}_{in} + \sqrt{\frac{\log\left(\prod_{i=1}^{K}|H_i|\right) + \log(2/\delta)}{2NK}}
\qquad
E^{Global}_{out} < E^{Global}_{in} + \sqrt{\frac{\log|J| + \log(2/\delta)}{2NK}}
$$

local은 계열마다 함수를 고르므로, 만약 계열 $i$마다 선택할 수 있는 후보 함수가 3개($|H_i| = 3$)라고 가정하면, 전체로는 $3^K$개 중 하나를 고르는 셈이다(union bound). Hoeffding 부등식은 동일 분포를 요구하지 않으므로, 계열들이 heterogeneous해도 독립이기만 하면 된다.

**핵심 결과.** 두 방식의 in-sample error가 같다고 두면, 같은 경계가 되는 조건은

$$
\prod_{i=1}^{K} |H_i| = |J|
$$

이다. local의 complexity는 계열 수에 따라 곱해지고 global은 일정하다. 계열마다 ARIMA를 맞추는 것과 같은 보장을 얻는 global model은 모든 ARIMA를 합친 만큼 복잡해도 된다. 중간 규모 집합에서도 계열마다 exponential smoothing을 맞추는 것이 parameter 수천 개짜리 global deep network 하나보다 더 복잡할 수 있다.

## ③ 설계 원칙: complexity를 높이는 세 가지 방법

②에서 global은 같은 in-sample error를 더 작은 complexity로 낸다. 그러면 남는 "complexity 예산"으로 in-sample error를 더 낮출 수 있다. 경계 식에서 complexity를 높이는 방법은 세 가지다.

| 방법 | 경계 식에서 하는 일 | 논문의 계산 | 실험 |
| --- | --- | --- | --- |
| model class | $\lvert J\rvert$를 키운다(비선형 feature, deep network, tree) | — | 그림 3 |
| memory | AR order마다 parameter 하나라면 $\lvert J\rvert$는 order로 정해진다 | parameter가 64비트 실수면 $\prod 2^{64L_i} = 2^{64G}$, 곧 $\sum_i L_i = G$. 같은 성능이면 **총 memory가 같다** | 그림 1 |
| partitioning | S를 P개로 나눠 묶음마다 global을 맞추면 complexity 항이 묶음별 $\lvert H\rvert$의 곱이 된다. P = 1이 global, P = K가 local | — | 그림 4 |

$L_i$는 계열 $i$의 local AR order(memory, 곧 parameter 수), $G$는 global AR order다. parameter 하나가 64비트 실수면 가질 수 있는 값이 $2^{64}$가지이므로 $|H_i| = 2^{64L_i}$, $|J| = 2^{64G}$다. 이를 ②의 조건 $\prod|H_i| = |J|$에 넣으면 $\sum_i L_i = G$가 된다.

memory는 ①과 ②가 함께 가리키는 방법이다. ①은 global에 긴 memory가 **필요하다**고 했고, ②는 global이 긴 memory를 **써도 된다**고 말한다.

partitioning에서 데이터를 보고 나누는 clustering은 나누는 방법의 선택 자체가 complexity를 폭발적으로 늘려 worst-case 경계가 무의미해진다. 그래서 저자들은 가장 단순한 random partitioning만 시험한다.

## ④ 실험: 세 가지 방법을 하나씩 시험한다

### 비교한 방법

| 구분 | 방법 | 내용 |
| --- | --- | --- |
| local | auto.arima, ets | AICc로 고른 seasonal ARIMA, exponential smoothing |
| local | theta | drift 있는 simple exponential smoothing과 동등 |
| local | TBATS, STL-AR | multiple seasonality(일·주 단위 데이터) |
| global | linear AR | least squares. global의 baseline |
| global | polynomial AR | linear에 2·3차 polynomial feature |
| global | deep network AR | ReLU MLP 5층×32유닛, Adam, MAE loss, 15% validation set으로 early stopping |
| global | regression tree AR | XGBoost(subsampling·col_sampling 0.5), early stopping |
| global | partitioned linear | random partition마다 linear AR |

local 방법은 M4 기준 state-of-the-art이고 seasonal period를 미리 알려 줘야 한다. ensembling은 global에도 쓸 수 있으므로 비교에서 뺐다. global model은 모두 AR이다. 계열마다 lag matrix를 만들어 위아래로 쌓고 큰 회귀 하나로 푼다. one-step-ahead를 학습하고 더 먼 horizon은 recursive forecasting으로 구한다. seasonality 정보, stationarity test, dropout, LSTM·attention, ensembling, hyperparameter tuning은 쓰지 않았다. 세 가지 방법의 효과만 보기 위해서다.

### 오차 지표와 전처리

MASE를 쓴다. scale-free이고 0으로 나눌 일이 드물어 sMAPE보다 안정적이다. MASE의 scaling을 계열별 전처리로 적용하면 MASE 최소화가 전처리한 계열의 MAE 최소화와 같아진다(convex라 최적화도 쉽다).

### 데이터셋

| 데이터 | 내용 | 원문의 분류 |
| --- | --- | --- |
| M1, M3, M4 | 예측 대회 1,001개 / 3,003개 / 10만 개 | heterogeneous |
| tourism | 관광 예측 대회(연·분기·월) | homogeneous |
| NN5, Wikipedia | 영국 ATM 일별 현금 수요 111개, 페이지 일별 방문 115,084개 | data type은 homogeneous, 패턴은 heterogeneous |
| FRED-MD, weather, CIF2016 | 미국 거시지표 107개, 호주 일별 기상 3,010개, 월별 72개(은행 24 + 인공 48) | heterogeneous |
| dominick, traffic, electricity, pedestrian, 이중진자 | 소매 SKU 주간 이익, 차선 점유율, 전력 사용, 멜버른 보행자 수, chaotic 실험 | homogeneous |
| car parts | 자동차 부품 월 판매 2,674개 | intermittent demand |
| hospital, COVID19 | 의료 관련 제품 월별 환자 수 767개, 지역별 누적 사망 56개 | 분류 없음 |

### ③-2 memory: AR order를 늘리면 global linear가 local을 이긴다

![그림 1(원문 Figure 1). M1 월별 617개 계열에서 global linear AR의 MASE(검은 실선)를 AR order별로 그렸다. 가로선은 local 방법(ARIMA, ETS, theta). order 12→13과 24→25 부근에서 크게 좋아진다.](images/montero-2021-fig1-memory.png){fig-alt="M1 월별 데이터에서 global linear AR의 MASE가 AR order 1에서 약 1.55로 시작해 order 10까지 1.35 부근에 머물다가 order 12에서 13 사이에 급히 떨어지고, order 14~15에서 ARIMA(약 1.12)와 ETS(약 1.10) 선 아래로, order 25 이후 theta(약 1.09) 선 아래로 내려가는 그림. order 24에서 잠깐 튀어 오른다."}

- **M1 월별**: order가 커질수록 out-of-sample error가 줄고, 그림에서 ARIMA·ETS는 order 14~15에, theta는 25 부근에 확실히 넘어선다. AR(25)는 parameter 25개로 auto.arima(약 1,600개)보다 정확하다. parameter 수가 100분의 1 가까이로 줄었다.
- **다른 데이터**: M1·M3·tourism·M4 전 주기, NN5, electricity, traffic, hospital, parts, dominick, Wikipedia, weather, pendulum, pedestrian, COVID19에서 global linear가 local을 앞섰다. CIF2016과 FRED-MD는 예외지만 그래도 local 3개 중 2개는 이겼다.
- **seasonal period 배수 부근의 정체**: 월·분기 데이터에서 memory가 seasonal period의 배수에 가까워지면 개선이 멈추거나 나빠졌다가 넘으면 크게 좋아진다. 원문 본문은 M1 월별에서 lag 12→13에 "거의 30%" 좋아졌다고 쓰지만, 그림 1에서는 MASE가 약 1.28→1.16으로 9% 남짓이다. electricity는 24(하루)와 168(일주일)에서 비슷했다. 저자들은 seasonality 강도가 섞인 데이터에서 global model이 그 지점에서 seasonal 계열 쪽으로 overfitting하는 것으로 해석한다.
- **계수**: M1·M3·tourism·M4의 global linear 계수는 데이터가 달라도 매우 비슷했고, 월·분기 데이터에서는 seasonal lag에 큰 계수가 붙었다. seasonality를 지정하지 않았는데도 스스로 찾았다. local로 AR(40)을 least squares로 맞추려면 현실적으로 parameter의 10~100배 관측치가 필요하다.
- **아주 긴 memory**: 어느 지점에서 수렴하다가 memory가 계열 수보다 훨씬 커지면 global도 overfitting한다(hospital). cross-validation이나 regularization으로 막을 수 있다.
- **예외: intermittent demand**: dominick과 car parts에서는 memory를 늘릴수록 나빠졌다. 저자들도 이유를 모른다. 대신 아주 낮은 order의 global이 local을 크게 앞섰다.
- **읽을 때 주의**: 계열 길이가 제각각이면 최대 order는 가장 짧은 계열 길이로 묶인다. 그래서 일부 데이터(M1 분기, M3 월별, M4 분기·월별)는 **memory level마다 그보다 긴 계열만 골라** 분석했고, M4는 주기마다 2,000개로 subsampling했다(원문 부록 그림 6). memory가 길어질수록 분석 대상 계열도 바뀐다. M4 주별은 lag 2, 12, 24, 55 네 개만 시험했다.

### ③-1 model class: 비선형으로 complexity를 올리면 더 좋아진다

![그림 2(원문 Figure 3). M3 월별 1,428개 계열. 실선은 global model(검정 linear, 주황 2차 polynomial, 분홍 3차 polynomial, 노랑 regression tree, 파랑 deep network), 가로선은 local 방법.](images/montero-2021-fig3-nonlinear.png){fig-alt="M3 월별 데이터에서 AR order별 MASE. global linear와 2차 polynomial, regression tree는 order 15 이후 0.93~0.96에 머물러 local 방법(약 0.865)에 못 미치고, 3차 polynomial은 약 0.91~0.93으로 조금 낫고, deep network는 order 13 이후 local 선 부근(0.85~0.88)까지 내려간다."}

- M3 월별에서 linear는 최대 order에 닿아도 local에 못 미쳤다(underfitting). 2차 polynomial은 약간 나빠졌고, 3차 polynomial은 거의 모든 order에서 linear보다 나았으며, deep network가 가장 좋아 local 수준에 닿았다. regression tree는 linear보다 나빴다. 저자들은 cross-validation으로 미리 알아챌 수 있는 부적합한 model class의 예로 본다.
- M1·M3·tourism·M4 확장 실험에서도 3차 polynomial과 deep network가 대부분 linear보다 나았다(예외: tourism 연간). M4 연간에서 2차 polynomial AR(12)의 MASE는 3.01로 M4 대회 2위에 해당한다. 숫자 24개로 23,000개 계열을 예측한 셈이다. M4 분기에서는 deep network가 3위 수준이었다.
- 더 복잡한 model class는 같은 정확도에 더 짧은 memory로 충분했다. 저자들은 특정 model class를 추천하는 것은 아니라고 밝힌다.

### ③-3 partitioning: 무작위로 나눠도 좋아진다

![그림 3(원문 Figure 4). M4 월별을 무작위로 10묶음으로 나눠 묶음마다 global linear AR을 맞춘 결과(점선)와, 나누지 않은 global linear(실선). 가로선은 local 방법.](images/montero-2021-fig4-partition.png){fig-alt="M4 월별 데이터에서 AR order별 MASE. 점선(partitioned linear)이 거의 모든 order에서 실선(full global linear)보다 낮다. partitioned linear는 order 14부터 theta(약 0.97)보다 낮고, order 25 부근부터 ETS(약 0.948)보다 낮으며, ARIMA(약 0.93)와는 order 38 이후에야 비슷해진다."}

- 표본을 줄이는데도 좋아졌다. clustering이 아니라 random partitioning이므로 "비슷한 계열끼리 묶어서"가 아니라 **complexity가 늘어서** 좋아진 것이다. linear의 complexity가 부족한 대부분의 데이터에서 비슷한 효과가 있었다.
- 원문 캡션은 partitioned linear가 local을 앞서고 "AR(20)이면 이미 충분하다"고 쓴다. 그림으로 보면 나누지 않은 global보다는 거의 모든 order에서 낫지만, local과 비교하면 theta는 order 14부터, ETS는 25 부근부터 앞서고, ARIMA와는 38 이후에야 비슷해진다.

### 메커니즘 확인: local은 데이터를 못 맞추는 게 아니라 overfitting한다

![그림 4(원문 Figure 5). M1·M3·tourism·M4의 연·분기·월 데이터에서 one-step-ahead 기준 in-sample MASE(밝은 아래쪽 막대)와 out-of-sample MASE(어두운 위쪽 막대). 데이터셋마다 가장 큰 값이 1이 되도록 맞췄다.](images/montero-2021-fig5-generalization.png){fig-alt="12개 데이터셋별 막대그림. ETS는 in-sample MASE가 0.1~0.35로 매우 낮지만 out-of-sample은 0.8~1.0으로 높아 두 막대 차이가 가장 크다. ARIMA도 차이가 크다. global linear와 global deep network는 in-sample과 out-of-sample 막대 높이가 가까워 차이가 작다. theta는 그 중간이다."}

②가 맞다면 두 가지가 보여야 한다. local의 in-sample error가 더 작고, generalization error(두 막대의 차이)는 더 커야 한다.

- ETS와 ARIMA는 in-sample error가 global보다 확실히 작다. 데이터를 못 맞추는 것이 아니다. theta는 데이터에 따라 global linear와 비슷하다(M1·M3 연간).
- 대신 local의 generalization error가 크다. ETS는 in-sample이 0.1~0.35인데 out-of-sample은 0.8~1.0이다. global linear의 차이가 가장 작고, parameter 수천 개의 deep network도 local보다 차이가 작다.
- 저자들의 해석: "local model은 complex pattern을 못 잡는다"는 흔한 설명보다, **단순한 local model의 complexity를 제어할 방법이 없다**는 것이 문제다.

### 그 밖의 실험: heterogeneous 데이터와 scale normalization

**M4 전체(10만 개, 주기 혼합)를 하나의 집합으로**, AR(12)의 one-step-ahead MASE를 비교했다.

| 방법 | MASE |
| --- | --- |
| auto.arima / ets / theta | 0.7618 / 0.7644 / 0.7745 |
| global linear | 0.9279 |
| 주기별 cluster linear | 0.8559 |
| global deep network | 0.8149 |
| 주기별 cluster deep network | 0.7632 |
| global deep network + feature(주기, tsfeatures) | 0.7596 |

global linear는 숫자 12개로 10만 개 계열을 예측하면서도 seasonal naïve(MASE 약 1)를 크게 앞섰다. 주기별로 나누면 좋아지고, 나누지 않은 채 주기와 시계열 feature를 넣은 deep network가 모든 local과 cluster 방식을 앞섰다. clustering에 쓰는 정보는 feature로 넣어 모델이 배우게 하는 편이 낫다는 주장의 근거다.

**scale normalization.** 계열마다 크기(scale)를 나눠 없앤 뒤 학습하고 예측을 되돌리는 전처리다. global model에서 흔히 쓰지만, 저자들은 scale 자체가 예측 정보일 수 있다고 본다. 예컨대 traffic은 차선 점유율이라 최대값이 1인데, 계열별로 나누면 1 근처의 계열과 중간 값의 계열이 똑같아 보인다.

실험은 AR(12) 입력의 global deep network 하나로 세 가지를 비교했다: normalization 없음, normalization, normalization 후 scale을 feature로 다시 넣기. linear AR은 입력을 나눠도 예측이 같은 비율로 바뀌기만 해서(scale invariant) 뺐다. 값은 데이터셋마다 normalization 없음의 오차로 나눈 뒤 평균한 것이다(1보다 작으면 개선, 1단계 앞 예측).

| 지표 | normalization | normalization + scale feature |
| --- | --- | --- |
| relative MASE | 0.9497 | 0.9479 |
| relative MAE | **1.0213** | 0.9959 |

저자들의 결론: normalization은 도움이 되고, scale을 feature로 다시 넣으면 조금 더 낫다. 다만 normalization 없는 모델은 큰 계열이 loss를 지배해 불리했을 수 있어, scale을 어떻게 다룰지에 대한 처방은 아니라고 덧붙인다.

검토 의견: 지표에 따라 결과가 갈린다. 계열마다 scale로 나눈 MASE로는 normalization이 5% 나았지만, scale을 그대로 재는 MAE로는 2% 나빴다. normalization은 MASE와 같은 기준으로 학습하는 셈이라 MASE에서 유리하다. 저자들이 실험 앞에서 "scale-free 지표가 normalization의 효과를 부풀린다"고 한 지적과 맞는다. scale을 feature로 다시 넣으면 MAE도 normalization 없음과 비슷해진다(0.9959).

## 논의: 기존 관행과 무엇이 다른가 (원문 6절)

아래는 원문 6절(Discussion and related work)의 정리다. 앞 절과 겹치는 내용(similarity 가정, global의 memory, scale normalization)은 뺐다.

- **계열 dummy는 필수가 아니다.** 계열을 구분하는 dummy를 넣는 관행은 근사에 필요하지 않다(interaction 있는 global linear model에 계열 dummy를 넣으면 local linear와 같아진다). 아무 계열이나 더해 집합을 만들 수 있으니 data augmentation에도 쓸 수 있다.
- **고전적 global 방법**은 global을 local만큼 단순하게 쓰라고 했다. 이 논문은 반대로 더 복잡해도 된다고 말한다. **현대적 global 방법**(DeepAR 등)은 복잡한 모델이 계열 간 complex pattern을 잡아서 잘 된다고 설명했다. 이 논문은 global의 강점이 pattern이 아니라 generalization에 있다고 본다. 서로 관련 없는 단순한 pattern이 많을 때도 global을 쓸 수 있다.
- **relatedness를 정의한다.** "관련 있는 계열"은 예시로만 설명돼 왔다. 저자들은 두 partition 중 경계가 더 좋은 쪽(묶음 크기가 같다면 in-sample error가 더 작은 쪽)을 더 related한 partition으로 정의한다. model과 loss function 없이는 relatedness를 잴 수 없다.
- **model class를 특정하지 않는다.** complexity를 특정 모델과 분리했으므로 tree·kernel·nearest neighbor도 정당화된다. gradient boosting은 GEFCom2014와 M5에서 좋은 성적을 냈다.
- **LSTM과 convolution.** LSTM은 이름과 달리 긴 memory를 배우기 어렵다. convolution은 capacity를 줄여서 잘 되지만 크고 heterogeneous한 데이터에서는 underfitting 위험이 있다.
- **seasonality 제거도 정보를 버릴 수 있다.** 계열마다 계절 패턴을 빼고 나머지만 global로 맞추는 전처리는 "신경망은 서로 다른 seasonality를 배우지 못한다"는 근거로 권장돼 왔다. 저자들의 실험에서 global 신경망은 계절 패턴을 잘 잡았고, 이 전처리는 scale normalization(④ 그 밖의 실험)처럼 global이 쓸 정보를 지울 수 있다.
- **multivariate와는 다른 축이다.** global은 "같은 방식으로 움직인다", multivariate는 "서로 의존하며 움직인다"를 가정한다. 계열 간 dependence가 강하면 이 논문의 보장은 사라진다. 대상 계열을 빼고 covariate만으로 예측하면 일반 회귀가 되어 명제 1이 성립하지 않는다(아이스크림과 우산 판매를 기온만으로 함께 예측할 수는 없다). 대상 계열을 입력에 넣어야 명제 1이 돌아온다.

## 결론

- **이론:** global과 local이 낼 수 있는 예측의 범위는 같고(명제 1), global에는 계열끼리 비슷하다는 가정이 필요 없다. 여러 계열의 평균 오차로 보면, 같은 complexity에서 global의 generalization이 더 좋다. 그래서 더 복잡한 모델을 써도 overfitting 위험이 local보다 작다.
- **설계 원칙:** 경계식에서 세 가지 설계 원칙을 얻었다. global에는 model class를 키우고(비선형), memory를 늘린다. 또 계열을 몇 묶음으로 나눠 묶음마다 global을 맞추는 partitioning으로 local(계열마다)과 global(전체 하나) 사이를 조절할 수 있다.
- **실무 장점:** generalization이 좋다고 성능이 더 좋은 것은 아니다. 하지만 in-sample과 out-of-sample의 차이가 작으므로, cross-validation으로 실패를 알아채기 쉽고, in-sample error가 충분히 낮아지지 않으면 그것만으로도 실패를 알 수 있다. deep network·regularization처럼 complexity를 높이고 제어하는 현대 ML 기법도 global model에 그대로 쓸 수 있다.
- **남은 과제:** local에 맞는 단순한 모델을 찾으려면 도메인 지식이 필요한데, 이를 얻기는 어렵다. 반대로 사전 정보가 이미 있을 때는 그것을 담을 수 있는 쪽이 보통 local model뿐이다. global model에 사전 정보를 넣는 방법은 앞으로의 과제다.
- **경계와 cross-validation:** 경계식은 어떤 데이터·모델에도 성립하도록 만든 worst-case 식이라, 실제 숫자를 넣으면 너무 커서 모델 선택에는 쓸 수 없다. 쓸모는 무엇이 generalization을 좋게 하고 나쁘게 하는지 방향을 보여 주는 데 있다. 실제 선택은 cross-validation으로 한다. 여러 모델과 hyperparameter를 시험하는 것은 전체 계열에 모델 하나를 고를 때는 안전하지만, 계열마다 따로 고르면 그렇지 않다(계열마다 고르면 선택지가 계열 수만큼 곱해진다는 ②의 논리와 같다. 이 이유는 노트의 해석이다).
- **가장 설득력 있는 근거:** global linear model 실험이다. 가능한 모든 AR order를 보여 주어 결과를 골라 보여 줄 여지가 적다. 당시 최고 수준의 local 방법과 정확도가 비슷하거나 더 나았고, parameter 수는 몇 자릿수나 적었다.

## 비판적으로 읽기

아래는 논문 내용을 바탕으로 한 검토 의견이다. 논문의 주장이 아니다.

1. **명제 1은 존재 결과다.** global 함수가 '존재한다'는 것이지, 주어진 model class와 데이터로 찾을 수 있다는 뜻은 아니다. 실무 판단은 실험과 cross-validation에 기대야 한다.
2. **경계는 매우 느슨하다.** "경계가 좋으면 성능도 좋다"는 heuristic이고, 계열 간 독립과 effective sample size라는 가정이 있다. 같은 약효군의 의약품처럼 서로 영향을 주는 계열에서는 이 가정이 약해진다.
3. **잘 튜닝한 모델과의 비교가 아니다.** 각 방법의 효과만 보려고 global model을 일부러 단순하게 썼고, local 쪽 ensembling도 뺐다. 튜닝 없는 regression tree가 나빴던 것도 이 때문일 수 있다.
4. **memory 실험은 memory level마다 분석한 계열이 다르다.** 긴 memory일수록 긴 계열만 남으므로, memory 효과와 계열 구성 변화가 섞일 수 있다.
5. **원문 본문과 그림이 어긋나는 곳이 있다.** M1 월별 lag 12→13의 "거의 30%"는 그림으로 9% 남짓이고, partitioning 그림에서 ARIMA를 앞서는 것은 order 38 이후다. 숫자를 인용할 때는 그림과 함께 확인해야 한다.
6. **one-step-ahead만 본 실험이 많다.** in-sample·out-of-sample 비교(그림 4), M4 전체 실험, scale normalization 실험이 모두 one-step-ahead다. 여러 달 앞을 보는 수급 예측에서는 recursive forecasting의 오차 누적을 따로 확인해야 한다.
7. **intermittent demand 예외는 설명되지 않았다.** dominick과 car parts에서 memory를 늘리면 나빠진 이유를 저자들도 모른다. 성분 단위 의약품 수요에도 intermittent 계열이 있을 수 있다.
8. **워킹페이퍼판이다.** IJF 게재본과 숫자나 구성이 다를 수 있으므로, 인용할 때는 게재본을 확인해야 한다.

## 이 연재에 적용한 것

「공개 데이터로 의약품 수급 예측하기」를 설계하며 이 논문으로 정한 것과, 실제로 해 보니 달라진 점이다.

- **적용한 것:** 약효군 107개를 한 모델로 학습하는 global model(LightGBM)을 후보로 둔다.
- **계획과 달라진 점:** global model보다 약효군별 local model인 통계 모델(근무일수를 넣은 ARIMA)이 나았다([3-2부](../../series/supply-forecast/part-3-2.qmd)). **확인된 이유:** 같은 근무일수 정보를 주자 ARIMA는 오차가 검증 10%, 시험 23% 줄었지만 LightGBM은 검증에서 오히려 5% 늘었다. 달력 효과를 약효군마다 계수로 직접 맞추는 통계 모델이 이 정보를 더 잘 썼다. **추정(확인 안 함):** 학습 자료가 약효군 107개 × 월 5\~8년으로 적어, 여러 계열을 함께 학습해 얻는 이점이 작았다. **사후 분석:** memory와 model class를 바꿔 봤다. 약효군 107개를 함께 맞춘 global 선형 AR은 lag를 25개월로 늘리면 13개월보다 나빴다(검증 1.099 대 0.866). 선형과 LightGBM은 구분되지 않았고, 둘 다 약효군별 ARIMAX에 졌다. 계열이 짧아 긴 lag를 쓰면 학습할 달이 줄었다. partitioning은 시험하지 않았다.

## 부록: pooled regression {#appendix-pooled}

이 논문은 global model을 pooled regression이라고도 부른다. 이 말은 패널 데이터 계량경제학에서 온 것이라, 그쪽의 기본 비교인 **pooled OLS와 fixed effects(FE) 모형**으로 뜻을 정리하고 이 논문의 global·local과 이어 본다. 논문에 없는 일반적인 설명이며, 3절은 검토 의견이다.

### 1. Pooled OLS와 fixed effects

개체 $i$(계열, 기업, 약효군 등)를 시점 $t$마다 관측한 패널 자료가 있다고 하자. Pooled regression은 모든 개체의 행을 위아래로 쌓아 **식 하나**를 맞추는 것이다. 개체를 구분하지 않으므로, 개체마다 다른 고유 특성 $c_i$(관측되지 않는 수준 차이)는 오차항에 남는다.

| 구분 | Pooled OLS (기준선) | Fixed effects (FE) |
| --- | --- | --- |
| 회귀식 | $Y_{it} = \alpha + \beta X_{it} + u_{it}$, $u_{it} = c_i + \varepsilon_{it}$ | $Y_{it} = \alpha_i + \beta X_{it} + \varepsilon_{it}$ |
| 절편 | 모든 개체가 같다($\alpha$) | 개체마다 다르다($\alpha_i$) |
| 개체 고유 특성 $c_i$ | 오차항 $u_{it}$에 남는다 | 개체별 절편 $\alpha_i$가 흡수해 통제된다 |
| $\hat\beta$의 의미 | 개체 사이의 차이(between)와 개체 안의 변화(within)가 섞인 평균 기울기 | $c_i$를 통제한, 개체 안의 변화(within)만으로 잰 효과 |
| 추정 방식 | 쌓은 자료에 OLS 한 번 | 개체별 평균을 빼고(within transformation) OLS, 또는 개체 더미를 넣은 OLS |

**언제 둘이 달라지나.** $c_i$가 $X_{it}$와 상관이 없으면 pooled OLS의 $\hat\beta$도 편향되지 않는다(오차의 계열 상관 때문에 표준오차만 보정하면 된다). 그러나 $c_i$가 $X_{it}$와 상관이 있으면, pooled OLS는 $c_i$를 빠뜨린 회귀가 되어 $\hat\beta$에 omitted variable bias가 생긴다. 예를 들어 $X$가 상한금액이고, 원래 처방 규모가 큰 약효군일수록 값싼 약이 많다면, pooled OLS의 가격 기울기에는 "규모가 큰 약효군"이라는 차이가 섞인다. 기울기 자체가 약효군마다 다른 경우는 FE로도 풀리지 않는다(2절의 local).

**기준선으로 쓰는 법.** 먼저 pooled OLS를 돌리고 FE 모형과 나란히 놓으면, 개체 고유 특성이 기울기를 얼마나 왜곡하는지 한눈에 볼 수 있다. 두 $\hat\beta$의 차이가 크면 $c_i$가 $X$와 얽혀 있다는 신호다. 형식적으로는 "모든 $\alpha_i$가 같다"는 F 검정으로 pooled OLS와 FE 중 무엇이 맞는지 가린다.

### 2. 이 논문의 global·local과의 관계

이 논문의 global model은 계열마다 만든 시차 행렬을 위아래로 쌓아 회귀 하나로 푼다([실험 설정](#비교한-방법)). 선형 AR이라면 다음과 같은 pooled regression이다.

$$
\text{global (pooled):}\quad y_{i,t} = \phi_0 + \sum_{j=1}^{M} \phi_j\, y_{i,t-j} + e_{i,t}
\qquad
\text{local:}\quad y_{i,t} = \phi_{0,i} + \sum_{j=1}^{M} \phi_{j,i}\, y_{i,t-j} + e_{i,t}
$$

| | global (pooled) | FE에 해당 | local |
| --- | --- | --- | --- |
| 절편 | 모든 계열 공통 | 계열마다 다름 | 계열마다 다름 |
| 기울기($\phi_j$) | 모든 계열 공통 | 모든 계열 공통 | 계열마다 다름 |
| 추정할 모수 수 | $M+1$ | $K + M$ | $K(M+1)$ |

local은 FE보다 한 걸음 더 나가 기울기까지 계열마다 따로 둔다. 그래서 모수가 계열 수 $K$에 비례해 늘고, 이 논문의 generalization bound에서 local의 복잡도가 계열 수에 따라 커지는 것과 같은 이야기다. 이 논문이 계열마다 MASE의 scale로 나누는 scale normalization([오차 지표와 전처리](#오차-지표와-전처리))는 계열 사이의 차이를 모형 밖에서 미리 줄인다는 점에서 FE와 닮았다. 다만 FE는 개체별 평균 수준을 빼고(절편), scale normalization은 scale을 나눈다는 점이 다르다.

### 3. 목적이 다르다 (검토 의견)

- **계량경제학은 $\hat\beta$의 편향을, 예측은 out-of-sample error를 본다.** 패널 분석에서 pooled OLS가 문제인 것은 기울기를 인과 효과로 읽을 때 편향되기 때문이다. 예측에서는 계수 해석이 목적이 아니므로, 계수가 다소 편향되더라도 분산이 크게 줄어 out-of-sample error가 작아지면 pooled가 낫다. 이 논문의 주장도 이 bias-variance 관점이다.
- **시차 종속변수가 있으면 FE도 편향된다.** 위 AR처럼 $y_{i,t-1}$을 설명변수로 쓰는 dynamic panel에서 within 추정은 계열이 짧을 때 $1/T$ 정도의 편향(Nickell bias)을 갖는다. "FE를 쓰면 깨끗하다"는 직관은 AR 예측 모형에서는 그대로 성립하지 않는다.
- **이 연재로 보면.** 3-2부의 LightGBM은 약효군 107개를 한 모델로 학습한 global(pooled) 쪽이고, 근무일수를 넣은 ARIMA는 약효군마다 계수를 따로 맞춘 local 쪽이다. 근무일수 효과가 약효군마다 다르다면(기울기가 계열마다 다르면) local이 이를 계수로 직접 잡는다. 위 [이 연재에 적용한 것](#이-연재에-적용한-것)의 "확인된 이유"를 pooled와 local의 차이로 읽으면 이렇다.
