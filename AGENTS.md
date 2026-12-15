# AGENTS.md

이 저장소에서 작업하는 AI 코딩 도구(Claude Code, Codex 등)와 사람이 함께 따르는 작업 규칙입니다.
규칙은 이 파일 한 곳에서 관리합니다. 도구별 파일(`CLAUDE.md` 등)은 이 파일을 참조하고, 그 도구에만 필요한 내용만 덧붙입니다.

## 1. 기준 문서

- 기준 기획안: `docs/plan/2026-12-15_기획안.md`
- `docs/plan/2026-12-10_기획안.md`는 2026-12-15 기획안으로 대체되었고, `docs/plan/초기 기획안.md`는 2026-12-10 기획안으로 대체되었습니다. 둘 다 참고용으로만 읽습니다.
- 이 규칙은 2026-12-15 기획안을 바탕으로 합니다. 기획안이 바뀌면 이 파일도 함께 고칩니다.
- 기획안과 다르게 해야 할 것 같으면 작업하기 전에 사람에게 먼저 확인합니다.

## 2. 프로젝트 개요

- 패션 오픈마켓 간편결제 플랫폼: 결제 단계 FDS, 판매자 정산 위험 분석, 상품 추천을 한 플랫폼에서 다룹니다.
- 팀원 2명, 9주(2026-12-29 ~ 2027-02-23, 중간 발표 2027-01-22, 최종 제출 2027-02-19, 최종 발표 2027-02-23).
- 나누는 원칙: 기반(설치 · 운영)은 역할로, 그 위의 잡 · DAG · 서비스 · 실험은 도메인으로 나눕니다. 두 사람이 각자 자기 도메인의 MLOps를 끝까지 구성합니다 (기획안 3장).
  - **호현(리스크 도메인)**: 백엔드(FastAPI 공통 템플릿, risk-api · order-service · settlement-service · app-api), DB 스키마 · 마이그레이션, 생성기 · 재생기, 상품 태그 · 이미지, 결제 FDS, 판매자 정산 위험, 리스크 실시간 파이프라인, 리스크 MLOps, 외부 확인, 분석 · BI
  - **기욱(추천 도메인 · 앱 · 인프라)**: 고객 앱 · 운영 콘솔, 인프라(k8s · Helm · Kafka/Redis/Spark/Airflow/MLflow/PostgreSQL 배포, CI), 모니터링, 추천 도메인, 추천 실시간 파이프라인, 추천 MLOps, 캡처 이미지 검색(후순위)
- 배포는 Kubernetes(로컬 클러스터 + AWS EC2 k3s, Helm)가 기본이고, Docker Compose는 대체용입니다 (기획안 17.2절).
- 현재 상태: 프로젝트 시작 전 기틀을 세팅하는 단계이며, 아직 코드는 없습니다. 진행 상황은 GitHub 이슈 #1을 봅니다.

## 3. 저장소 구조와 소유 (기획안 18.3절)

폴더는 필요한 작업을 할 때 2026-12-10 기획안(`docs/plan/2026-12-10_기획안.md`) 19.5절의 폴더 구조대로 만듭니다. 임의로 다른 최상위 폴더를 만들지 않습니다.

| 경로 | 소유 | 주로 작성 | 변경 규칙 |
|---|---|---|---|
| `contracts/`, `ml/common/`, `.github/` | 공동 | 변경을 요청한 쪽(`.github/`는 기욱) | 상대 담당에게 리뷰 자동 요청(CODEOWNERS), 각자 병합 |
| `platform/` | 공동 | 생성기 · 재생기(`platform/generator/`, `platform/replayer/`)는 호현, 그 외 실행 환경 · 관측(`platform/observability/` 등)은 기욱 | 상대 담당에게 리뷰 자동 요청(CODEOWNERS), 각자 병합 |
| `services/app-api/` | 공동 | 호현 | 상대 담당에게 리뷰 자동 요청(CODEOWNERS), 각자 병합 |
| `services/risk-api/`, `services/order-service/`, `services/settlement-service/`, `pipelines/batch/seller/`, `pipelines/streaming/seller/`, `ml/risk/`, `ml/seller/` | 리스크 | 호현 | CI 통과 후 셀프 병합 |
| `services/session-consumer/`, `services/reco-api/`, `pipelines/batch/reco/`, `ml/reco/` | 추천 | 기욱 | CI 통과 후 셀프 병합 |
| `app/` | 공동 | 기욱 | CI 통과 후 셀프 병합, 공통 컴포넌트 변경 시 상대에게 공유 |
| `analysis/` | 공동 | 호현 | CI 통과 후 셀프 병합 |
| `docs/` | 공동 | 각자 | CI 통과 후 셀프 병합 |

- 단위 테스트는 각 서비스 · 잡 폴더 안의 `tests/`에, 계약 테스트와 E2E는 최상위 `tests/`에 둡니다.
- 도메인 간 약속(Kafka 토픽 스키마, Redis 키 스키마, API 명세)은 `contracts/`에만 둡니다.

## 4. 반드시 지킬 설계 규칙 (기획안 2.3절, 17.3절)

- 추천 도메인으로는 학습 제외 · 노출 제외 · 정정 여부만 전달합니다. 위험 점수와 판정 사유는 리스크 도메인 밖으로 보내지 않습니다.
- 판매자 심사 상태는 FDS 모델의 피처로 쓰지 않고, 결제 정책 단계에서만 씁니다.
- 운영 코드는 관측 테이블만 읽습니다. 정답 테이블(truth)은 평가 코드만 읽습니다.
- 정정 이벤트(`order.corrected`)는 주문별 근거가 있을 때만 발행합니다.
- 다른 도메인에 필요한 변경은 `contracts/` 변경 요청 이슈로 요청합니다. 상대 도메인 코드를 직접 고치지 않습니다.

