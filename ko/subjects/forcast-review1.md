---
title: "수급예측 모델·논문 탐색"
subtitle: "추천 조합 : GBM 중심의 글로벌 모델 + 간헐수요 전용 모델 + 확률(분위수) 예측 + 계층 정합"
description: "간헐적 수요와 의약품 계층적 특성 등을 고려하면 단일 모델은 예측모델로써 적합하지 않습니다. 또한 롱테일 품목이 많고 외부요소에 의한 사건(품절/급등락)이 많은 현상을 고려해야 합니다."
date: "2026-10-02"
image : images/shortage_interview.png
categories: [약국,선행연구]
author: "Ben Kim"
toc: true
---

## 소개

의약품 수급불안정 예측 연구는 **수요 예측**과 **공급 중단 위험도 평가**로 나뉜다. 

**수요 예측**은 향후 의약품 소비를 정확히 추정함으로써 공급 확대 조치를 선제적으로 마련하고 잠재적 수급 불안정을 예방하는데 목적이 있다. 경영학과 운영관리 분야 에서는 판매 자료, 온라인 검색 데이터, 재고 기록 등을 활용하여 의약품 수요를 예측하고 재고를 최 적화하는 다양한 연구가 축적되어 있으며, 최근에는 ARIMA 모델을 적용하여 항균제의 향후 소비량 을 예측하고 선제적 보건 계획 수립의 필요성을 강조한 사례가 있다. 

**공급 중단 위험도 예측**은 생산, 유통, 조제 등 복잡한 공급망 데이터를 기반으로 기계학습과 인공지능을 활용하여 향후 의약품 부족 가능성을 평가하는 접근이다. (Inmyung Song, Predictive Analytics on Drug Shortages and Future Challenges: A Review, HIRA Research 2025; 5(2): 85-97)

## 최근 의약품 수요예측 분야 - 주요 고성능·최신 접근법

의약품 수요예측에서는 단일 만능 SOTA(State-of-the-Art) 모델보다 시계열 길이·외부 변수(질병 유행, 계절, 가격/공급망)·약물 간 관계를 얼마나 잘 반영하는지가 핵심이며, 최근에는 Transformer 계열(TFT, PatchTST, Informer)과 지식그래프·순환신경망 하이브리드(KG-GCN-LSTM, BiLSTM-Transformer)가 주목받고 있다.

* TFT (Temporal Fusion Transformer)
	• 정적 메타데이터(약물 분류, 제형 등), 과거 관측치, 미래에 알려진 변수(프로모션, 달력/계절 요인)를 함께 다루는 시계열 모델입니다.
	• 변수 중요도와 시간적 패턴을 해석하기 쉬워 재고·발주 의사결정에 자주 쓰입니다.

* PatchTST / Informer 등 장기 시계열 Transformer
	• PatchTST: 시계열을 패치 단위로 나누고 채널 독립 어텐션을 적용해 긴 구간 패턴을 효율적으로 학습합니다.
	• Informer: 긴 시퀀스 예측에서 연산·메모리 부담을 줄이도록 설계된 구조로, 일별 유통량 예측 등에서 기존 통계 모형(ARIMA) 대비 비교·검증됩니다.
* 하이브리드 모델 (BiLSTM–Transformer, KG-GCN-LSTM 등)
	• BiLSTM–Transformer: 순차적 문맥과 장거리 의존성을 함께 잡아 감염병 환자 수, 기온, 경제 지표 등 외부 변수가 섞인 수요 예측에 활용됩니다.
	• KG-GCN-LSTM: 의약품 지식그래프(대체약, 병용/동반질환 관계 등)를 그래프 신경망으로 반영해 약물 간 수요 전이와 비선형 변동을 포착합니다.

**제약조건**

* 데이터 특성과 구조화: 병원·약국 발주 데이터의 반품/결측/단위 변경 정제와 외부 변수(감염병 발생 추이, 계절성, 수급 이슈) 결합이 모델 종류만큼 중요합니다.
* 짧거나 간헐적인 수요: 신약이나 희귀·간헐적 처방 품목은 복잡한 딥러닝보다 통계/부스팅 기반 모형이나 계층적 예측이 더 안정적일 수 있습니다


## 첫번째 실험모델 추천

단일 모델보다 **GBM 중심의 글로벌 모델 + 간헐수요 전용 모델 + 확률(분위수) 예측 + 계층 정합**의 조합을 추천.

의약품 유통은 SKU가 수천\~수만 개이고 롱테일 품목이 많습니다. 품절, 유통기한, 급등락이 겹치므로 점예측 하나로는 재고 의사결정에 부족하다.

## 모델 추천 (우선순위 순)

