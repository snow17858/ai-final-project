배달주문 기록 분석기

What — 무엇을 하는가

data/배달주문.csv 데이터를 읽고 정제한 뒤 음식 분류별 합계·건수·최댓값·평균·상위 20% 주문 금액 비중과 이상치 요약을 출력하고 analysis_report.csv로 저장하는 프로그램이다.

Why — 왜 유용한가

원시 배달주문 기록에 섞인 빈 값, 비정상 범위 값, 중복 행을 걸러내어 정확한 분류별 집계를 내고, 이상치와 상위 주문 편중도를 빠르게 파악해 analysis_report.csv로 남길 수 있음.

How — 어떻게 쓰나

저장소를 내려받아 폴더로 이동한 뒤 아래 명령으로 실행.

git clone [https://github.com/snow17858/ai-final-project]

cd ai-final-project

python main.py

pytest -v



When — 지금 어떤 상태인가

main.py 기준 정제, 분류별 집계(합계·건수·최댓값·평균), 상위 20% 주문 금액 비중 출력, 범위 밖 이상치 요약 출력, analysis_report.csv 저장 기능이 동작함.


Who — 누가 만들었나

작성자: 한국기술교육대학교 기계과 수강생 (전동혁·2026100177)

AI 활용: 코드 구현·검증 및 문서 작성(How 어떻게 쓰나) 과정에서 AI를 활용했으며, 세부 요청 내역과 수정 사유는 prompts.md와 reflection.md에 기록함.