# Contributing Guide

TRIP THREAD 프로젝트의 공통 개발 및 협업 가이드입니다.
FE 및 BE 저장소에 동일하게 적용합니다.

## 1. Branch Strategy

| Branch | Description |
| --- | --- |
| `main` | 안정적인 배포용 브랜치 |
| `develop` | 기능 개발 및 통합 브랜치 (Default) |
| `feat/*` | 신규 기능 개발 |
| `fix/*` | 오류 수정 |
| `refactor/*` | 코드 구조 및 품질 개선 |
| `style/*` | UI 및 스타일 변경 |
| `docs/*` | 문서 작성 및 수정 |
| `test/*` | 테스트 코드 작성 및 수정 |
| `chore/*` | 환경 설정 및 기타 작업 |
| `build/*` | 빌드 및 의존성 관련 변경 |
| `ci/*` | CI/CD 설정 변경 |

### Branch Rules

- 모든 작업 브랜치는 최신 `develop` 브랜치를 기준으로 생성합니다.
- `main` 및 `develop` 브랜치에 직접 Push하지 않습니다.
- 모든 변경 사항은 Pull Request를 통해 반영합니다.
- `main`에는 배포 가능한 안정적인 코드만 반영합니다.

## 2. Git Convention

### 2.1. Branch Naming Convention

브랜치명은 작업 유형, 이슈 번호, 작업 내용을 포함합니다.

```text
{type}/{issue-number}-{description}
```

- 작업 유형과 작업 내용은 영문 소문자로 작성합니다.
- 단어 사이는 하이픈(-)으로 구분합니다.

**Example**

```text
feat/12-websocket-connection
fix/15-duplicate-message
refactor/18-chat-service
style/20-feed-layout
chore/1-project-init
```

### 2.2. Commit Message Convention

```text
[TYPE] #이슈번호 작업 내용
```

- TYPE은 대문자로 작성합니다.
- 작업 내용은 변경 사항을 파악할 수 있도록 명확하게 작성합니다.
- 하나의 커밋에는 가능한 한 하나의 목적을 담습니다.
- 관련 이슈 번호를 포함합니다.

**Example**

```text
[FEAT] #12 WebSocket 연결 및 STOMP 설정
[FEAT] #12 채팅 메시지 송수신 기능 구현
[FIX] #15 채팅 메시지 중복 수신 오류 수정
[REFACTOR] #18 채팅 서비스 구조 개선
[TEST] #12 채팅방 접근 권한 테스트 추가
[CHORE] #1 프로젝트 초기 환경 설정
```

### 2.3. Pull Request Title Convention

커밋 메시지와 동일한 형식을 사용합니다.

```text
[TYPE] #이슈번호 작업 내용
```

**Example**

```text
[FEAT] #12 실시간 채팅 기능 구현
[FIX] #15 채팅 메시지 중복 수신 오류 수정
[STYLE] #20 피드 상세 화면 UI 구현
```

### 2.4. Type

| Type | Branch Prefix | Description |
| --- | --- | --- |
| `FEAT` | `feat` | 신규 기능 추가 |
| `FIX` | `fix` | 버그 및 오류 수정 |
| `REFACTOR` | `refactor` | 기능 변경 없는 코드 구조 및 품질 개선 |
| `STYLE` | `style` | UI 및 스타일 변경 |
| `DOCS` | `docs` | 문서 작성 및 수정 |
| `TEST` | `test` | 테스트 코드 작성 및 수정 |
| `CHORE` | `chore` | 기타 설정 및 유지보수 작업 |
| `BUILD` | `build` | 빌드 및 의존성 관련 변경 |
| `CI` | `ci` | CI/CD 설정 변경 |

## 3. Issue Management

모든 개발 작업은 Issue를 기반으로 진행하는 것을 원칙으로 합니다.

### Issue Template

공통 `.github` 저장소에서 제공하는 템플릿을 사용합니다.

| Template | Description |
| --- | --- |
| Feature | 신규 기능 개발 |
| Bug | 버그 및 오류 수정 |
| Refactor | 코드 구조 및 품질 개선 |

