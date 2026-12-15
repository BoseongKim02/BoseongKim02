<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Kim Boseong · Data Engineer">

<br>

[![](https://img.shields.io/badge/kbs020812@naver.com-0A0F1E?style=for-the-badge&logo=naver&logoColor=03C75A)](mailto:kbs020812@naver.com)
[![](https://img.shields.io/badge/GitHub-BoseongKim02-0A0F1E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/BoseongKim02)

</div>

<br>

I started by analyzing CSV files someone handed me.
Now I build what comes before and after that file: streams that don't lose events, models that are trained, registered, served and logged the same way every time, and dashboards that show when something quietly goes wrong.

<br>

## 🚀 Projects

<a href="https://github.com/BoseongKim02/boaz-mlops"><img src="./assets/card-boaz-mlops.svg" width="100%" alt="boaz-mlops"></a>

<a href="https://github.com/BOAZ-Agent-Observability/Agent-Observability"><img src="./assets/card-agentscope.svg" width="49%" alt="AgentScope"></a> <a href="https://github.com/BoseongKim02/BOAZ_Kafka_producer_consumer"><img src="./assets/card-kafka.svg" width="49%" alt="Kafka Lab"></a>

<details>
<summary><b>boaz-mlops</b> · 사기 탐지 MLOps 파이프라인</summary>

<br>

- 월 단위 시간 분할(0–5월 학습 / 6월 검증)로 미래 정보 누수 차단
- 극단적 클래스 불균형 → Accuracy 대신 **TPR@FPR 5% · AUPRC**로 평가, 운영 임계값까지 MLflow에 기록
- 학습 시 범주형 카테고리 순서를 아티팩트로 저장 → 서빙에서 동일하게 복원해 **train-serving skew 방지**
- Model Registry alias로 서빙 모델 버전 관리, 모든 판정을 모델 버전·임계값과 함께 jsonl로 기록
- Docker로 학습 재현, pytest 통합 테스트 + GitHub Actions CI

</details>

<details>
<summary><b>AgentScope</b> · AI Agent Observability 플랫폼 (4인 팀, 대시보드 담당)</summary>

<br>

- "HTTP 200인데 오답" — 기존 APM이 못 잡는 LLM Agent의 장애를 Trace와 메트릭으로 드러내는 관측 플랫폼
- 단계별 지연(p95) · 재시도 · 토큰 · 누적 비용을 **PromQL로 집계해 Grafana 대시보드 구현**
- 장애 주입 시나리오마다 서로 다른 패턴으로 보이도록 패널 설계
- OTel → Prometheus 변환 후의 메트릭 이름 기준으로 팀 공통 스키마(span_schema)에 맞춰 쿼리 작성

</details>

<details>
<summary><b>Kafka Lab</b> · "수강신청은 왜 매번 터질까?" (BOAZ 12주차 세션, 실습 파트 전담)</summary>

<br>

- **Pub-Sub** — 하나의 신청 이벤트를 정원 판정 · 로그 기록 컨슈머가 동시에 소비
- **Offset Replay** — 컨슈머 장애 후 놓친 이벤트를 재생해 정원을 정확히 복구
- **Partition + Key** — 컨슈머 3개로 수평 확장하면서 과목별 선착순 순서 보장

</details>

<br>

## 🛠️ Now Building

**mlb-data-pipeline** · <sub>설계 중</sub> — MLB 경기 데이터를 매일 수집해 세이버메트릭스 지표를 산출하는 파이프라인

`MLB Stats API` → `Airflow` → `PostgreSQL` → `dbt` → `Dashboard`

<br>

## 🎓 Education & Activities

| | | |
|:--|:--|:--|
| **동국대학교** | 정보통신공학과 · 데이터사이언스SW 연계전공 | 2022.03 ~ |
| **BOAZ** | 빅데이터 연합동아리 · 데이터 엔지니어링 — MLOps 스터디, Airflow ETL, Kafka 세션 발표 | 2026.07 ~ 현재 |
| **Blind 75** | 코딩테스트 스터디 (6인 · 10주 · Python) — PR 기반 풀이 리뷰 | |

<br>

## 🧰 Stack

**Language** &nbsp;
![](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Data** &nbsp;
![](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)

**ML / Serving** &nbsp;
![](https://img.shields.io/badge/LightGBM-8A2BE2?style=flat-square)
![](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Observability** &nbsp;
![](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)

**Infra / CI** &nbsp;
![](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**학습 중** &nbsp;
![](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
