# 🎯 바이브코딩 카운터 앱

React + Vite로 만든 간단한 카운터 웹앱입니다. 바이브코딩 입문자를 위한 첫 번째 프로젝트로 제작되었습니다.

## ✨ 주요 기능

- ➕ 카운트 증가
- ➖ 카운트 감소 (0 이하로는 감소하지 않음)
- 🔄 카운트 리셋
- 📱 반응형 디자인
- 🎨 아름다운 그라데이션 UI
- 💬 동적 메시지 표시

## 🚀 기술 스택

- **React 19.1.1** - 사용자 인터페이스 라이브러리
- **Vite 7.1.2** - 빠른 빌드 도구 및 개발 서버
- **CSS3** - 모던 스타일링 (그라데이션, 애니메이션, 반응형)

## 📚 학습 포인트

이 프로젝트를 통해 다음을 학습할 수 있습니다:

- React의 `useState` 훅 사용법
- 이벤트 핸들링과 상태 관리
- 조건부 렌더링과 동적 스타일링
- Vite의 빠른 개발 환경
- CSS 그라데이션과 애니메이션
- 반응형 웹 디자인

## 🛠️ 설치 및 실행

### 1. 의존성 설치
```bash
npm install
```

### 2. 개발 서버 실행
```bash
npm run dev
```
브라우저에서 `http://localhost:5173`으로 접속하세요.

### 3. 프로덕션 빌드
```bash
npm run build
```
`dist` 폴더에 최적화된 파일들이 생성됩니다.

### 4. 빌드 결과 미리보기
```bash
npm run preview
```
빌드된 결과를 로컬에서 미리볼 수 있습니다.

## 🌐 배포 방법

### 1. Netlify 배포 (추천)
1. [Netlify](https://netlify.com)에 가입
2. `npm run build` 실행
3. `dist` 폴더를 Netlify에 드래그 앤 드롭
4. 자동으로 배포 완료!

### 2. Vercel 배포
1. [Vercel](https://vercel.com)에 가입
2. GitHub 저장소 연결
3. 자동 배포 설정 완료

### 3. GitHub Pages 배포
1. GitHub 저장소 생성
2. 코드 푸시
3. GitHub Pages 설정에서 `dist` 폴더 선택

### 4. 정적 호스팅 서비스
- **Firebase Hosting**: `firebase deploy`
- **AWS S3**: S3 버킷에 `dist` 폴더 업로드
- **Surge.sh**: `surge dist`

## 📁 프로젝트 구조

```
src/
├── App.jsx          # 메인 컴포넌트
├── App.css          # 컴포넌트 스타일
├── index.css        # 전역 스타일
├── main.jsx         # 앱 진입점
└── assets/          # 이미지 및 아이콘
```

## 🎨 커스터마이징

### 색상 변경
`src/App.css`에서 다음 변수들을 수정하세요:
- `#667eea` - 주요 색상
- `#764ba2` - 보조 색상
- 그라데이션 조합

### 기능 추가
- `src/App.jsx`에서 새로운 상태와 함수 추가
- 버튼과 이벤트 핸들러 구현

## 🔧 개발 도구

- **ESLint**: 코드 품질 검사
- **Vite HMR**: 핫 모듈 리로딩
- **개발 서버**: 자동 새로고침

## 📖 추가 학습 자료

- [React 공식 문서](https://react.dev)
- [Vite 공식 문서](https://vitejs.dev)
- [MDN CSS 가이드](https://developer.mozilla.org/ko/docs/Web/CSS)

## 🤝 기여하기

1. 이 저장소를 포크하세요
2. 새로운 기능 브랜치를 만드세요 (`git checkout -b feature/새기능`)
3. 변경사항을 커밋하세요 (`git commit -am '새 기능 추가'`)
4. 브랜치에 푸시하세요 (`git push origin feature/새기능`)
5. Pull Request를 생성하세요

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 있습니다.

---

**바이브코딩과 함께하는 즐거운 코딩 여행! 🚀**
