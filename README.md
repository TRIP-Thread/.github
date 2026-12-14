# TRIP THREAD · GitHub Configuration

TRIP THREAD 프로젝트의 공통 협업 환경 및 GitHub 설정을 관리하는 저장소입니다.

## Repository

| Repository | Description |
| --- | --- |
| main-client | 프론트엔드 |
| main-server | 백엔드 |
| plan | 기획서, 요구사항·정책 명세, WBS 및 프로토타입 |
| docs | ERD, API 명세, 개발 컨벤션 및 최종 산출물 |
| .github | 공통 협업 환경 및 템플릿 관리 |

## GitHub 환경 설정 현황

- [x] Organization 및 FE/BE Repository 생성
- [x] 공통 Issue Template 설정
- [x] 공통 Pull Request Template 설정
- [x] FE/BE Issue Label 설정
- [x] main / develop 브랜치 생성
- [x] PR Merge 방식 설정
- [x] CodeRabbit 연동 및 동작 확인
- [x] 개발 및 커밋 컨벤션 확정 *(BE/FE 확정 완료 · `docs/conventions/`)*
- [x] FE/BE별 AI 코드 리뷰 기준 확정 및 `.coderabbit.yaml` 반영 *(`main-server#4`, `main-client#4`)*
- [x] CI 환경 구축 *(`main-server` Backend CI · `main-client` Frontend CI 반영 완료)*

## 공통 템플릿

FE와 BE 저장소에 다음 템플릿이 공통 적용됩니다.

### Issue Template

- Feature : 신규 기능 개발
- Bug : 오류 수정
- Refactor : 코드 품질 및 구조 개선

### Pull Request Template

- 관련 이슈
- 작업 내용
- 스크린샷 및 테스트 결과
- 리뷰 요청 사항
- 체크리스트

공통 템플릿의 변경은 .github 저장소에서 관리합니다.

## AI Code Review

CodeRabbit을 FE/BE 저장소에 연동하였습니다.

PR 생성 시 AI 코드 리뷰를 활용하며,
필요한 경우 다음 명령어를 PR 댓글에 입력하여
수동으로 리뷰를 요청할 수 있습니다.

- `@coderabbitai review`
- `@coderabbitai full review`

AI 리뷰는 개발자 리뷰를 보조하는 목적으로 사용합니다.
세부 리뷰 기준은 각 저장소의 `.coderabbit.yaml`과 `docs` 저장소의 `conventions/coderabbit-ci-test.md`에서 관리합니다.

## 협업 가이드

브랜치 전략, PR 병합 방식 및 개발 프로세스는
[CONTRIBUTION.md](./CONTRIBUTION.md)를 참고해 주세요.
