# Architecture Overview

이 문서는 AI 기반 숏 인터랙션 플랫폼 **Snacks** 의 아키텍처 구성을 정의합니다.

## 구성 요소

- **FE (클라이언트)**: Next.js PWA (모바일 기반 웹앱 구조)
- **BE Main (메인 서버)**: Kotlin / Spring Boot (비즈니스 로직, 결제, 랭킹 등)
- **BE AI (AI 전용 서버)**: Python / FastAPI (순수 AI 채점 및 내러티브 작업만 담당)
- **Queue (메시지 브로커)**: RabbitMQ (메인 서버와 AI 서버 간 작업 전달)

## 데이터 레이어

- **RDBMS**: PostgreSQL (원시 점수 저장, 영구 데이터 보존 등)
- **In-Memory DB**: Redis (랭킹 Sorted Set, 세션 관리)
- **Storage**: Cloudflare R2 (이그레스 무료, 이미지/오디오 애셋 저장)

## 인프라

- **Orchestration / 배포**: k3s, ArgoCD, GHCR (런칭 시 Hetzner US 스케일 1 사용)
- **Network**: Cloudflare CDN & Tunnel, NGF
- **광고**: Google Ad Manager (GAM) Rewarded Video
- **결제**: Lemon Squeezy (해외), 토스페이먼츠 (국내)
- **AI/생성 모델**: 
  - Gemini 3.1 Flash-Lite (채점)
  - Gemini 3 Flash (내러티브)
  - Nano Banana 2 (이미지 생성)
  - Lyria 3 Clip (음원 생성)
