# 날씨 대시보드

도시를 검색하면 날씨 정보를 보여주는 대시보드입니다.
(2026-08-25 ~ · Vue.js 수업 과제 1)

## 구현 기능

- [ ] 도시 검색
- [ ] 현재 날씨 표시
- [ ] 예보 표시

## 배운 것 / 막혔던 것

<!-- 작업하면서 알게 된 것, 헤맸던 것을 여기에 남깁니다.
     예시:
     - `ref` vs `reactive` — 원시값은 `ref`, 객체도 `ref`로 통일하니 덜 헷갈림
     - API 키는 `.env`에 두고 `import.meta.env.VITE_API_KEY`로 읽는다.
       `VITE_` 접두사가 없으면 값이 `undefined`가 되어 한참 헤맸음
-->

## 폴더 구조

```
src/
├── main.js           # 앱 진입점 (Vue 인스턴스 생성, 플러그인 등록)
├── App.vue           # 루트 컴포넌트
├── router/           # 라우터 설정
├── stores/           # Pinia 스토어 (전역 상태)
├── views/            # 라우터에 연결되는 페이지 단위 컴포넌트
├── components/       # 재사용 컴포넌트
└── assets/           # CSS, 이미지 등 정적 파일
```

## 실행

```sh
npm install     # 최초 1회, 의존성 설치
npm run dev     # 개발 서버 실행 (http://localhost:5173)
```

### 그 외 명령어

| 명령어 | 설명 |
|--------|------|
| `npm run build` | 배포용 빌드 (`dist/` 생성) |
| `npm run preview` | 빌드 결과물 미리보기 |
| `npm run lint` | 린트 검사 및 자동 수정 |
| `npm run format` | 코드 포맷 정리 |

## 개발 환경 설정

VS Code + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 확장을 사용합니다. (Vetur는 비활성화)
브라우저에는 [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)를 설치하면 컴포넌트 상태를 확인할 수 있습니다.