### Issue Rules

- 작업 내용을 명확하게 작성합니다.
- 관련 Label을 지정합니다.
- Assignee를 지정하여 담당자를 명확히 합니다.
- Issue의 TODO 목록을 통해 작업 진행 상황을 관리합니다.
- 관련 PR에 Issue 번호를 연결합니다.

## 4. Development Workflow

1. 작업에 해당하는 Issue를 생성합니다.
2. 최신 develop 브랜치를 가져옵니다.
3. Issue에 해당하는 작업 브랜치를 생성합니다.
4. 기능 개발 및 Commit을 진행합니다.
5. 작업 브랜치를 원격 저장소에 Push합니다.
6. develop 브랜치를 대상으로 Pull Request를 생성합니다.
7. CodeRabbit AI 코드 리뷰를 확인합니다.
8. 필요한 수정 사항을 반영합니다.
9. 팀원에게 코드 리뷰를 요청합니다.
10. 팀원 승인 이후 PR을 Merge합니다.
11. 작업 브랜치를 정리합니다.

### Git Command Example

```bash
# develop 브랜치 이동
git switch develop

# 최신 코드 가져오기
git pull origin develop

# 작업 브랜치 생성
git switch -c feat/12-websocket-connection

# 변경 사항 추가
git add .

# 커밋
git commit -m "[FEAT] #12 WebSocket 연결 구현"

# 원격 저장소에 Push
git push -u origin feat/12-websocket-connection
```

Push 이후 GitHub에서 Pull Request를 생성합니다.

## 5. Pull Request

### 5.1. Pull Request Rules

- 공통 Pull Request Template을 사용합니다.
- 기능 개발 PR의 대상 브랜치(base)는 develop으로 설정합니다.
- 관련 Issue를 연결합니다.
- 주요 변경 사항과 테스트 결과를 작성합니다.
- UI 변경 시 스크린샷 또는 동작 화면을 첨부합니다.
- 중점적으로 검토받고 싶은 사항을 작성합니다.
- 팀원 1명 이상의 Approve 이후 Merge합니다.

관련 Issue는 다음과 같이 연결합니다.

```text
Closes #12
```

### 5.2. Merge Strategy

| Source | Target | Merge Method |
| --- | --- | --- |
| 작업 브랜치 | develop | Squash and Merge |
| develop | main | Create a Merge Commit |

#### Squash and Merge

작업 브랜치의 여러 커밋을 하나의 커밋으로 합쳐
develop 브랜치에 반영합니다.

develop 브랜치의 커밋 이력을 기능 및 이슈 단위로 관리합니다.

#### Create a Merge Commit

develop 브랜치의 개발 이력을 유지한 상태로
main 브랜치에 반영합니다.

배포 시 사용합니다.

### 5.3. Branch Cleanup

- 작업 브랜치는 PR 병합 이후 자동 삭제하도록 설정합니다.
- main 및 develop 브랜치는 지속적으로 유지합니다.
- 장기 유지 브랜치는 자동 삭제되지 않도록 주의합니다.

## 6. Code Review

### 6.1. Review Process

코드 리뷰는 AI 1차 리뷰와 개발자 2차 리뷰로 진행합니다.

1. PR 생성
2. CodeRabbit AI 코드 리뷰
3. PR 작성자의 리뷰 결과 검토
4. 필요한 수정 사항 반영
5. 팀원의 코드 리뷰
6. 최종 검토 및 Approve
7. PR Merge

### 6.2. AI Code Review

FE 및 BE 저장소에 CodeRabbit을 연동하여
AI 기반 코드 리뷰를 활용합니다.

필요한 경우 PR 댓글에 다음 명령어를 입력하여
수동으로 리뷰를 요청할 수 있습니다.

| Command | Description |
| --- | --- |
| `@coderabbitai review` | 코드 리뷰 요청 |
| `@coderabbitai full review` | 전체 변경 사항에 대한 코드 리뷰 요청 |

