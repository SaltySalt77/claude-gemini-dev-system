# Getting Started

이 문서는 SnackAI 프론트엔드 프로젝트의 로컬 개발 환경 설정 및 실행 방법을 안내합니다.

## Prerequisites

- Node.js (v20 이상 권장)
- npm

## Repository Setup

```bash
git clone git@github.com:seam-tech/Snacks_FE.git
cd Snacks_FE
npm install
```

## Environment Variables

> **주의**: `.env` 파일은 절대 커밋하지 않는다.
> 로컬 환경 변수 설정은 `.env.local` 파일 등을 사용합니다. 필요한 경우 팀 내 공유되는 변수를 받아서 설정하세요.

## Running Locally

개발용 로컬 서버를 실행합니다:

```bash
npm run dev
```

서버가 실행되면 [http://localhost:3000](http://localhost:3000) 에서 확인할 수 있습니다.

## Troubleshooting

- 포트가 충돌하는 경우 `npm run dev -- -p 3001` 처럼 포트를 변경하여 실행합니다.
- 패키지 관련 오류 발생 시 `node_modules` 폴더 및 `package-lock.json` 파일을 삭제한 뒤 `npm install`을 다시 실행해 보세요.
