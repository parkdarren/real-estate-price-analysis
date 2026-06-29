# Real Estate Price Analysis

서울 주택 가격 흐름과 거시경제, 정책, 지역 지표를 함께 살펴보는 데이터 분석 프로젝트입니다.

## Project Overview

이 프로젝트는 서울 아파트 및 주택 가격 변화에 영향을 줄 수 있는 소비자물가, 금융규제, 지가변동률, 지역별 매매가격지수 데이터를 정리하고 비교 분석하기 위한 포트폴리오용 저장소입니다.

## Repository Structure

```text
real-estate-price-analysis/
├─ README.md
├─ requirements.txt
├─ notebooks/
│  └─ real_estate_macro_analysis.ipynb
├─ data/
│  ├─ consumer_price_change_rate.csv
│  ├─ covid19_data.xlsx
│  ├─ district_transaction_price_index.csv
│  ├─ monthly_housing_transaction_price_index.csv
│  ├─ monthly_regional_land_price_change.csv
│  ├─ seongdong_housing_price_index.csv
│  ├─ seongdong_housing_supply_rate_2014.csv
│  ├─ seoul_apartment_transaction_index.csv
│  └─ seoul_financial_regulation_index.xlsx
└─ docs/
   └─ references.md
```

## Data

- 주택 및 아파트 매매가격지수
- 지역별 지가변동률
- 소비자물가 등락률
- 서울 금융규제지수
- COVID-19 관련 데이터
- 성동구 주택보급률 및 주택가격지수

## Analysis Workflow

1. 데이터 수집 자료 정리
2. 주택가격지수와 거시경제 변수의 시계열 흐름 비교
3. 지역별 매매가격지수 차이 확인
4. 금융규제 및 외부 충격 변수와 가격 흐름 비교
5. 주요 인사이트 도출 및 시각화

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- OpenPyXL
- Jupyter Notebook

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

노트북은 `notebooks/` 폴더에서 실행하며, 데이터 경로는 `../data/`를 기준으로 설정되어 있습니다.

## Notes

강의자료 원본 PDF는 저작권 문제를 피하기 위해 저장소에 포함하지 않았습니다. 공개 가능한 데이터 파일과 개인 분석용 노트북만 포함했습니다.
