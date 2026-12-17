# 안녕하세요, 이원영입니다 👋

사용자 경험과 안정적인 클라이언트 구조를 고민하는 **프론트엔드 · 소프트웨어 개발자**를 지망합니다.  
**비동기 통신 예외 처리, 일관된 UI 상태 관리, 직관적인 인터페이스 구현**을 중심으로 프로젝트를 수행하고 있습니다.

---

### 🛠 Tech Stack
- **Frontend**: React 19, JavaScript (ES6+), Vite 8, React Router 8, HTML5/CSS3
- **SDK & API**: Kakao Maps JS SDK, Kakao Auth SDK, Native Fetch API
- **Quality & Collaboration**: Oxlint, Git, GitHub (Branch · PR · Code Review)

---

### 📌 Featured Project: Route-ON
> **대중교통·도보 이동시간과 장소 영업시간을 반영한 코스 생성·관리 및 그룹 코스 웹 서비스**

- **저장소**: [huijun-yang/Route-ON](https://github.com/huijun-yang/Route-ON)
- **진행 기간 / 형태**: 2026.09 ~ 2026.12 / 캡스톤 디자인 팀 프로젝트
- **담당 역할**: **프론트엔드 설계 및 핵심 기능 구현** (개인 작업 브랜치 및 PR 기반 협업)

#### 1) 프로젝트 개요
단순 거리 기준 길찾기의 한계를 보완해, 사용자가 입력한 출발지·방문 장소·방문 일시·체류시간과 **장소 영업시간(정기/예외) 및 이동시간**을 반영한 최적 동선과 우선순위별 코스(최단 시간·최소 도보·최저 비용)를 지도·타임라인으로 시각화하고, 그룹 투표 및 코스 공유를 지원하는 웹 서비스입니다.

#### 2) 본인 기여 내용 (프론트엔드 담당 영역)
- **공통 API 통신 계층 (`fetchInstance`) 및 인증 흐름**
  - REST API 요청 시 `localStorage`의 액세스 토큰 자동 첨부, `204` 및 빈 응답 본문 안전 처리(`null` 반환)
  - 네트워크 오류, HTTP 오류(`400`/`404`/`422`/`500` 및 `detail` 메시지 추출), 요청 취소(`AbortError`) 구분 처리
  - `401` 인증 오류 시 토큰 삭제 및 `auth:expired` 이벤트 발생으로 전역 인증 상태 갱신, `ProtectedRoute` 및 `location.state.from` 기반 접근 제어
- **비동기 UI 상태 일관화 (`StatusHandler`) 및 라우팅·레이아웃**
  - 로딩·오류·빈 데이터 상태를 공통 `StatusHandler` 컴포넌트로 통합해 화면 간 UX 일관성 확보
  - `MainLayout` 중첩 라우팅과 반응형 레이아웃(데스크톱·모바일/태블릿 분기) 구성
- **핵심 사용자 기능 및 지도 최적화**
  - 카카오 로그인(`VITE_KAKAO_JAVASCRIPT_KEY` → `/auth/kakao` JWT 교환), 3단계 코스 생성(`PlaceStep`·`LoadingStep`·`ResultStep`), 영업시간 예외 우선 적용 및 `Promise.allSettled` 기반 수정 저장
  - `RouteMap`의 좌표 시그니처(`toSignature`) 비교로 무관한 입력 변경 시 불필요한 지도 재렌더링 방지, `ResizeObserver` 크기 재계산, `textContent` 사용으로 XSS 위험 완화
  - 일정 재계획, 날씨·피로도 표시, 공유 식별자(`share_uuid`) 기반 읽기 전용 코스 공유, 그룹 후보 장소 투표·확정 기능 구현
- **트러블슈팅 및 보안 관리**
  - **새로고침 시 로그아웃 오류 해결**: React `StrictMode` 개발 환경에서 첫 인증 확인 요청이 취소(`AbortError`)될 때 이를 인증 실패로 오인하던 문제를 `AbortError` 구분 처리로 해결
  - 외부 API 키는 백엔드 프록시 경유, 프론트엔드 설정은 `VITE_` 환경변수 및 `.env.example` 템플릿으로 분리 관리

#### 3) 디렉토리 구조 (Frontend)
```text
src/
 ├── api/          # fetchInstance 및 auth/courses/places/groups/weather API 모듈
 ├── contexts/     # AuthProvider 등 전역 인증 상태 관리
 ├── routes/       # 공개/보호 라우팅 및 ProtectedRoute 접근 제어
 ├── pages/        # MainPage, CourseCreatePage, GroupCoursesPage, HistoryPage 등
 ├── components/   # layout, courses, map, groups 및 StatusHandler 등 UI 컴포넌트
 └── utils/        # 영업시간 검증, 날짜·시간 포맷팅 등 공통 유틸리티
