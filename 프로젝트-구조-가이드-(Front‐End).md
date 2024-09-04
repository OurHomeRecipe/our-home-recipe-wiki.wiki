# 모듈 기반 폴더 구조 (React + Redux Toolkit)

모듈 기반 폴더 구조는 애플리케이션을 기능별로 독립적인 모듈로 나누어 관리하는 방식입니다. 이 구조는 코드의 응집력을 높이고 유지보수를 쉽게 하며, 특히 대규모 애플리케이션에서 효율적입니다.

## 프로젝트 폴더 구조

```plaintext
src/
├── appcore/                  # 공통적인 설정, 유틸리티 함수, 글로벌 상태 관리
│   ├── rootStore.js          # Redux 스토어 및 루트 리듀서 설정
│   ├── api/                  # 공통 API 설정 및 호출 유틸리티
│   ├── utils/                # 공통적으로 사용할 유틸리티 함수
│   └── constants.js          # 애플리케이션 전역에서 사용할 상수들
│
├── appmain/                  # 주요 애플리케이션 로직과 UI
│   ├── HomePage.jsx          # 홈 페이지 컴포넌트
│   ├── LoginPage.jsx         # 로그인 페이지 컴포넌트
│   └── ...                   # 기타 페이지 컴포넌트
│
├── features/                 # 기능별 모듈 (예: 사용자 관리)
│   ├── member/                 # 회원 관리 모듈
│   │   ├── components/       # 회원 관리와 관련된 UI 컴포넌트
│   │   │   ├── MemberList.jsx  # 회원 목록 컴포넌트
│   │   │   └── MemberProfile.jsx # 회원 프로필 컴포넌트
│   │   ├── memberSlice.js      # Redux slice for member management
│   │   ├── memberThunk.js      # 회원 관련 비동기 작업(thunk)
│   │   ├── memberApi.js        # 회원 API 호출 관련 코드
│   │   └── index.js          # 모듈의 엔트리 포인트 (내보내기)
│   │
│   └── ...                   # 기타 기능 모듈
│
└── common/                   # 공통적으로 사용되는 컴포넌트, 훅, 스타일 등
    ├── components/           # 공통 UI 컴포넌트 (헤더, 푸터 등)
    │   ├── Header.jsx        # 헤더 컴포넌트
    │   ├── Footer.jsx        # 푸터 컴포넌트
    │   └── Button.jsx        # 공통 버튼 컴포넌트
    ├── hooks/                # 커스텀 훅
    │   ├── useAuth.js        # 인증 관련 커스텀 훅
    │   └── useFetch.js       # 데이터 페칭을 위한 커스텀 훅
    ├── styles/               # 전역 스타일 파일
    │   ├── main.css          # 메인 스타일시트
    │   └── variables.css     # CSS 변수
    └── helpers/              # 공통적으로 사용하는 헬퍼 함수
        └── index.js          # 헬퍼 내보내기
