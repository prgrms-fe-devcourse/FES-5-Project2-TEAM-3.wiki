# ✏️ 변수 & 함수 작명 규칙
- Component → `PascalCase`
- Function → `camelCase`
- Classname → `kebab-case`
- Routing → `/kebab-case`

# 📁 프로젝트 디렉토리 구조

```
project-root/
├── public/             # 공개 정적 파일 (favicon, 디폴트 이미지 등)
├── src/
│   ├── assets/                # 내부 이미지, 아이콘 등 리소스
│   ├── router/                # 라우팅 관련 설정
│   ├── pages/                 # 각 라우트 페이지 폴더
│   │   ├── Home/
│   │   ├── ContentsDetail/
│   │   ├── Quotes/
│   │   ├── Reviews/
│   │   ├── MyPage/
│   │   ├── Members/
│   │   ├── SearchResult/
│   │   ├── Login/
│   │   ├── Register/
│   │   └── NotFound/          # 404 페이지
│   ├── components/            # 공통 컴포넌트 모음
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── MovieCard/
│   │   ├── Review/
│   │   ├── Quotes/
│   │   ├── MemberCard/
│   │   ├── Notification/
│   │   ├── Editor/
│   │   ├── SearchFilter/
│   │   ├── FindId/
│   │   ├── FindPassword/
│   │   ├── ChangePassword/
│   │   ├── ProfileCard/
│   │   └── Comment/
│   ├── styles/
│   │   ├── common/            # 공통 스타일
│   │   ├── theme/             # :root 전역 변수 설정 (spacing, font, color 등)
│   │   └── reset/             # CSS reset
│   ├── utils/
│   │   └── getMovieInfo.ts    # 영화 정보 불러오기 유틸 함수
│   ├── App.tsx                # 루트 컴포넌트
│   ├── main.tsx               # 진입점
│   └── vite-env.d.ts          # Vite 타입 정의
```