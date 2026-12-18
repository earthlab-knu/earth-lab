# EARTH Lab 홈페이지

EARTH Lab (Energy, AI, Resilience, Testing & Hazards in geotechnics) · 지반재해·에너지 연구실

`index.html` 파일 하나로 된 정적 홈페이지입니다. 영어/한국어 전환 버튼이 있고, 빌드 도구가 필요 없습니다.
내용은 강원대학교 토목공학과 기존 연구실 페이지(소개·구성원·연구·논문·장비)를 바탕으로 정리했습니다.

## 업데이트가 필요한 항목

- 구성원: `#people` 섹션 (재학생 명단), 스크립트의 `alumni` 배열 (졸업생)
- 2025–2026년 논문 저자 목록과 DOI
- 진행 과제의 기간 (Brain Pool, KRRI 철도비탈면)
- 연구실 이름을 바꾸려면 `EARTH`를 모두 찾아 바꾸면 됩니다 (국문명은 `지반재해·에너지 연구실`).

## 내용 수정 방법

모든 문장은 영어와 한국어가 짝으로 들어 있습니다.

```html
<span class="en">English text</span><span class="ko">한국어 문장</span>
```

논문 추가: 해당 연도의 `<ol>` 안에 아래 형식으로 넣습니다.

```html
<li class="pub"><div class="t">제목</div><div class="a">저자, <strong>C.-Y. Yune</strong> · <span class="j">저널</span> · <a href="https://doi.org/...">DOI</a></div></li>
```

전체 과제 목록, 특허, 졸업생은 파일 아래쪽 `<script>` 안의 `projects`, `patents`, `alumni` 배열에서 한 줄씩 추가·수정합니다.

## GitHub Pages로 배포하기

1. GitHub 계정을 만들고 로그인합니다.
2. 새 저장소를 만듭니다. 이름을 `아이디.github.io`로 하면 주소가 `https://아이디.github.io`가 됩니다. (예: 저장소 이름 `earth-lab` → `https://아이디.github.io/earth-lab`)
3. 저장소에 `index.html`과 `images` 폴더를 함께 올립니다 (웹에서 **Add file → Upload files**에 폴더째 끌어다 놓기).
4. **Settings → Pages**에서 Source를 `main` 브랜치, `/ (root)`로 지정합니다.
5. 1~2분 뒤 주소로 접속하면 됩니다. 이후에는 `index.html`만 수정해서 다시 올리면 됩니다.
