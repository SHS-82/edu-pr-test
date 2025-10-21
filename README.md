# SHS: Post-Production Lab 🎬

방송기술 DI 엔지니어를 위한 전문적인 포트폴리오 웹사이트

## 📋 프로젝트 개요

이 프로젝트는 방송기술 DI(Digital Intermediate) 엔지니어의 전문성과 안정성을 강조하는 포트폴리오 웹사이트입니다. 유명 프로그램 참여 경력을 하이라이트하여 신뢰감을 주는 디자인으로 구성되었습니다.

## ✨ 주요 기능

### 🎯 핵심 기능
- **스코프/모니터링 화면 스타일 헤더**: 방문 시 DI 엔지니어의 전문성을 시각적으로 표현
- **Program Reel 섹션**: 주요 참여작들을 카드 형태로 전시 (리무진, 불후의 명곡, 1박 2일 등)
- **기술 스택 표시**: Premiere Pro, After Effects, DaVinci Resolve 아이콘과 필터링 기능
- **DI 전/후 비교**: 클릭/스와이프를 통한 보정 전후 비교 기능
- **연락처 모달**: 다크 스튜디오 환경을 연상시키는 모달 창

### 🎨 디자인 특징
- **색상 팔레트**: 짙은 회색/블랙 기본 배경, 시네마틱 레드 포인트 컬러
- **타이포그래피**: 모노스페이스 폰트로 기술적 분위기 연출
- **애니메이션**: 미니멀하고 정확한 타이밍의 CSS 애니메이션
- **반응형 디자인**: 모바일 최적화된 터치 인터페이스

## 🛠 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 모듈화된 스타일시트, CSS Variables, Flexbox/Grid
- **Vanilla JavaScript**: 프레임워크 없는 순수 JavaScript
- **반응형 디자인**: Mobile-first 접근법

## 📁 프로젝트 구조

```
prac2/
├── index.html              # 메인 HTML 파일
├── css/                    # CSS 모듈
│   ├── reset.css           # CSS 리셋
│   ├── variables.css       # CSS 변수
│   ├── typography.css      # 타이포그래피
│   ├── layout.css          # 레이아웃 유틸리티
│   ├── header.css          # 헤더 스타일
│   ├── program-reel.css    # 프로그램 리얼 섹션
│   ├── tech-stack.css      # 기술 스택 섹션
│   ├── di-comparison.css   # DI 비교 기능
│   ├── contact-modal.css   # 연락처 모달
│   ├── animations.css      # 애니메이션
│   └── responsive.css      # 반응형 디자인
├── js/                     # JavaScript 모듈
│   ├── main.js             # 메인 JavaScript
│   ├── navigation.js       # 네비게이션 기능
│   ├── portfolio.js        # 포트폴리오 관리
│   ├── modal.js            # 모달 관리
│   └── animations.js       # 애니메이션 관리
└── README.md               # 프로젝트 문서
```

## 🚀 시작하기

### 설치 및 실행

1. 프로젝트 클론 또는 다운로드
2. `index.html` 파일을 웹 브라우저에서 열기
3. 로컬 서버 실행 (선택사항):
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js
   npx serve .
   ```

### 브라우저 지원

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 📱 반응형 브레이크포인트

- **Large screens**: 1200px+
- **Medium screens**: 992px - 1199px
- **Small screens**: 768px - 991px
- **Extra small screens**: 576px - 767px
- **Mobile**: < 576px

## 🎯 성능 최적화

- **이미지 최적화**: WebP 형식 지원, 적절한 압축
- **CSS 최적화**: 모듈화된 스타일시트, 미사용 CSS 제거
- **JavaScript 최적화**: Vanilla JS 사용, 최소한의 DOM 조작
- **로딩 최적화**: 지연 로딩, 스크롤 기반 애니메이션

## 🔧 커스터마이징

### 색상 변경
`css/variables.css` 파일에서 CSS 변수를 수정:

```css
:root {
    --accent-primary: #dc2626; /* 메인 포인트 컬러 */
    --bg-primary: #0a0a0a;     /* 배경색 */
    --text-primary: #ffffff;   /* 텍스트 색상 */
}
```

### 콘텐츠 수정
`js/portfolio.js` 파일에서 포트폴리오 데이터를 수정:

```javascript
const portfolioData = [
    {
        title: "프로젝트 제목",
        description: "프로젝트 설명",
        // ... 기타 속성
    }
];
```

## 📊 성공 지표

- **프로젝트 필터링 사용률**: 20% 이상
- **DI 비교 기능 참여율**: 평균 3회 이상
- **페이지 로딩 속도**: Lighthouse 90점 이상
- **전문성 피드백**: 외부 평가 획득

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 `LICENSE` 파일을 참조하세요.

## 📞 연락처

- **이메일**: shs@postproduction.lab
- **전화**: +82 10-0000-0000
- **위치**: 서울, 대한민국

## 🙏 감사의 말

이 프로젝트는 방송기술 DI 엔지니어의 전문성을 보여주기 위해 제작되었습니다. 모든 피드백과 제안을 환영합니다.

---

**SHS: Post-Production Lab** - 전문적인 후반제작 기술의 세계로 여러분을 초대합니다.

