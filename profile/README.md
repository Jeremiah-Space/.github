# 예레미야 스페이스 (Jeremiah Space)

> 교회·기관을 위한 **템플릿 기반 웹서비스 + AI 코파일럿**을 설계·개발하는 프로덕트 스튜디오  
> Template-driven Web & AI Products for Churches, Institutions and Teams

---

## 🏛️ What is Jeremiah Space?

예레미야 스페이스는 **교회, 비영리기관, 학과·연구실**과 같은 조직이  
제한된 예산과 인력 안에서도 **프로덕션급 웹서비스와 AI 도구**를 사용할 수 있도록 돕는 디지털 프로덕트 스튜디오입니다.

우리는 다음과 같은 방향성을 지향합니다.

- **템플릿 기반 구축**:  
  검증된 템플릿과 컴포넌트 시스템으로, 빠르고 안정적인 초기 구축
- **CMS & 운영 중심 설계**:  
  목회자/행정 담당자/실무자가 직접 콘텐츠를 관리할 수 있는 구조
- **AI·데이터 활용**:  
  설교/공지/새가족/교육/출석/문의 데이터를 기반으로 한 코파일럿·챗봇·대시보드
- **실제 운영이 가능한 수준의 품질**:  
  단순 랜딩 페이지를 넘어, **“지속적으로 운영 가능한”** 웹서비스 지향

---

## 📦 Product Lines

예레미야 스페이스 조직 내 주요 제품 라인업은 다음과 같습니다.

### 1) 템플릿 포털 (Jeremiah Template Portal)

- **설명**:  
  교회/기관/학과/연구실을 위한 **홈페이지 템플릿 카탈로그 & 비교 포털**
- **핵심 기능**
  - 템플릿 카탈로그(19+종, TYPE/Compact 라인 등)
  - 기능별 비교표 (썸네일/영상/일정/배너/퀵메뉴/소개/SNS 등)
  - 라이브 데모 링크, 타겟·컨셉 설명
  - 구축 신청 플로우(`/apply`)
- **기술 스택**
  - Next.js 14 (App Router), TypeScript, Tailwind CSS
  - Vercel, PostgreSQL(선택), Headless CMS(향후)

> 이 조직의 대표 레포지토리: `template-portal` (예: `jeremiah-space/template-portal`)

---

### 2) 교회 홈페이지 3단계 플랜 (David Plans)

교회 규모와 예산에 따라 **3단계 플랜**을 제공합니다.

- **소년 다윗 (Basic Production)**  
  - 개척·미자립, 평균 출석 15명 이하, 교인 20명 이하 우선  
  - 제작비: **0원 (헌물 플랜)**  
  - 구성: 최대 5페이지 (교회 소개 / 예배 안내 / 공지 / 오시는 길 등)

- **장군 다윗 (Expert Production)**  
  - 평균 출석 16~199명  
  - 제작비: **최근 2개월 주일예배 평균 출석 × 1만원**  
    - 예) 50명 → 50만원, 100명 → 100만원  
  - 구성: 6~11페이지, 설교/공지/주보/사역 소개 + 기본 CMS

- **다윗 왕 (Professional Production)**  
  - 평균 출석 200명 이상  
  - 제작비: **200만원부터 (기능·페이지·연동 범위에 따른 견적제)**  
  - 구성: 포도원교회 수준의 풀 CMS  
    - 설교/주보/게시판/새가족/교육/헌금/출석/AI 챗봇/관리자 대시보드 등

> 실제 구현 레퍼런스: `podowon-church` (예: `jeremiah-space/podowon-church`)  
> – Next.js + PostgreSQL + Prisma + shadcn/ui 기반 교회 전용 CMS

---

### 3) AI Copilot & Internal Tools

- **EMS / 행정 / 문서용 RAG 코파일럿**  
  - 내부 문서/메뉴얼/정책 기반 QA 시스템
- **교회 운영 챗봇**  
  - 예배 시간, 위치, 헌금 안내, 새가족 등록, 공지 안내 등 FAQ 응답
- **운영자 도구**
  - 콘텐츠 퍼블리시 모델(DRAFT → PUBLISHED)
  - 리소스 라이브러리, 배너/팝업 관리 등

해당 제품군은 별도 레포지토리(예: `*-copilot`, `*-rag`, `*-dashboard`)로 구성됩니다.

---

## 🧱 Tech Stack

예레미야 스페이스 조직 전반에서 공통적으로 사용하는 기술 스택입니다.

### Web / Frontend

- **Framework**: Next.js (14+ / App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS, CSS Modules
- **UI Library**: shadcn/ui (Radix UI 기반), Framer Motion, Swiper 등
- **Images**: `next/image` 기반 최적화

### Backend / Data

- **Runtime**: Node.js (18+)
- **DB**: PostgreSQL (Neon, Supabase 등 PaaS 활용)
- **ORM**: Prisma
- **Validation**: Zod
- **Auth & Security**: JWT(HttpOnly), bcrypt, Rate limiting, Middleware 보호

### DevOps / Infra

- **Hosting**: Vercel (Next.js 최적화)
- **DB Hosting**: Neon / Supabase / 기타 managed PostgreSQL
- **CI/CD**: Vercel + GitHub Actions (레포별 상이)
- **Monitoring**: 추후 Sentry/Logflare/Vercel Analytics 연동

---

## 🗂 Repository Overview

> 실제 레포지토리 이름과 상태는 조직 구조 확정 후 갱신됩니다.

| Repository | 설명 | 상태 |
|------------|------|------|
| `template-portal` | 예레미야 템플릿 포털 (Next.js 14, 템플릿 카탈로그/비교/신청) | Production |
| `podowon-church` | 포도원교회 웹사이트 & CMS (다윗 왕 플랜 레퍼런스) | Production |
| `church-starter-basic` | 소년 다윗 플랜용 최소 교회 스타터 템플릿 | Planned |
| `church-starter-expert` | 장군 다윗 플랜용 표준형 교회 스타터 템플릿 | Planned |
| `jeremiah-ai-copilot` | 교회/행정/문서용 RAG 기반 AI 코파일럿 | WIP |
| `design-system` | 공통 UI 컴포넌트 & 디자인 토큰 (Tailwind/샤드CN 기반) | Planned |

---

## 🤝 How We Work

- **언어**
  - 코드/커밋/이슈: **영어** 우선
  - 기획 문서/README/위키: **한국어 + 필요한 부분만 영어 병기**
- **브랜치 전략** (예시)
  - `main`: Production
  - `develop`: Staging/통합
  - `feature/*`: 기능 단위 브랜치
- **커밋 메시지 컨벤션** (예시)
  - `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:` prefix 사용

각 레포지토리별 실제 컨벤션은 레포 내부 `CONTRIBUTING.md`를 따릅니다.

---

## 📄 License

- 각 프로젝트는 별도의 라이선스를 가질 수 있습니다.  
- 공개 레포지토리는 레포지토리 내 `LICENSE` 파일을 기준으로 사용 범위를 확인해 주세요.
- 일부 레포지토리는 **클라이언트 전용 / 비공개 프로젝트**로 운영됩니다.

---

## 📬 Contact

- Email: **alber4323@naver.com** (프로젝트·제휴·문의)  
- Primary Language: Korean (한국어)  
- Location: Seoul, Republic of Korea (UTC+9)

---

예레미야 스페이스는  
“**예산의 크기가 아니라, 사역의 무게에 맞는 디지털 홈**”을 만드는 것을 목표로 합니다.  
이 조직의 레포지토리는 그 목표를 향한 다양한 실험과 프로덕션 결과물들입니다.
