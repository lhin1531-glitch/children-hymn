# 어린이 찬송 · 전체 링크

어린이 찬송 370곡(한글 146 · 영문 224)의 듣기·악보·가사·율동 영상을 모은 단일 HTML 페이지입니다.

- **바로 열기:** https://lhin1531-glitch.github.io/children-hymn/
- 파일: `index.html` 하나로 자체 완결(외부 스크립트·스타일 요청 없음). 곡별 링크는 유튜브·Hymnal.net·SoundCloud·Google Drive 로 연결됩니다. (`더 패런` 사이트 링크는 2026-12-31 제거)
- **악보 바로 보기(CDN):** 한글 146곡의 진짜 악보 WebP는 `sheets/<곡ID>.webp` (146장 · 12.03 MB) 로 저장소에 함께 들어 있어, 곡을 열면 Google Drive를 거치지 않고 GitHub Pages CDN에서 바로 뜹니다. 아래 `[🎼 악보 크게 열기]` · `[⬇️ 악보 PDF 저장]` · `[🖼 악보 미리보기]` 버튼도 그대로 있습니다.
- **💃 율동 탭 (79곡):** 율동 영상이 있는 79곡은 상세 탭이 `악보 | 가사 | 율동`. `율동` 탭을 누를 때만 `youtube-nocookie.com/embed/<VIDEO_ID>?rel=0&playsinline=1` iframe을 마운트해 화면 안에서 바로 재생하고, 다른 탭·다른 곡·뒤로 가면 iframe을 제거합니다. 상세 하단의 중복 `▶ 유튜브(율동)` 버튼과 채널 링크(`@ngchildrenwork`)는 없습니다. 율동 탭 안에는 화면이 안 뜰 때를 위한 `▶ 화면이 안 뜨면 YouTube에서 열기` 링크가 함께 있습니다(YouTube가 해당 영상의 다른 웹사이트 재생을 막아 둔 경우 안내).
- **🗑 이 곡 빼기:** 상세의 `🗑 이 곡 빼기`를 누르면 목록에서 숨겨지고 하단 토스트 `곡을 뺐어요 · [되돌리기]`가 뜹니다. `localStorage` `ch-hidden`(JSON 배열)에 저장되며, 뺀 곡이 1곡 이상일 때만 홈 필터에 `🗑 뺀 곡 (N)` 칩이 나타나고, 그 안의 곡 상세에서 `[↩ 다시 넣기]`로 복원합니다.
- 수정할 때는 `work/children-hymns-app/build_standalone.py`(→ `index.html`·`downloads/어린이-찬송-전체링크.html` 동시 출력)와 `sync_gh_pages_sheets.py`(→ `sheets/*.webp`)를 돌린 뒤 커밋·푸시하면 1~2분 안에 자동 반영됩니다.
- `.nojekyll`은 GitHub Pages가 Jekyll 처리 없이 정적 파일을 그대로 올리도록 하는 표시입니다.

원본 제작: 2026-12-31 · 총 370곡(한글 146 · 영문 224) · 링크 1,774개(서로 다른 주소 1,179개) · 악보 WebP 146장 · 율동 탭 79곡
