# Bike Rental Demand Analysis

> **Bootcamp Mission 03** | Python Data Analysis

## 미션 소개
자전거 대여 시스템 데이터를 분석해 시간·날씨·계절 등 조건에 따라 수요가 어떻게 달라지는지 살펴보는 미션입니다. 데이터 탐색과 시각화를 통해 이후 수요 예측 모델링의 기반을 마련합니다.

## 구현 목표
- 대여 수요에 영향을 주는 변수의 특성을 파악한다.
- 시간대와 계절별 수요 변화를 비교한다.
- 분석 결과를 예측 문제의 입력 변수 관점으로 정리한다.

## 주요 구현 내용
- 데이터 구조와 기술통계 확인
- 시간 기반 파생 변수 분석
- 수요 패턴 시각화와 해석

## 사용 기술
- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## 실행 방법
```bash
pip install -r requirements.txt
jupyter notebook notebooks/mission03.ipynb
```

> 데이터셋 또는 사전학습 모델이 외부에서 제공되는 경우, 실행 전에 노트북 또는 코드의 데이터 로드 설정을 확인해야 합니다.

## 폴더 구조
```text
notebooks/
  mission03.ipynb
README.md
requirements.txt
.gitignore
```

## 학습 내용
- 시계열 성격의 데이터를 다룰 때 시간 단위 특성이 중요하다는 점
- 모델링 전 EDA로 이상치와 변수 관계를 확인하는 과정

## 트러블슈팅 및 재현 시 참고 사항
데이터셋의 위치와 로드 방식은 노트북의 초기 설정 셀을 기준으로 조정합니다.

## 결과 확인
수요 변화 분석 그래프와 해석은 노트북에서 확인할 수 있습니다.

## 포트폴리오 관점
이 저장소는 **Python Data Analysis** 역량을 학습·실험한 결과물입니다. 구현 범위와 실행 조건은 코드 및 노트북을 기준으로 확인할 수 있습니다.