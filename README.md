# OrderLab

오픈소스SW개발 수업의 Python 테스트와 CI/CD 실습입니다.

## 기술 스택

### 개발

![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

### 테스트 및 코드 검사

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)

### CI/CD

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

## 실습 내용

- 주문 금액, 할인율, 배송비 계산
- 정상 입력, 예외 입력, 경계값 테스트
- CSV 파일을 이용한 매출 집계
- FastAPI 주문 등록·조회 API와 테스트
- GitHub Actions 자동 검사 및 GitHub Pages 배포

## 설치

Python 3.14와 Windows Git Bash를 사용했습니다.

프로젝트 폴더에서 가상환경을 만들고 필요한 패키지를 설치합니다.

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
```

## 코드 검사와 테스트

```bash
ruff check .
ruff format --check .
python -m pytest -v
```

코드 형식을 정리할 때는 아래 명령을 사용합니다.

```bash
ruff format .
```

## 보고서 생성

```bash
python generate_report.py
```

`data/sample_orders.csv`의 매출을 계산해 `site/index.html`을 생성합니다.

[매출 보고서 보기](https://wowuwewn.github.io/orderlab-project/)

## 자동 검사와 배포

main 브랜치로 보내는 PR에서는 코드 검사와 테스트를 실행합니다.

main에 push하면 검사 후 보고서를 생성하고 GitHub Pages에 배포합니다.

`deploy`에 `needs: quality`를 설정해 검사를 통과한 경우에만 배포하도록 했습니다.

## 실습 중 수정한 내용

테스트 예상값을 `20_000`에서 `20_001`로 바꿔 실패 상황을 만든 뒤 원래 값으로 복구했습니다.

복구 과정에서 함수 사이 빈 줄이 부족해 형식 검사에 걸렸고, `ruff format`으로 정리했습니다.

[테스트 실패 재현 기록](https://github.com/wowuwewn/orderlab-project/actions/runs/46813822100)

### PR에서 테스트 실패 확인

CSV 수량 합계의 예상값을 `5`에서 `6`으로 바꿔 PR에서 실패 로그를 확인했습니다.

예상값을 `5`로 되돌리고, 빈 CSV의 수량 합이 `0`인지 확인하는 검사를 추가했습니다.

검사가 통과한 뒤 `main`에 머지했습니다.

[PR 검사 기록](https://github.com/wowuwewn/orderlab-project/pull/4)