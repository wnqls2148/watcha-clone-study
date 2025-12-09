# 🎬 WATCHA Clone Study

프론트엔드 학습을 위한 WATCHA 시작 페이지 클론 프로젝트입니다.

## 📖 프로젝트 소개

이 프로젝트는 프론트엔드 개발을 처음 시작하면서 실제 서비스인 WATCHA의 시작 화면을 클론 코딩하며 학습한 내용을 담고 있습니다. HTML과 CSS의 기본 개념을 이해하고, 실제로 적용해보면서 프론트엔드 개발의 기초를 다지는 것을 목표로 합니다.

## 🎯 학습 목표

- **HTML 구조 이해**: 시맨틱 태그를 활용한 웹 페이지 구조 설계
- **CSS 스타일링**: Flexbox를 이용한 레이아웃 구성
- **반응형 디자인**: 모바일 환경을 고려한 메타 태그 설정
- **UI/UX 요소**: 네비게이션 바, 버튼, 푸터 등 기본 컴포넌트 구현

## 🛠️ 사용 기술

- **HTML5**: 웹 페이지의 구조를 구성
- **CSS3**: 스타일링 및 레이아웃 디자인
- 외부 라이브러리 없이 순수 HTML/CSS만 사용

## 📁 프로젝트 구조

```
watcha-clone-study/
├── index.html      # 메인 HTML 파일
├── style.css       # 스타일 시트
└── README.md       # 프로젝트 설명서
```

## 💡 주요 학습 내용

### 1. HTML 구조
- `<!DOCTYPE html>`: HTML5 문서 선언
- `<meta>` 태그를 통한 문자 인코딩 및 뷰포트 설정
- 시맨틱 태그 활용: `<header>`, `<main>`, `<footer>`

### 2. CSS 레이아웃
- **Flexbox 레이아웃**
  - `display: flex`로 요소 정렬
  - `justify-content`와 `align-items`로 배치 조정
  
- **Position 속성**
  - `position: sticky`를 활용한 고정 네비게이션 바
  
- **Box Model**
  - `margin`, `padding`을 통한 여백 조정
  - `box-shadow`로 입체감 표현

### 3. 디자인 요소
- **색상**: WATCHA의 브랜드 컬러 `#ff0558` 사용
- **타이포그래피**: 글자 크기와 굵기로 시각적 계층 구조 표현
- **버튼 스타일링**: 기본 버튼과 아웃라인 버튼 두 가지 스타일 구현

## 🚀 실행 방법

1. 프로젝트 다운로드
```bash
git clone https://github.com/wnqls2148/watcha-clone-study.git
```

2. HTML 파일 열기
```bash
cd watcha-clone-study
open index.html  # Mac
# 또는
start index.html # Windows
```

또는 `index.html` 파일을 웹 브라우저에서 직접 열어서 확인할 수 있습니다.

## 📸 스크린샷

(추후 추가 예정)

## 📝 코드 설명

모든 코드에는 학습을 위한 **상세한 주석**이 포함되어 있습니다.

### HTML 주석 예시
```html
<!-- 상단 네비게이션 영역 -->
<header class="navbar"> <!-- 상단 전체 바 영역 -->
  <div class="logo">WATCHA</div> <!-- 왓챠 로고 글자 -->
</header>
```

### CSS 주석 예시
```css
.navbar {                                    /* 상단 네비게이션 바 */
  display: flex;                             /* 안의 요소들을 가로로 정렬 */
  justify-content: space-between;           /* 좌우 양 끝으로 요소 배치 */
}
```

## 🎓 학습 과정에서 배운 점

1. **HTML 시맨틱 태그의 중요성**
   - 단순히 `<div>`만 사용하는 것이 아니라 `<header>`, `<main>`, `<footer>` 등을 사용하면 코드의 의미가 명확해집니다.

2. **Flexbox의 강력함**
   - 예전에는 복잡했던 레이아웃 작업이 Flexbox를 사용하면 간단하게 해결됩니다.
   - `justify-content`와 `align-items`만 잘 활용해도 대부분의 정렬 문제를 해결할 수 있습니다.

3. **CSS 선택자 활용**
   - 클래스(`.`)를 활용한 스타일링
   - 자식 선택자를 활용한 더 구체적인 스타일링 (예: `.nav-menu .btn`)

4. **색상과 여백의 중요성**
   - 적절한 `padding`과 `margin` 값으로 깔끔한 디자인 구현
   - 브랜드 컬러를 일관되게 사용하는 것의 중요성

## 🔄 향후 개선 계획

- [ ] JavaScript를 추가하여 버튼 클릭 이벤트 처리
- [ ] 실제 로그인/회원가입 모달 창 구현
- [ ] 반응형 디자인 강화 (모바일, 태블릿 대응)
- [ ] 추가 페이지 구현 (메인 콘텐츠 페이지 등)
- [ ] 애니메이션 효과 추가

## 👨‍💻 제작자

- **GitHub**: [@wnqls2148](https://github.com/wnqls2148)
- **프로젝트 기간**: 2025년 12월

## 📄 라이선스

이 프로젝트는 학습 목적으로 제작되었습니다. WATCHA의 저작권은 해당 회사에 있습니다.

---

⭐ 이 프로젝트가 도움이 되셨다면 Star를 눌러주세요!
