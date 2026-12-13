# 3쿠션 당구

국제식 대대 테이블(2.84 × 1.42 m)에서 치는 3쿠션(캐롬) 당구 시뮬레이터입니다.
PC와 휴대폰 브라우저에서 바로 실행되고, 휴대폰에서는 홈 화면에 추가하면 앱처럼 쓸 수 있습니다.

## 기능
- 실제 규격·측정값 기반 물리 (쿠션: Mathavan 2010 모델, 공끼리 마찰·스로)
- 조준 → 두께·당점·힘 조정 → 샷의 단계별 화면, 끌어서 옮기는 조정 패널
- 컴퓨터 대전(초급·중급·고급), 2인 대전, 혼자 연습
- HELP 샷 추천, 리플레이, 효과음

## GitHub Pages로 올리기
1. GitHub에서 새 저장소를 만듭니다 (예: `three-cushion`, **Public**).
2. 이 폴더의 파일을 모두 올립니다: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md`, `icons/` 폴더.
3. 저장소의 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 정하고 Save.
4. 1~2분 뒤 `https://<아이디>.github.io/three-cushion/` 에서 열립니다.

## 휴대폰에 앱처럼 설치
- 아이폰(사파리): 공유 버튼 → **홈 화면에 추가**
- 안드로이드(크롬): 메뉴 ⋮ → **홈 화면에 추가** 또는 **앱 설치**

## 업데이트할 때
`index.html`을 새 버전으로 바꿔 올리고, `sw.js` 맨 위의 `three-cushion-v1`을 `v2`처럼 올려 주면
이미 설치한 휴대폰에서도 다음 실행 때 새 버전으로 바뀝니다.
