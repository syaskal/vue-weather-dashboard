# 세계 날씨 대시보드 · Vue 3 학습 기록

Vue 3의 핵심 개념을 단계별로 실습하고, 그 결과를 모아 **OpenWeatherMap API 기반 세계 날씨 대시보드**를 만든 저장소입니다.
목업 화면에서 출발해 Composition API → 컴포넌트 분리 → 라우터 → 스토어 순서로 같은 날씨 앱을 조금씩 고쳐 나갔습니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Framework | Vue 3 (Composition API, `<script setup>`) |
| Build | Vite |
| 라우팅 | Vue Router (Hash History, 지연 로딩, 404 처리) |
| 상태 관리 | Pinia |
| UI | Element Plus |
| HTTP | axios |
| 외부 API | OpenWeatherMap Current Weather API, Geocoding API |
| 코드 품질 | ESLint, oxlint |

<br>

## 최종 과제

### 1. 세계 도시 날씨 대시보드
- 미리 정한 주요 도시를 `el-select`로 고르면 현재 날씨를 조회합니다.
- 기온, 날씨 설명, 체감온도·습도·풍속·기압을 `el-card`와 `el-descriptions`로 보여줍니다.
- 응답을 기다리는 동안 `el-skeleton`, 실패하면 `el-alert`로 상태를 알립니다.
- API가 돌려주는 영문 도시명을 한글 이름으로 바꿔 표시합니다.

### 2. 세계 날씨 검색 대시보드
- 도시 이름을 입력하면 **Geocoding API**로 후보 도시 5곳을 `el-autocomplete`에 보여줍니다.
- 후보를 고르면 도시명이 아니라 **위도·경도로 날씨를 조회**합니다. 이름이 같은 도시가 여러 나라에 있을 수 있기 때문입니다.
- 날씨 아이콘 URL은 `computed`로 만들어 데이터가 바뀌면 자동으로 갱신됩니다.

<br>

## 단계별 과제

| 단계 | 내용 | 주요 개념 |
|---|---|---|
| 과제 1 | 날씨 목업 화면 | 템플릿 보간, `v-for`·`v-if`·`v-model` |
| 과제 2 | Composition API로 재작성 | `ref`, `computed`, `watch` |
| 과제 3 | 컴포넌트로 분리 | `props`, `emits`, named slot (`BaseDashboardCard`의 header·default·footer) |
| 과제 4 | 라우터 적용 | 대시보드·소개·상세 페이지, 지연 로딩, 404 페이지 |
| 과제 5 | 스토어 적용 | Pinia로 섭씨·화씨 단위를 전역 상태로 관리하고 어느 화면에서든 토글 |

<br>

## 개념 실습 (`src/components/practices`)

| 분류 | 실습 |
|---|---|
| Composition | `ref` vs `reactive`, `computed`, `watch`(기본·다중 소스·deep·배열), `watchEffect` |
| Component | 라이프사이클 훅, props/emits, default·named·scoped slot |
| Library | Pinia 카운터 스토어, axios로 JSON·날씨 API 호출 |

<br>

## 실행 방법

OpenWeatherMap API 키가 필요합니다. `.env.example`을 복사해 `.env`를 만들고 키를 넣어 주세요.

```bash
cp .env.example .env      # VITE_WEATHER_API_KEY=발급받은_키
npm install
npm run dev
```

```bash
npm run build   # 배포용 빌드
npm run lint    # ESLint 검사
```

<br>

## 프로젝트 구조

```
src/
├── App.vue                     # 과제 1~5와 최종 과제를 한 화면에 모아 보여줌
├── router/index.js
├── stores/configStore.js       # 온도 단위(℃/℉) 전역 상태
├── api/weather.js              # OpenWeatherMap 호출 함수
├── views/
│   ├── WeatherDashboardView.vue        # 최종 과제 1
│   ├── WeatherDashboardSearchView.vue  # 최종 과제 2
│   └── WeatherHomeView / WeatherDetailView / WeatherAboutView / NotFoundView
└── components/
    ├── exercise/               # 날씨 앱 단계별 과제 컴포넌트
    └── practices/              # 개념별 실습 (composition, component, library)
```
