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
<summary><b>AgentScope</b> · AI Agent Observability 플랫폼 (BOAZ 4인 팀 · 역할4: 대시보드 · 알림 · 품질 평가)</summary>

<br>

- "HTTP 200인데 오답" — 기존 APM이 못 잡는 LLM Agent의 실패를 Trace와 메트릭으로 드러내는 관측 플랫폼 (HotpotQA 질문 100개 + 도구 장애 주입 실험)
- **Grafana 대시보드 14개 패널** — 요약 지표 7개 + 단계별 p95 지연, 처리량 · 오류율, 장애별 시간 분해 · 비교, 요청당 토큰, 누적 비용, Jaeger Trace 연결
- 실행(run_id)마다 시리즈가 따로 쌓이는 구조라 `max_over_time`으로 실행별 최종값을 구한 뒤 장애별로 합산하도록 PromQL 설계 → 실행을 여러 번 돌려도 수치가 정확
- **Slack 알림 3종 추가** — 도구 호출 p95 5초 초과(장애별) · 시간당 예상 비용 초과 · 반복 호출(요청당 도구 호출 3회 초과). 알림 문구에 확인할 대시보드 패널과 Jaeger 위치까지 안내
- **`score()` 품질 평가** — 최종 답을 HotpotQA 정답과 비교해 EM/F1 산출, 근거 문단 검색 성공 여부 × 정답 여부로 실패 유형 5가지 분류, **"요청은 성공인데 틀린 답" 비율**을 별도 지표로 분리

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
