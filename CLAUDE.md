# 우리집 일본어 — 작업 안내 (Claude용)

가족용 일본어 단어 게임. 사용자는 손동현 님이고, 답은 한국어로 쉬운 말로 한다.

## 처음 작업할 때 한 번만 알릴 것

이 저장소에서 처음 작업을 시작하면, 다른 일보다 먼저 사용자에게 아래 내용을 짧게 알린다.
알린 뒤에는 이 섹션("처음 작업할 때 한 번만 알릴 것")을 이 파일에서 지우고 커밋·푸시해서 다음부터는 다시 알리지 않는다.

> 지금부터 「우리집 일본어」를 Claude Code에서 작업해요.
> - 이제 이 저장소(sfsas010-debug/woorijip-japanese)가 기준이에요. 여기서 고치고 main에 올리면 1~2분 뒤 가족 주소(https://sfsas010-debug.github.io/woorijip-japanese/)에 반영돼요.
> - 예전 claude.ai 링크는 "기록 옮기기"용으로만 남겨 두고, 더 이상 고치지 않아요.
> - 시작 전에 이 컴퓨터의 GitHub 로그인(`gh auth status`)과 올리기 권한을 확인할게요.

그다음 실제로 `gh auth status`와 `git push --dry-run`으로 권한을 확인하고 결과를 알려 준다.

## 구조

- `index.html` 하나에 앱 전체(화면, 단어 데이터, 그림, 로직)가 들어 있다.
  - 단어 데이터: 스크립트 안의 `V` 객체 (`일본어|읽기|로마자|뜻`)
  - 그림: `PIC` 객체 (48x48 SVG, 직접 그린 것)
  - 레벨: `LV`(첫걸음·생활·여행, 각 레슨 10개), 글자 연습: `KP`(히라가나·가타카나)
- `window.claude`가 없으면 `CL.use()`가 null을 돌려주므로 Claude 전용 기능(db, user, tts) 없이 동작한다. 기록은 각 기기의 localStorage(`jpfam-local`)에 저장된다.
- 발음은 휴대폰 내장 음성(speechSynthesis, ja-JP). Brave 브라우저는 소리를 막을 수 있다.
- `?import=코드`로 열면 예전 주소에서 보낸 기록을 합쳐서 가져온다.
- `manifest.json`과 `icon-*.png`, `apple-touch-icon.png`는 홈 화면 설치용.

## 배포

- main 브랜치에 푸시하면 GitHub Pages가 자동으로 다시 배포한다(1~2분).
- 고친 뒤에는 휴대폰 크기(390px)로 화면을 열어 확인하고 올린다.
