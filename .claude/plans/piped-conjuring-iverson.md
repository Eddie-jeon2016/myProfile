# 전창일 개인 프로필 웹사이트 구현 계획

## Context

전창일님의 개인 프로필 웹사이트를 단일 HTML 파일로 구현한다. 인사기록카드 DOCX 파일에서 추출한 22개 프로젝트 경력과 연락처를 포함하며, Tailwind CSS CDN 기반의 모던 다크 테마 디자인을 적용한다.

---

## 결과물

- **파일 1개**: `D:\01. Development\workspaces\claude-code-master2\index.html`
- 외부 의존성: Tailwind CSS CDN (`https://cdn.tailwindcss.com`) 1개만 사용

---

## 디자인 시스템

| 항목 | 값 |
|------|---|
| 테마 | 다크 (slate-900 기반) |
| 포인트 컬러 | indigo-500 → violet-500 그라디언트 |
| 카드 배경 | slate-800 / slate-700 |
| 텍스트 | slate-100 (주) / slate-400 (보조) |

---

## 섹션 구성

| # | 섹션 | 내용 |
|---|------|------|
| 1 | Navbar | sticky, 햄버거 메뉴(모바일), 활성 링크 하이라이트 |
| 2 | Hero | 이름·직함·소개문구·CTA 버튼, 배경 blur 장식 |
| 3 | About | 자기소개, 경력 수치 카드(15+년/22+프로젝트), 최근 5개 타임라인 |
| 4 | Skills | Backend(JAVA) / Frontend(HTML·JS) / Database(Oracle·MySQL·MariaDB·PostgreSQL·SQLSERVER) |
| 5 | Projects | 22개 카드 그리드, 역할 필터(전체/PM/PL/개발/운영) + 연도 셀렉트 |
| 6 | Contact | Email(ckddlfwjs@gmail.com) + Phone(010-9959-2076) 카드 |
| 7 | Footer | 저작권 |

---

## 프로젝트 데이터 (22개, 최신순)

| 프로젝트명 | 기간 | 고객사 | 역할 | 기술 | data-year |
|-----------|------|--------|------|------|-----------|
| 발신번호 거짓표시 신고관리 시스템 고도화 | 2025.06~2026.01 | 한국인터넷진흥원 | PM | JAVA/MYSQL | 2025 |
| 전자발송 플랫폼 구축 | 2024.10~2025.03 | 한국주택금융공사 | PL | JAVA/ORACLE | 2024 |
| 모바일 전자고지 구축 | 2024.08~2024.10 | 신한카드 | PL | JAVA/ORACLE | 2024 |
| 가명정보 활용 종합지원플랫폼 통합 구축 | 2023.07~2024.01 | 한국인터넷진흥원 | PL | JAVA/PostgreSQL | 2023 |
| 정보시스템 고도화 | 2022.07~2023.07 | 게임물관리위원회 | PL | JAVA/SQLSERVER | 2022 |
| 등급분류시스템 고도화 | 2021.10~2022.02 | 게임물관리위원회 | 개발 | JAVA/SQLSERVER | 2021 |
| 모바일 전자고지 시스템 구축 | 2020.11~2021.04 | 네이버 | 개발 | JAVA/TIBERO | 2020 |
| 농기계임대사업 빅데이터 체계 구축 | 2020.10~2020.11 | 농촌경제연구원 | 개발 | JAVA/ORACLE | 2020 |
| 온라인상영관 통합전산망 구축 | 2019.12~2020.09 | 영화진흥위원회 | 개발 | JAVA/ORACLE | 2019 |
| 농기계임대사업 DB 표준화 | 2019.07~2020.01 | 농촌경제연구원 | 개발 | JAVA/ORACLE | 2019 |
| 롯데렌터카 신차장다이렉트 제휴사 사이트 구축 | 2019.09~2019.11 | 롯데렌터카 | 개발 | JAVA/ORACLE | 2019 |
| 영사국가기술자격검정 시스템 개선 | 2018.06~2019.06 | 영화진흥위원회 | 개발 | JAVA/MS-SQL | 2018 |
| 신 전자문서 유통체계 구축 | 2017.10~2017.12 | 한국인터넷진흥원 | 개발 | JAVA/MYSQL | 2017 |
| 인터넷윤리 통합 포털 구축 및 운영 | 2017.03~2017.12 | 한국정보화진흥원 | 개발 | JAVA/MariaDB | 2017 |
| 온라인분쟁조정시스템 운영 및 기능 강화 | 2017.01~2017.12 | 한국인터넷진흥원 | 개발/운영 | JAVA/MariaDB | 2017 |
| 행정자치부 홈페이지 통합 구축 | 2016.08~2016.12 | 행정자치부 | 개발 | JAVA/ORACLE | 2016 |
| 전국 미디어센터 공유형 표준웹 보급 | 2015.12~2016.06 | 영화진흥위원회 | 개발 | JAVA/MariaDB | 2015 |
| 개인정보침해처리시스템 개선 | 2015.05~2015.08 | 한국인터넷진흥원 | 운영 | JAVA/MYSQL | 2015 |
| 온라인비즈니스센터 2~5차 사업 | 2012~2015 | 영화진흥위원회 | 개발/운영 | JAVA/ORACLE | 2012 |
| 전자분쟁 조정시스템 구축 | 2011.04~2011.07 | 한국인터넷진흥원 | 개발 | JAVA/MYSQL | 2011 |
| 온라인비즈니스센터 1차 사업 | 2010.10~2011.03 | 영화진흥위원회 | 개발 | JAVA/ORACLE | 2010 |
| 모바일 앱 지원센터(SMAC) 구축 | 2010.06~2010.08 | 한국인터넷진흥원 | 개발 | JAVA/MYSQL | 2010 |

