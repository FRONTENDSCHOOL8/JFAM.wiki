멋사 8기 바닐라프로젝트 2조 정가네입니다. 

## 구성원
|이름|역할|담당페이지|
|------|---|---|
|정현수|조장|로그인|
|정서린|깃관리|회원가입|
|정현주|마일스톤|메인페이지|
|정예슬|기록|랜딩페이지|

## 회의기록
<details>
<summary>📝 1주차 주간 회고</summary>
<div markdown="1">

- [[🧾 WEEK 1 팀 회고록|🧾-WEEK-1-팀-회고록]]
- [[👨🏻‍💻 WEEK 1 개인 회고록 정서린|👨🏻‍💻-WEEK-1-개인-회고록-정서린]]
- [[👨🏻‍💻 WEEK 1 개인 회고록 정현주|👨🏻‍💻-WEEK-1-개인-회고록-정현주]]
- [[👨🏻‍💻 WEEK 1 개인 회고록 정현수|👨🏻‍💻-WEEK-1-개인-회고록-정현수]]
- [[👨🏻‍💻 WEEK 1 개인 회고록 정예슬|👨🏻‍💻-WEEK-1-개인-회고록-정예슬]]
https://github.com/FRONTENDSCHOOL8/JFAM/wiki/_new
</div>
</details>

<details>
<summary>📝 2주차 주간 회고</summary>
<div markdown="2">

- [[🧾 WEEK 2 팀 회고록|🧾-WEEK-1-팀-회고록]]
- [[👨🏻‍💻 WEEK 2 개인 회고록 정서린|👨🏻‍💻-WEEK-2-개인-회고록-정서린]]
- [[👨🏻‍💻 WEEK 2 개인 회고록 정현주|👨🏻‍💻-WEEK-2-개인-회고록-정현주]]
- [[👨🏻‍💻 WEEK 2 개인 회고록 정현수|👨🏻‍💻-WEEK-2-개인-회고록-정현수]]
- [[👨🏻‍💻 WEEK 2 개인 회고록 정예슬|👨🏻‍💻-WEEK-2-개인-회고록-정예슬]]

</div>
</details>

## 주요링크
- 노션 페이지 : [링크](https://www.notion.so/2-643cea5b569b4b34b5737cae1371a4bf)
- Git Commit Message Style : [Git Commit Message Style](https://udacity.github.io/git-styleguide/)
- 네이밍 컨벤션 : [BEM](https://tech.elysia.land/네이밍-컨벤션-bem-b291ba7bff01)
- eslint, prettier : 에어비앤비
- 자바스크립트 스타일 : [참고링크](https://github.com/tipjs/javascript-style-guide)

## 요구사항

- 슬라이드가 필요한 ui에서는 **[[swiper.js](https://swiperjs.com/)](https://swiperjs.com/)**를 사용해주세요.
    - 각 슬라이드를 데이터로 받아 동적으로 렌더링 되도록 만들어주세요.
    - 슬라이드의 `prev`, `next` 버튼도 구현해주세요.
    - 키보드 키로도 작동되도록 구현해주세요.
- [[localStorage](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)를 사용하여 “시청 중인 컨텐츠”의 UI를 구성해주세요.
- 랜딩페이지 애니메이션을 구현해 주세요.
- “회원가입 기능”을 구현해주세요.
    - 최소한 이메일, 비밀번호 입력 필드(`input`), 제출 버튼(`button`)을 가지도록 구성해주세요.
- 이메일과 비밀번호의 유효성을 확인합니다.
    - 이메일 조건 : 최소 `@`, `.` 포함
    - 비밀번호 조건 : 특수문자 포함 최소 6자 - 최대 16자
    - 이메일과 비밀번호가 모두 입력되어 있고, 조건을 만족해야 제출 버튼이 활성화 되도록 구현해주세요.
- 회원가입을 통해 사용자(user)를 생성하고 관리합니다.
    - 데이터 통신을 통해 유저를 생성하고 관리해주세요
    - 유저의 회원을 탈퇴할 수 있는 기능을 구현해주세요
    - 로그인된 유저를 인식하여 UI를 다르게 랜더링해주세요
    - 로그인되지 않은 사용자면 회원가입 페이지로 리디렉션 시켜주세요
    - 회원가입시 중복된 유저가 있는지 체크해주세요