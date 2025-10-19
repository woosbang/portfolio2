# InBody 포트폴리오 웹사이트

모던한 개인 포트폴리오 웹사이트입니다.

## 📁 파일 구조

```
portfolio2/
├── index.html      # 웹사이트 구조
├── styles.css      # 스타일 및 반응형 디자인
├── script.js       # 인터랙티브 기능
└── README.md       # 이 파일
```

## 🚀 시작하기

1. `index.html` 파일을 웹 브라우저에서 열기
2. 필요한 내용을 수정하기

## 🎨 히어로 배경 이미지 변경하기

히어로 섹션에 배경 이미지를 추가하려면:

### 방법 1: HTML에 배경 이미지 추가
`index.html`의 히어로 섹션에 `style` 속성 추가:

```html
<section class="hero" id="home" style="background-image: url('your-image.jpg');">
```

### 방법 2: CSS에서 변경
`styles.css`의 `.hero` 클래스에서 수정:

```css
.hero {
    background-image: url('your-image.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}
```

### 방법 3: 그라디언트 + 이미지 겹치기
더 간단하게는 `styles.css`에 다음을 추가:

```css
.hero {
    background: 
        linear-gradient(135deg, rgba(102, 126, 234, 0.7), rgba(240, 147, 251, 0.7)),
        url('your-image.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}
```

## 📝 커스터마이징

### 색상 변경
`styles.css`의 `:root` 섹션에서 CSS 변수 수정:

```css
:root {
    --primary-color: #6366f1;      /* 주요 색상 */
    --secondary-color: #8b5cf6;    /* 보조 색상 */
    --text-dark: #1f2937;           /* 진한 텍스트 */
    --text-light: #6b7280;          /* 밝은 텍스트 */
}
```

### 텍스트 변경
- **로고**: `index.html` 16번 줄 - "InBody" 수정
- **히어로 타이틀**: `index.html` 36번 줄 - "방우성" 수정
- **히어로 서브타이틀**: `index.html` 37번 줄 수정
- **프로젝트 정보**: `index.html` 64~119줄 수정
- **연락처 정보**: `index.html` 140~164줄 수정

## ✨ 주요 기능

✅ **반응형 디자인**
- 데스크톱, 태블릿, 모바일 모두 지원
- 모바일 햄버거 메뉴

✅ **스무스 스크롤**
- 네비게이션 링크 클릭 시 부드러운 스크롤

✅ **폼 검증**
- 실시간 입력 검증
- 이메일 형식 확인

✅ **애니메이션**
- 스크롤 시 요소 페이드인
- 마우스 호버 효과
- 스크롤 인디케이터

✅ **접근성**
- 키보드 네비게이션 지원
- 의미있는 HTML 구조

## 🎯 프로젝트 카드 추가하기

새로운 프로젝트를 추가하려면 `index.html`의 `projects-grid` 안에 다음 코드 추가:

```html
<div class="project-card">
    <div class="project-image">
        <div class="project-image-placeholder" style="background: linear-gradient(135deg, #YOUR_COLOR1 0%, #YOUR_COLOR2 100%);">
            <!-- SVG 아이콘 또는 이미지 -->
        </div>
    </div>
    <div class="project-content">
        <h3 class="project-title">프로젝트 제목</h3>
        <p class="project-description">프로젝트 설명</p>
        <div class="project-tags">
            <span class="tag">기술1</span>
            <span class="tag">기술2</span>
        </div>
        <a href="#" class="project-link">View Project →</a>
    </div>
</div>
```

## 📞 연락처 정보 수정

`index.html`의 Contact 섹션에서 다음 정보 수정:
- 이메일 주소 (141줄)
- 전화번호 (152줄)
- 위치 (164줄)

## 💡 팁

- 배경 이미지는 고품질 이미지를 사용하는 것이 좋습니다
- `background-attachment: fixed`로 패럴랙스 효과를 만들 수 있습니다
- 밝은 배경 이미지를 사용할 경우, `styles.css`의 `.hero-overlay`의 `rgba(0, 0, 0, 0.3)` 값을 증가시켜 텍스트 가독성을 높여주세요

## 🌐 배포하기

이 웹사이트는 정적 파일(HTML, CSS, JS)로만 구성되어 있으므로:

- **GitHub Pages**: 무료 호스팅
- **Netlify**: 자동 배포
- **Vercel**: 빠른 배포
- **전통적인 웹 호스팅**: 모든 호스팅 서비스 지원

## 📄 라이센스

자유롭게 사용, 수정, 배포할 수 있습니다.