- AI 리뷰는 개발자 리뷰를 보조하는 목적으로 사용합니다.
- AI가 제안한 내용을 무조건 반영하지 않습니다.
- 리뷰 결과의 타당성을 개발자가 직접 판단합니다.
- FE/BE별 세부 리뷰 기준은 각 저장소의 `.coderabbit.yaml`과 `docs/conventions/coderabbit-ci-test.md`를 따릅니다.

### 6.3. Developer Code Review

- 요구사항에 맞게 구현되었는지 확인합니다.
- 기존 기능에 영향을 미치지 않는지 확인합니다.
- 예외 상황과 오류 처리가 적절한지 확인합니다.
- 코드의 가독성, 유지보수성 및 재사용성을 확인합니다.
- 리뷰 의견은 구체적인 근거와 함께 작성합니다.

## 7. Security

- API Key, DB 비밀번호, JWT Secret 등 민감 정보를 커밋하지 않습니다.
- 민감 정보는 환경변수 또는 별도의 설정 파일로 관리합니다.
- 환경변수 및 민감 정보가 포함된 파일은 .gitignore에 등록합니다.
- PR 생성 전 불필요한 디버깅 로그와 테스트 데이터를 확인합니다.

## 8. Development Conventions & Guidelines

상세 개발 컨벤션과 아키텍처·API·리뷰·CI 기준은 이중 관리를 방지하기 위해 **`TRIP-Thread/docs` 저장소 (`conventions/`)**를 단일 원본(SSOT)으로 관리합니다.

| 항목 | 상태 | 핵심 요약 | 상세 문서 (`docs`) |
| --- | :---: | --- | --- |
| 프로젝트 폴더 및 패키지 구조 | 확정 | BE 도메인형(`com.tripthread.{global, domain}` · `trip` 통일), FE 도메인별 `views`/`components`/`api` 분리 | [project-structure.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/project-structure.md) |
| Backend Coding Convention | 확정 | Java 21 · Spring Boot 4.2.0 · Maven(`mvnw`) · MyBatis 4.1.0, Service 인터페이스 분리, HTTP DTO `record` + 모델 명시적 Lombok(`@Data` 금지), `#{}` 바인딩·외부 API 트랜잭션 분리 | [backend-convention.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/backend-convention.md) |
| Frontend Coding Convention | 확정 | Vue 3 · Vite · JavaScript · `<script setup>` · Pinia · Axios 단일 인스턴스 · Tailwind CSS · Oxlint/ESLint/Prettier (`semi: false`) | [frontend-convention.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/frontend-convention.md) |
| API & DTO Convention | 확정 | `/api/v1/{복수명사}`, `ApiResponse<T>`(삭제 포함 `200 OK`), 오프셋(`page=0`)/커서(채팅) 페이징, JWT Access + `HttpOnly` Refresh 쿠키, `multipart/form-data` 단일 업로드, 2인 도메인 계약 | [api-convention.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/api-convention.md) |
| 예외 처리 및 에러 코드 | 확정 | 평탄한 `ErrorResponse(success, code, message, errors, details, timestamp)`, `ErrorCode`·`BusinessException`·`GlobalExceptionHandler` + Security 401/403 통일, `{도메인}_{원인}` 에러 코드 | [error-handling.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/error-handling.md) |
| FE/BE CodeRabbit 리뷰 기준 | 확정 (BE/FE 적용 완료) | 한국어(`ko-KR`) + `chill` 프로필, 계층·보안·MyBatis·트랜잭션·낙관적 락·인증 토큰 보관 중심 `path_instructions` (각 레포 `.coderabbit.yaml` 적용 완료) | [coderabbit-ci-test.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/coderabbit-ci-test.md) |
| CI/CD 및 테스트 범위 | CI 적용 완료 / CD 추후 | PR 시 BE `./mvnw -B test` · FE `npm run lint` + `format:check` + `build` 자동 검증, 핵심 비즈니스 불변식 단위·슬라이스 테스트 중심 + 12/19~20 통합 시나리오(`TC-01~53`) | [coderabbit-ci-test.md](https://github.com/TRIP-Thread/docs/blob/main/conventions/coderabbit-ci-test.md) |
