# 자전거 대여 수요 분석

> **Bootcamp Mission 03** | 데이터 분석 · 회귀

## 한눈에 보기

- **문제**: 시간·날씨 조건으로 시간대별 자전거 대여량을 예측한다.
- **수행**: EDA로 시간대·요일·날씨별 패턴을 본 뒤, 대여량을 `log1p`로 바꿔 LinearRegression, Ridge, Lasso를 학습하고 GridSearchCV와 OptunaSearchCV로 규제 강도를 찾았다. 검증은 시간순 80:20 분할로 했다.
- **관찰**: 대여량은 출퇴근 시간대에 크게 몰렸다. 남은 검증 RMSLE 중 가장 낮은 값은 Lasso(GridSearchCV)의 0.55926이었다.

## 그래프

아래 그림은 모두 **당시 노트북에 저장된 출력**을 그대로 꺼낸 것이며, 다시 실행해 만든 것이 아닙니다.

![시간대별 평균 대여량](docs/figures/hourly-average-count.png)

시간대별 평균 대여량. 오전 8시와 오후 5~6시에 수요가 몰립니다.

![회원과 비회원의 시간대별 평균 대여량](docs/figures/hourly-casual-vs-registered.png)

회원(registered)과 비회원(casual)의 시간대별 평균 대여량. 출퇴근 봉우리는 회원 쪽에서 나타나고, 비회원은 낮 시간대에 완만합니다.

## 모델과 평가

타깃이 한쪽으로 크게 치우쳐 있어 `log1p` 공간에서 학습했습니다. 데이터를 시간순으로 정렬해 앞 80%로 학습하고 뒤 20%로 검증했으며, 하이퍼파라미터 탐색에는 `TimeSeriesSplit(5)`를 썼습니다.

노트북에는 전처리·평가 구성이 두 가지 있습니다.

- **구성 A**: 범주형을 `pd.get_dummies`로 변환, 예측을 원래 단위로 되돌린 뒤 RMSLE 계산
- **구성 B**: 범주형을 `OneHotEncoder`로 변환, 로그 공간에서 RMSE(=RMSLE)를 바로 계산

노트북 출력에 남은 검증 RMSLE입니다. 낮을수록 좋습니다.

| 구성 · 모델 | Valid RMSLE |
|---|---|
| A · LinearRegression | 1.00176 |
| B · LinearRegression | 0.57371 |
| B · Ridge · GridSearchCV | 0.57321 |
| B · Ridge · OptunaSearchCV | 0.57173 |
| B · Lasso · OptunaSearchCV | 0.56056 |
| **B · Lasso · GridSearchCV** | **0.55926** |

같은 LinearRegression이 구성 A에서 1.00176, 구성 B에서 0.57371이었고, 구성 B 안에서 모델을 바꾸거나 튜닝한 폭은 0.015 수준입니다.

> **2026-11 검토에서 발견한 사실**: 두 구성은 입력 컬럼과 수치형 전처리는 같지만, 범주형 인코딩과 평가 함수의 음수 예측 처리 방식이 다릅니다. 구성 A의 `pd.get_dummies`는 정수형 컬럼(`hour`, `month` 등)을 원-핫으로 바꾸지 않고, 평가 함수는 음수 예측을 0으로 바꾼 뒤 계산합니다. 각 변경이 점수 차이에 기여한 정도는 분리해 검증하지 않았습니다.

Optuna 수치는 학습 출력값입니다. 노트북 결론에는 Ridge 0.57195, Lasso 0.56006으로 다르게 적혀 있고, 그 이유는 기록으로 확인되지 않습니다. 노트북은 당시 상태 그대로 두었습니다.

## 한계

- 두 구성의 평가 함수 구현이 달라, 구성 A와 B의 점수를 같은 기준의 비교로 보기 어렵습니다.
- 최종 성능은 한 검증 기간에서 비교했으며, 다른 기간에서도 모델 간 차이가 유지되는지는 확인하지 않았습니다.
- 학습 로그에 수렴 경고(`ConvergenceWarning`)가 남아 있어, 모든 학습이 정상 수렴했다고 볼 수 없습니다.
- 검증셋 기준 값이며 별도 테스트셋 평가는 없습니다.

## 지금 다시 한다면

- 평가 함수를 하나로 통일하고, 인코딩만 바꾼 비교를 따로 둬 각 변경의 영향을 나눠 본다.
- 검증 기간을 바꿔 가며 모델 간 차이가 유지되는지 보고, Optuna 탐색 시드를 바꾸는 실험은 따로 구분한다.
- 수렴 경고가 난 설정은 반복 횟수나 규제 범위를 조정해 다시 확인한다.

## 사용 기술

Python, pandas, NumPy, scikit-learn, Optuna, matplotlib, seaborn, Jupyter Notebook

## 실행 방법

```bash
pip install -r requirements.txt
jupyter notebook notebooks/mission03.ipynb
```

노트북은 같은 폴더의 `train.csv`, `test.csv`를 읽습니다. 데이터 파일은 이 저장소에 포함하지 않았습니다.

## 폴더 구조

```text
notebooks/
  mission03.ipynb      # 당시 제출 노트북 (출력 포함, 수정하지 않음)
docs/figures/          # 노트북 저장 출력에서 꺼낸 그래프
README.md
requirements.txt
```
