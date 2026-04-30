# Code Style & Conventions

## General

- 사용 기술: Next.js PWA, React 19, TypeScript, Tailwind CSS, shadcn/ui
- 상태 관리: Zustand (클라이언트 상태), TanStack Query (서버 상태)
- 포맷팅: ESLint, Prettier (권장)

## Naming

| 대상 | 규칙 | 예시 |
| :--- | :--- | :--- |
| 변수 | `camelCase` | `userName`, `totalPrice`, `userList` |
| 상수 | `UPPER_SNAKE_CASE` | `API_BASE_URL`, `MAX_RETRY_COUNT` |
| 함수 | `camelCase` (주로 동사로 시작) | `getUserInfo()`, `calculateTotal()` |
| 클래스 | `PascalCase` | `UserService`, `ProductModel` |
| 컴포넌트 | `PascalCase` | `UserProfile.tsx`, `SubmitButton.jsx` |
| 불리언 | `is/has/should/can` + `PascalCase` | `isLoggedIn`, `hasError`, `shouldUpdate` |
| 이벤트 핸들러 | `handle` + `Action` | `handleClick`, `handleFormSubmit` |
| CSS 클래스 | `kebab-case` | `btn-primary`, `nav-menu__item` |
| 파일명 (커스텀 훅 등) | `camelCase` | `useCustomHook.ts`, `useAuth.js` |
| 파일명 (일반) | `kebab-case` | `string-utils.js`, `api-client.ts` |
| 폴더명 | `kebab-case` | `user-profile`, `shared-components` |
| Union Type (TS) | `type` 예약어 + `PascalCase` | `type UserRole = 'admin' \| 'user';` |
| 객체 타입 (TS) | `interface` 예약어 + `I` 접두사 + `PascalCase` | `interface IUserData { ... }`, `interface IFetchOptions { ... }` |

## React & Next.js Conventions

- **컴포넌트 작성**: 함수형 컴포넌트 (`const Component = () => {}`)를 권장하며, 파일당 하나의 주요 컴포넌트만 작성합니다.
- **상태 관리**: 서버 상태는 `TanStack Query`를 우선적으로 사용하며, 전역 UI/클라이언트 상태는 `Zustand`를 사용합니다.
- **스타일링**: `Tailwind CSS`를 사용하며, 공통 UI는 `shadcn/ui` 패턴을 활용하여 일관성을 유지합니다.
- **PWA 고려**: 모바일 세로 화면을 기준으로 반응형 설계하며, 스와이프 제스처 등 PWA 특화 UX/UI 구조를 준수합니다.

## Git Convention

### Branch Structure
- `main` — 배포 전용. 직접 커밋 금지
- `develop` — 개발 메인. 모든 PR의 기본 타겟
- `feature/YYYYMMDD-이슈번호` — 기능 개발
- `bug/YYYYMMDD-이슈번호` — 버그 수정
- `chore/YYYYMMDD-이슈번호` — 설정/환경 작업
- `hotfix/YYYYMMDD-이슈번호` — 긴급 수정
- `release/vX.Y.Z` — 배포 점검

### Commit Message
- 형식: `Type: description` (단, `: ` 이후의 첫 글자는 반드시 영어 소문자)
- Type 종류:
  - Feat: 새로운 기능 추가
  - Fix: 버그 수정
  - Docs: 문서 수정
  - Style: 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음)
  - Refact: 코드 리팩토링
  - Test: 테스트 코드 추가/수정
  - Chore: 빌드 업무, 패키지 매니저 설정 등
  - Design: CSS 등 UI 디자인 변경 및 레이아웃 통일
  - Comment: 주석 추가 및 변경
  - Rename: 파일 혹은 폴더명 수정
  - Remove: 파일 삭제

