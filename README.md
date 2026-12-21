# NRNL | NO RUN NO LIFE — Frontend

> 러닝·복싱 운동 기록과 컨디션을 관리하고, 운동 패턴을 확인하며 AI 운동 코칭을 받을 수 있는 웹 서비스입니다.

[Backend Repository](https://github.com/kdongd/NRNL-Backend) · [기술 블로그](https://kdongd.tistory.com/) · [UI 개편 과정](https://github.com/kdongd/NRNL-Frontend/pull/4)

## 프로젝트 소개

운동 시간과 거리뿐 아니라 운동 강도(RPE), 통증, 만족도, 컨디션 등 개인의 운동 상태를 기록하고 돌아볼 수 있도록 만든 개인 프로젝트입니다. Java·Spring Boot로 개발한 백엔드와 React 프론트엔드를 연결해 운동 데이터 관리, 통계 시각화, 인증 및 AI 코칭을 구현했습니다.

본 문서는 [PR #5](https://github.com/kdongd/NRNL-Frontend/pull/5)의 프론트엔드 구현 기준입니다. 대시보드에 이어 커뮤니티·크루·프로필 관리 화면과 입장 화면을 지원합니다. 백엔드의 Kakao 로그인 및 주간 운동 리포트는 아직 프론트엔드에 연동되지 않았습니다.

## 서비스 화면

프론트엔드 개편 PR #4에 기록된 화면입니다.

| 대시보드 및 운동 잔디 | 운동 통계 |
|---|---|
| <img width="360" alt="대시보드" src="https://github.com/user-attachments/assets/a786313c-6962-4532-9eb4-5f6d85c04625" /> | <img width="360" alt="운동 통계" src="https://github.com/user-attachments/assets/224267f0-807b-49b1-ae62-cf6a1da9b00b" /> |
| <img width="360" alt="운동 잔디" src="https://github.com/user-attachments/assets/4539f12d-a0ae-48ed-8382-2e6a5d4b74ec" /> | <img width="360" alt="통계 상세" src="https://github.com/user-attachments/assets/63a7d0fc-ac22-4e8e-b78e-c595a4048518" /> |

| 운동 기록 | AI 코칭 |
|---|---|
| <img width="360" alt="운동 기록" src="https://github.com/user-attachments/assets/1e1a6bbf-099b-4744-a66d-331ebf082848" /> | <img width="360" alt="AI 운동 코칭" src="https://github.com/user-attachments/assets/bc9403ee-31d0-458f-bec4-edad8b62b9b6" /> |

첫 화면·로그인·회원가입, 운동 수정·컨디션 입력 등 나머지 화면과 개편 전후 비교는 [PR #4](https://github.com/kdongd/NRNL-Frontend/pull/4)에서 확인할 수 있습니다.

## 기술 스택

| 구분 | 기술 |
|---|---|
| Language | JavaScript (ES6+) |
| UI | React 19 |
| Build | Vite 8 |
| Routing | React Router DOM 7 |
| Styling | CSS3 |
| HTTP Client | Fetch API |
| Chart | Chart.js 4, react-chartjs-2 5 |
| Authentication | JWT Access Token |
| Package Manager / Lint | npm, Oxlint |

## 주요 기능

### 1. 사용자 인증 및 계정 관리

- 이메일·비밀번호 회원가입 및 로그인, Google 로그인
- JWT 기반 로그인 상태 관리와 인증 페이지 접근 제어
- 닉네임 설정·조회 및 중복 검사
- 마이페이지에서 회원 프로필 생성·조회·수정
- 백엔드가 지원하는 리프레시 토큰·Kakao 계정 연결 등은 아직 프론트엔드에 연동되지 않은 기능입니다.

### 2. 대시보드

- 이번 달 운동 기록 요약
- 월간 운동 캘린더 및 최근 운동 기록
- 연간 운동 활동 히트맵(운동 잔디)
- 운동 데이터를 기반으로 한 상태 판정 결과 확인

### 3. 운동 기록 관리

| 러닝 | 복싱 | 공통 |
|---|---|---|
| 운동 거리 | 총 운동 라운드 | 운동 날짜 및 시간 |
| 평균 페이스 | 운동 구성 항목 | 운동 소요 시간 |
| 평균 심박수 | | 운동 메모 |

- 운동 기록 등록·조회·수정·삭제
- 날짜·운동 종목 등 조건에 따른 기록 검색·정렬
- 유형별 상세 입력 폼 제공
- 동일한 운동 입력 컴포넌트로 등록·수정 화면 재사용

### 4. 운동 컨디션 관리

- 운동 자각도(RPE), 통증 부위 및 통증 강도
- 운동 만족도, 운동 후 컨디션 및 메모
- 운동량뿐 아니라 운동 강도와 신체 상태도 함께 확인할 수 있도록 구성

### 5. 운동 통계

- 기간별 운동 기록 및 러닝·복싱 통계
- 운동 횟수와 운동량, 컨디션 관련 데이터 확인
- Chart.js 기반 운동 데이터 시각화

### 6. AI 운동 코칭

- 누적 운동 기록 및 컨디션에 따른 상태 판정 결과 확인
- LLM을 활용한 개인 맞춤형 AI 코칭 요청 및 응답 결과 표시, 최근 저장된 코칭 조회
- 입력 데이터 부족 또는 AI 호출 실패 시 안내 및 규칙 기반 판정 표시
- 실제 규칙 기반 판정, 캐시, LLM 호출 및 외부 장애 처리는 Spring Boot 백엔드에서 수행

### 7. 입장 화면 및 크루

- 무한성 대문에서 입장하면 대시보드로 이동하며, 붓글씨 배너와 모바일 하단 메뉴를 유지합니다.
- 게스트도 공개 화면을 둘러볼 수 있으며 개인 기능은 로그인으로 안내합니다.
- 크루 목록·상세, 이름·운동 종목·모집 상태 필터, 가입 신청 및 취소를 지원합니다.
- 크루장은 가입 승인·거절, 크루 수정·삭제, 크루원 강제퇴출 및 권한 이전을 할 수 있습니다.
- 백엔드에 본인 신청 조회 API가 없어 신청한 브라우저에서 신청 취소를 지원합니다.
- 사용자에게 사용 권한이 있는 로컬 음원 설정 시 페이지를 이동해도 배경 음악 재생을 유지합니다.

### 8. 커뮤니티

- 게시글 목록·검색·상세, 로그인 후 게시글 작성·수정·삭제
- 댓글 조회·작성·수정·삭제 및 좋아요 등록·취소

## 프론트엔드와 백엔드 통신

```mermaid
flowchart LR
    U[사용자] --> R[React 화면]
    R --> A[API 모듈 / Fetch API]
    A -->|HTTP / JSON / JWT| B[Spring Boot REST API]
    B --> S[Spring Security]
    B --> D[(PostgreSQL)]
    B --> L[OpenAI API]
    B -->|응답 / 오류| A
    A --> R
```

React는 화면, 사용자 입력, UI 상태와 API 요청을 담당합니다. Spring Boot는 인증·인가, 비즈니스 로직, 데이터 저장 및 AI 코칭을 담당합니다. 코칭의 중복 모델 호출 방지, 캐시 무효화, DB 연결 점유 개선은 [백엔드 README](https://github.com/kdongd/NRNL-Backend)에서 확인할 수 있습니다.

## 인증 처리

1. 사용자가 로그인 정보를 입력하거나 Google 로그인을 진행합니다.
2. React에서 백엔드 인증 API를 호출합니다.
3. 응답의 JWT Access Token을 브라우저 localStorage에 저장합니다.
4. 인증이 필요한 요청에 Authorization 헤더를 포함합니다.
5. 백엔드에서 토큰의 서명·유효성·권한을 검증합니다.

```http
Authorization: Bearer <access-token>
```

프론트엔드에서 토큰 만료 여부를 확인해 페이지 접근을 제어하지만, 실제 보안 검증은 백엔드가 담당합니다. 현재 localStorage 토큰 저장 방식 및 자동 재발급 연동은 개선 대상입니다.

## API 연동

| Method | Endpoint | 설명 |
|---|---|---|
| POST | `/auth/signup`, `/auth/login`, `/auth/google` | 회원가입·로그인 |
| GET / POST / PUT / DELETE | `/workouts`, `/workouts/{id}` | 운동 목록·상세·등록·수정·삭제 |
| GET / PUT | `/workouts/{id}/condition` | 운동 후 컨디션 조회·입력 |
| GET | `/workouts/stats/by-type`, `/workouts/stats/monthly` | 운동 통계 |
| GET | `/users/nicknames/availability` | 닉네임 중복 검사 |
| PUT | `/users/me/nickname` | 닉네임 수정 |
| GET | `/coaching/assessment`, `/coaching/latest` | 상태 판정 및 최근 코칭 조회 |
| POST | `/coaching` | AI 코칭 요청 |
| GET / POST / PUT | `/users/me/profile` | 회원 프로필 관리 |
| GET / POST / PUT / DELETE | `/community/posts/**` | 게시글·댓글·좋아요 |
| GET / POST / PUT / DELETE | `/crews/**` | 크루 조회·관리 및 가입 신청 |

API Base URL을 제외한 상대 경로입니다. 전체 서버 API는 [Backend Repository](https://github.com/kdongd/NRNL-Backend) 및 로컬 Swagger UI에서 확인할 수 있습니다.

### API 요청 예시

```javascript
export function fetchWorkoutById(id) {
  return fetch(`${API_URL}/${id}`, {
    headers: { ...authHeaders() }
  }).then(handleResponse)
}
```

## 프로젝트 구조

```text
src/
├── api/
│   ├── authApi.js
│   ├── userApi.js
│   ├── workoutApi.js
│   ├── coachingApi.js
│   ├── communityApi.js
│   └── crewApi.js
├── auth/
│   ├── token.js
│   └── nickname.js
├── components/
│   ├── ErrorBoundary.jsx
│   ├── WorkoutCalendar.jsx
│   ├── WorkoutDateTimeInput.jsx
│   ├── WorkoutHeatmap.jsx
│   ├── HeaderSlogan.jsx
│   ├── SignInNotice.jsx
│   ├── Soundtrack.jsx
│   └── useRemote.js
├── layout/
│   └── AppLayout.jsx
├── pages/
│   ├── LoginPage.jsx
│   ├── SignupPage.jsx
│   ├── NicknamePage.jsx
│   ├── DashboardPage.jsx
│   ├── CalendarPage.jsx
│   ├── WorkoutListPage.jsx
│   ├── WorkoutFormPage.jsx
│   ├── WorkoutDetailPage.jsx
│   ├── ConditionPage.jsx
│   ├── StatsPage.jsx
│   ├── CoachingPage.jsx
│   ├── LandingPage.jsx
│   ├── CommunityPage.jsx
│   ├── CrewPage.jsx
│   └── MyPage.jsx
├── styles/
├── utils/
│   └── workouts.js
├── assets/
├── App.jsx
└── main.jsx
```

| 디렉터리 | 역할 |
|---|---|
| api | Spring Boot 백엔드와의 HTTP 통신 |
| auth | JWT 저장, 만료 및 로그인 상태 확인 |
| components | 캘린더·히트맵·날짜 입력·오류 경계 등 재사용 UI |
| layout | 공통 페이지 레이아웃 |
| pages | 기능별 화면 구성 |
| styles | 화면 디자인 및 반응형 스타일 |
| utils | 날짜 및 운동 데이터 가공 |

## 주요 프론트엔드 설계

- **페이지와 공통 컴포넌트 분리:** 화면은 pages, 여러 화면에서 재사용하는 UI는 components에서 관리합니다.
- **API 통신 로직 분리:** authApi·userApi·workoutApi·coachingApi를 통해 화면과 서버 통신의 책임을 구분합니다.
- **React Router:** 중첩 라우팅으로 공통 레이아웃을 유지하고 인증 여부에 따라 페이지 접근을 제어합니다.
- **입력 화면 재사용:** WorkoutFormPage를 등록·수정 모드에 공통 사용합니다.
- **운동 데이터 가공:** 운동 날짜, 유형 및 기간별 데이터 처리 로직은 utils/workouts.js에서 관리합니다.
- **오류 처리:** ErrorBoundary를 적용해 렌더링 오류에 대응합니다.

```jsx
<Route path="/workouts/new" element={<WorkoutFormPage mode="create" />} />
<Route path="/workouts/:id/edit" element={<WorkoutFormPage mode="edit" />} />
```

## 로컬 실행

### 1. 백엔드 준비

[백엔드 실행 가이드](https://github.com/kdongd/NRNL-Backend#로컬-실행)에 따라 PostgreSQL과 Spring Boot 서버를 준비합니다. 기본 API 주소는 http://localhost:8080 입니다.

### 2. 환경 변수

`.env.example`을 복사해 로컬 `.env`를 준비합니다.

```bash
cp .env.example .env
```

```dotenv
VITE_API_BASE_URL=http://localhost:8080
VITE_GOOGLE_CLIENT_ID=your-google-client-id
VITE_SOUNDTRACK_URL=
```

Google 로그인에는 프론트와 백엔드에 같은 client ID를 설정하고 Google OAuth에 프론트 주소를 등록합니다. 크루 연동은 [백엔드 크루 PR #24](https://github.com/kdongd/NRNL-Backend/pull/24)가 포함된 서버가 필요합니다.

배경 음악은 사용 권한이 있는 MP3를 로컬의 `public/soundtrack.mp3`에 두고 `VITE_SOUNDTRACK_URL=/soundtrack.mp3`를 지정하면 재생할 수 있습니다. 제공받은 음원 파일 자체는 저장소에 포함하지 않습니다. Vite의 `VITE_` 접두사 변수는 브라우저 번들에 포함되므로 DB 비밀번호·JWT 서명 키·AI API 키 등 비밀값은 넣지 않습니다.

### 3. 실행 및 빌드

```bash
npm ci
npm run dev
```

Vite 개발 서버가 표시하는 주소(기본 http://localhost:5173)에 접속합니다. 운영용 빌드와 린트는 다음과 같이 확인합니다.

```bash
npm run build
npm run lint
npm run preview
```

## 향후 개선 사항

- 인증 토큰 저장 및 자동 갱신 방식 개선
- 소셜 계정 연결·주간 리포트 화면 연동 및 본인 크루 가입 신청 조회 개선
- 컴포넌트 책임 분리 및 CSS 구조·재사용성 개선
- 반응형 UI 및 지속적인 사용자 경험 개선
- 배포 환경 구성 및 운영 안정성 개선

## 관련 저장소

- [NRNL Backend](https://github.com/kdongd/NRNL-Backend)
- [프론트엔드 개편 PR #4](https://github.com/kdongd/NRNL-Frontend/pull/4)
- [프론트엔드 기본 개념 정리](https://kdongd.tistory.com/39)