LightGBM 글로벌 모델을 메인으로 두고, 간헐수요·확률 예측·계층 정합을 덧붙이는 순서이다.

| 순위 | 모델 | 역할 | 근거·유의점 |
| --- | --- | --- | --- |
| 1 | LightGBM / XGBoost 글로벌 모델 | 메인 베이스라인. 전 SKU를 한 모델로 학습 | M5 대회에서 GBM 계열이 우세했고, 약품 판매 예측에서도 XGBoost가 전통 모델보다 낮은 MAPE를 기록했습니다. 피처는 래그·롤링 통계, 달력, 약가, 프로모션, 성분·ATC·제조사입니다. 목적함수는 Tweedie/Poisson 또는 분위수 손실을 씁니다. |
| 2 | TSB, Croston/SBA | 희귀약·저회전 SKU 등 간헐수요 품목 | TSB는 매 기간 수요 발생확률을 갱신하므로 단종·공급중단 품목에 빠르게 반응합니다. |
| 3 | TFT, DeepAR (2단계 도입) | 딥러닝 글로벌 모델, 콜드스타트 대응 | TFT는 정적 속성과 미래 공변량(휴일, 약가 변경 일정)을 함께 다루고 해석 가능합니다. DeepAR은 유사 품목에서 학습해 이력이 없는 품목도 예측하고 분위수를 냅니다. M5 참가팀의 92.5%가 단순 벤치마크를 넘지 못했으므로, GBM 대비 개선이 확인될 때만 앙상블에 넣습니다. |
| 4 | 계층 예측과 정합 | 전체 → 약효군/ATC → 성분 → SKU, 전국 → 지역 → 거래처 | 하위 단위는 간헐적이고 상위 단위는 안정적이므로 함께 쓰면 정확도가 오릅니다. 글로벌 모델이 계층 예측에서 더 정확하고 효율적이라는 결과가 있습니다. |
| 5 | 확률 예측 → 안전재고 연결 | P50/P90 등 분위수 예측으로 발주량을 직접 산출 | 뉴스벤더 논리로 서비스 수준(품절 비용 대 재고 비용)에 맞는 분위수를 발주량으로 씁니다. 피처에서 발주량을 직접 학습하는 통합 접근도 있습니다. |

## 추가 탐색 논문 추천

의약품 도메인 논문을 먼저 읽고, 방법론 논문으로 모델 설계를 보강하는 순서.

### 의약품 도메인 (최우선)