---

## JavaScript 기능

1. **햄버거 메뉴** - 모바일에서 `hidden` 클래스 토글, 아이콘 3선↔X 전환
2. **Navbar 스크롤** - `window.scrollY > 50` 시 배경 불투명 전환
3. **활성 링크** - Intersection Observer로 현재 섹션 감지 → nav 링크 하이라이트
4. **프로젝트 필터** - `data-role`, `data-year` 속성 기반 복합 필터 (`hidden` 토글)
5. **스크롤 애니메이션** - `IntersectionObserver` + `fadeInUp` 키프레임 (1회 트리거)
6. **부드러운 스크롤** - `scrollIntoView({ behavior: 'smooth' })`

---

## 커스텀 CSS (인라인 `<style>`)

```css
.gradient-text { background: linear-gradient(135deg,#818cf8,#a78bfa); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
@keyframes fadeInUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }
.animate-on-scroll { opacity:0; }
.filter-btn { /* 기본/hover/active 스타일 */ }
html { scroll-behavior: smooth; }
/* 커스텀 스크롤바 */
```

---

## 기술 스택 공식 아이콘 (프로젝트 카드)

**Devicons CDN** 사용: `https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/`

`<head>`에 CDN 추가:
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css"/>
```

| 기술 | Devicon 클래스 | 배지 색 |
|------|--------------|---------|
| JAVA | `devicon-java-plain colored` | orange-400 |
| ORACLE | `devicon-oracle-original colored` | red-400 |
| MYSQL | `devicon-mysql-original colored` | blue-400 |
| PostgreSQL | `devicon-postgresql-plain colored` | cyan-400 |
| MariaDB | `devicon-mariadb-original colored` | teal-400 |
| SQLSERVER / MS-SQL | `devicon-microsoftsqlserver-plain colored` | yellow-400 |
| TIBERO | 아이콘 없음 → 텍스트 전용 배지로 표시 | violet-400 |

구현 방법: `<span class="flex items-center gap-1.5 ..."><i class="devicon-java-plain colored text-base"></i>JAVA</span>` 형태로 카드 하단 기술 뱃지에 적용 (아이콘 크기 `text-base` = 16px).

---

## 화면 전환 회오리 효과 (Whirlwind Transition)

네비게이션 링크 클릭 또는 필터 버튼 클릭 시 콘텐츠가 회오리(rotate + scale + fade) 형태로 전환되는 효과:

### 섹션 이동 시 (scroll 전환)
```css
@keyframes whirlIn {
  from { opacity: 0; transform: rotate(-8deg) scale(0.92); }
  to   { opacity: 1; transform: rotate(0deg) scale(1); }
}
/* Intersection Observer로 섹션 진입 시 적용 */
.section-whirl { animation: whirlIn 0.6s cubic-bezier(0.34,1.56,0.64,1) forwards; }
```

### 프로젝트 필터 전환 시
```javascript
// 필터 변경 → 기존 카드 whirl-out → hidden → 새 카드 whirl-in
function filterWithTransition() {
  // 1. 보이는 카드 전체에 whirl-out 클래스 추가 (rotate + fade-out)
  // 2. 200ms 후 hidden 처리 + 새 카드 unhidden
  // 3. 새 카드에 whirl-in 클래스 적용 (stagger delay)
}

@keyframes whirlOut {
  from { opacity: 1; transform: rotate(0deg) scale(1); }
  to   { opacity: 0; transform: rotate(6deg) scale(0.9); }
}
@keyframes whirlIn {
  from { opacity: 0; transform: rotate(-6deg) scale(0.9); }
  to   { opacity: 1; transform: rotate(0deg) scale(1); }
}
```

stagger 효과: 카드마다 `animation-delay: calc(index * 40ms)` 적용해 순차적으로 나타남.

---

## 역할 배지 색상

| 역할 | 배지 색 |
|------|---------|
| PM | yellow-400 |
| PL | green-400 |
| 개발 | blue-400 |
| 운영 | purple-400 |
| 개발/운영 | cyan-400 |

---

## 반응형 전략

| 뷰포트 | 주요 변경 |
|--------|---------|
| 기본 (< md) | 단일 컬럼, 햄버거 메뉴 표시 |
| md (≥ 768px) | 2컬럼 그리드, 데스크탑 nav 표시 |
| lg (≥ 1024px) | 3컬럼 프로젝트 그리드 |

---

## 연락처

- Email: ckddlfwjs@gmail.com
- Phone: 010-9959-2076

---

## 검증 방법

1. `index.html`을 브라우저에서 직접 열기 (file:// 프로토콜 OK)
2. 확인 항목:
   - Hero → About → Skills → Projects → Contact 순 스크롤 렌더링
   - 모바일 뷰포트(375px)에서 햄버거 메뉴 동작
   - Projects 필터 버튼 클릭 → 카드 필터링
   - 연도 셀렉트 변경 → 카드 필터링
   - 이메일 카드 클릭 → mailto: 링크 동작
   - 전화 카드 클릭 → tel: 링크 동작