## 5. 데이터와 보안

- `data/`와 원본 데이터(REES46, BC카드, AI Hub)는 커밋하지 않습니다. 저장소에는 집계 결과만 둡니다.
- AI Hub 원천데이터는 외부 반출 불가 조건을 따릅니다.
- 시험 전용 변형(holdout) 설정은 저장소 밖에 두고, 저장소에는 SHA-256 해시만 커밋합니다 (기획안 6.5절). 모델을 만든 담당이 시험 전용 변형을 보거나 만들지 않게 합니다.
- `.env`, 키, 토큰은 커밋하지 않고 출력하지도 않습니다. 환경 변수 예시는 `.env.example`에 둡니다.
- Tableau Public에는 생성 데이터와 집계 결과만 올립니다.
- 보안 설계는 기획안 9장을 따릅니다. 코드에서 지킬 규칙은 아래와 같습니다.
  - 비밀번호는 Argon2id 해시로만 저장합니다. 비밀번호, 토큰, 추가 인증 값, 계좌번호 전체는 로그에 남기지 않습니다.
  - 카드번호 · CVC 입력 필드를 만들지 않습니다. 결제 수단은 토큰 ID로만 다룹니다.
  - 결제 금액은 서버에서 상품 테이블로 계산하고, 앱이 보낸 금액을 그대로 쓰지 않습니다.
  - 조회 API는 토큰의 사용자 ID로 소유자를 확인합니다. SQL은 파라미터 바인딩만 쓰고, 앱에서 `dangerouslySetInnerHTML`을 쓰지 않습니다.
  - 서비스는 자기 PostgreSQL 역할과 Redis ACL 범위만 씁니다. 새 서비스 간 통신이 필요하면 NetworkPolicy 허용 목록에 추가합니다.
  - 데이터 저장소와 관리 도구(MLflow, Airflow, Kafka UI)는 외부에 노출하지 않습니다.
  - 서비스 비밀값은 k8s Secret으로만 주입합니다. 이미지는 Non-root로 실행하고, 외부 GitHub Action은 커밋 SHA로 고정합니다.
  - Gitleaks · Trivy 검사에 걸린 변경은 우회하지 않고 고칩니다. Trivy 예외는 `.trivyignore`에 사유와 함께 적습니다.

## 6. 협업 규칙 (기획안 19.3절)

- **작업 단위**: 모든 작업은 이슈에서 시작합니다. 착수 전에 이슈에 완료 기준, 입력 데이터, 인터페이스 영향 여부, 추정 공수를 적습니다.
- **브랜치**: `main`에서 이슈 단위로 만듭니다. 이름은 `<도메인>/<이슈번호>-<작업>`이며, 도메인은 `risk`, `reco`, `platform` 중 하나입니다. 예: `platform/1-claude-skills`. 수명은 1~3일입니다.
- **커밋 메시지**: `[이름] YYYY-MM-DD 요약`. 예: `[설호현] 2026-12-13 Claude 프로젝트 스킬 2종 추가`
- **PR**
  - 변경은 400줄 이하를 권장합니다.
  - 본문에 목적(왜), 추가 사항(무엇을), 관련 이슈를 적습니다.
  - 그 PR로 끝나는 이슈는 `Closes #번호`, 여러 PR에 걸친 이슈는 `Refs #번호`로 연결합니다.
  - PR 제목에는 이슈 번호를 넣지 않습니다. squash merge가 PR 번호를 자동으로 붙입니다.
- **병합**: squash merge만 씁니다. main에는 PR로만 반영하고, 작성자가 자기 PR을 직접 병합합니다. 공동 영역 PR은 상대 담당에게 리뷰가 자동으로 요청되지만 병합을 막지는 않습니다.
- **라벨**: 도메인 `team:risk` · `team:reco` · `team:platform`, 유형 `type:feature` · `type:contract` · `type:experiment` · `type:release` · `type:request`, 장애 `ci-failure` · `incident`
- **기록 위치** (기획안 19.6절): 결정 기록 `docs/adr/`, 검증 · 분석 결과 `docs/results/`, 회의록 `docs/meetings/`, 주간 보고 `docs/weekly/`, 장애 보고서 `docs/incidents/`, 각종 명세 `docs/specs/`

## 7. AI 도구 작업 규칙

- **커밋, push, PR 생성 · 병합은 사람이 직접 합니다.** AI는 변경을 준비하고 실행할 명령을 안내하는 데까지만 합니다.
- 여러 파일에 걸친 변경은 하기 전에 무엇을, 왜 바꾸는지 먼저 설명합니다.
- 문서, 주석, 커밋 메시지, 이슈 · PR 본문은 한국어로 씁니다.
- 이 파일에 없는 규칙이 필요해 보이면 임의로 정하지 않고 제안만 합니다.

## 8. 기술 스택 (기획안 5.1절)

- 실행 환경: Kubernetes(로컬 kind 또는 k3d, AWS EC2 k3s), Helm, 대체용 Docker Compose
- 데이터 · ML: Python(FastAPI, Polars, PySpark, LightGBM, SHAP, MLflow), Kafka(Strimzi), Redis, PostgreSQL, DuckDB, Airflow, Spark Structured Streaming
- 앱: React Native(Expo, TypeScript, Expo Router), Expo SecureStore
- CI/CD · 운영: GitHub Actions, pytest, ruff, Prometheus · Grafana, Locust, Tableau
- 보안: Argon2id, JWT, NetworkPolicy, Ingress(Traefik), cert-manager, Gitleaks, Trivy, Dependabot

## 9. 실행과 테스트

아직 없습니다. 개발 환경 작업(WBS 1.1) 후 `make up`, `make test` 등 실행 명령을 여기에 추가합니다.