| 논문 | 핵심 | 비고 |
| --- | --- | --- |
| [Zhu, Ninh, Zhao, Liu (2021). Demand Forecasting with Supply-Chain Information and Machine Learning: Evidence in the Pharmaceutical Industry. POM 30(9), 3231–3252](https://pure.psu.edu/en/publications/demand-forecasting-with-supply-chain-information-and-machine-lear/) | 여러 제품의 시계열을 교차 학습하고 하류 재고 정보 같은 비수요 피처를 쓰면 성능이 좋아진다는 내용 | 하류(약국) 데이터를 가진 서비스에 가장 직접적 |
| Van Belle, Guns, Verbeke (2021). Using shared sell-through data to forecast wholesaler demand in multi-echelon supply chains. EJOR 288(2), 466–479 | 하류 판매 데이터로 도매상 수요를 예측 | 참고문헌 목록으로만 확인, 본문 미확인 |
| Nikolopoulos et al. (2016). Forecasting branded and generic pharmaceuticals. IJF 32(2), 344–357 | 브랜드/제네릭 의약품 예측 | 참고문헌 목록으로만 확인, 본문 미확인 |
| [Fourkiotis & Tsadiras (2024). Applying Machine Learning and Statistical Forecasting Methods for Enhancing Pharmaceutical Sales Predictions. Forecasting 6(1), 170–186](https://doaj.org/article/cb9fa4b1c909406988ca7837e8fbd2e1) | ATC 기준 군집화 후 ARIMA, LSTM, XGBoost 비교 | XGBoost가 최저 MAPE |

### 방법론 핵심

| 논문 | 핵심 |
| --- | --- |
| [Makridakis, Spiliotis, Assimakopoulos (2022). M5 accuracy competition: Results, findings, and conclusions. IJF 38(4), 1346–1364](https://econpapers.repec.org/RePEc:eee:intfor:v:38:y:2022:i:4:p:1346-1364) | 실무형 대규모 계층 수요예측의 표준 레퍼런스 |
| [Makridakis et al. (2022). The M5 uncertainty competition](https://pure.unic.ac.cy/en/publications/the-m5-uncertainty-competition-results-findings-and-conclusions/) | 9개 분위수로 분포를 예측하는 확률 예측 편 |
| [Lim, Arik, Loeff, Pfister (2021). Temporal Fusion Transformers. IJF](https://research.google/pubs/temporal-fusion-transformers-for-interpretable-multi-horizon-time-series-forecasting/) | 해석 가능한 다중 시계 예측 |
| [Salinas, Flunkert, Gasthaus, Januschowski (2020). DeepAR. IJF 36(3), 1181–1191](https://econpapers.repec.org/RePEc:eee:intfor:v:36:y:2020:i:3:p:1181-1191) | 유사 품목 학습 기반 확률 예측, 콜드스타트 대응 |
| [Babai, Syntetos, Teunter (2014). Intermittent demand forecasting: An empirical study on accuracy and the risk of obsolescence. IJPE 157, 212–219](https://econpapers.repec.org/RePEc:eee:proeco:v:157:y:2014:i:c:p:212-219) | TSB의 실증 성능과 평활상수 영향. TSB 원논문은 Teunter, Syntetos, Babai (2011) |
| [Oroojlooyjadid, Snyder, Takáč. Applying Deep Learning to the Newsvendor Problem](https://par.nsf.gov/servlets/purl/10099131) | 예측과 재고 최적화를 통합하는 딥러닝 접근 |

이 밖에 Hyndman et al.의 계층 시계열 정합(MinT) 계열 논문과 N-BEATS도 함께 보길 권합니다. 이번 조사에서 검색으로 확인하지는 않았습니다.

## 단계별 로드맵

진단 → 베이스라인 → 확률 예측 → 딥러닝 실험 → 운영 순으로 진행.

1. **진단**: 전 SKU를 ADI/CV²로 분류합니다 (smooth / erratic / intermittent / lumpy). 품목군별로 모델을 달리할 근거가 됩니다.
2. **베이스라인**: Seasonal naive, ETS와 LightGBM을 시간 순서 롤링 백테스트로 비교합니다.
3. **확률 예측 + 서비스 수준 평가**: WRMSSE, pinball loss와 함께 품절률·재고일수 같은 비즈니스 KPI를 같이 봅니다.
4. **TFT/DeepAR 실험**: 앙상블 개선폭을 확인합니다.
5. **정합 및 운영**: 계층 정합, 재학습 주기, 드리프트 모니터링을 붙입니다.

의약품 특유의 요인(독감·알레르기 시즌, 약가 인하, 급여 기준 변경, 제약사 공급중단, 유통기한)은 피처와 이벤트 변수로 반드시 넣어야 합니다.

## 확인이 필요한 사항

모델 구성과 피처 설계를 구체화하려면 아래 정보가 필요.

- [ ] 예측 대상이 약국 주문량인지, 도매 매입·재고인지
- [ ] 예측 단위(SKU, 거래처, 지역)와 기간(일/주/월), 예측 시계(horizon)
- [ ] 확보한 데이터(주문 이력, 약국별 재고·판매 데이터, 가격, 품절 로그)와 SKU 수

## 출처

- [M5 accuracy competition (IJF)](https://econpapers.repec.org/RePEc:eee:intfor:v:38:y:2022:i:4:p:1346-1364)
- [M5 uncertainty competition](https://pure.unic.ac.cy/en/publications/the-m5-uncertainty-competition-results-findings-and-conclusions/)
- [Temporal Fusion Transformers (Google Research)](https://research.google/pubs/temporal-fusion-transformers-for-interpretable-multi-horizon-time-series-forecasting/)
- [DeepAR (IJF 2020)](https://econpapers.repec.org/RePEc:eee:intfor:v:36:y:2020:i:3:p:1181-1191)
- [DeepAR (arXiv)](https://ar5iv.labs.arxiv.org/html/1704.04110)
- [Babai et al. 2014, intermittent demand and obsolescence](https://econpapers.repec.org/RePEc:eee:proeco:v:157:y:2014:i:c:p:212-219)
- [TSB method overview](https://metricgate.com/calculator/teunter-syntetos-babai-method)
- [Zhu et al. 2021 (Penn State)](https://pure.psu.edu/en/publications/demand-forecasting-with-supply-chain-information-and-machine-lear/)
- [Zhu et al. 2021 reference list (IDEAS/RePEc)](https://ideas.repec.org/a/bla/popmgt/v30y2021i9p3231-3252.html)
- [Fourkiotis & Tsadiras 2024](https://doaj.org/article/cb9fa4b1c909406988ca7837e8fbd2e1)
- [Local vs. Global Models for Hierarchical Forecasting](https://arxiv.org/html/2411.06394v1)
- [Applying Deep Learning to the Newsvendor Problem](https://par.nsf.gov/servlets/purl/10099131)
- [What works in forecasting: M5 and Kaggle findings (Towards Data Science)](https://towardsdatascience.com/?p=132262)
