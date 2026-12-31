# children-hymn — 어린이 찬송 · 어린이 공과 (GitHub Pages)

같은 저장소에 두 웹앱이 서로 직결되어 있습니다. 둘 다 단일 정적 HTML(외부 스크립트·스타일·폰트 요청 0)입니다.

| 페이지 | 주소 | 파일 | 빌더 |
|---|---|---|---|
| 🎵 어린이 찬송 (370곡) | https://lhin1531-glitch.github.io/children-hymn/ | `index.html` (+ `sheets/*.webp` 146장) | `work/children-hymns-app/build_standalone.py` |
| 🌱 어린이 공과 인상 가이드 (135편) | https://lhin1531-glitch.github.io/children-hymn/lessons/ | `lessons/index.html` | `work/children-lessons-app/build_static.py` |

## 🎵 어린이 찬송 (`index.html`)

- 370곡 = 한글 146 + 영문 224 (`work/children-hymns-app/data.json`). 제외 145곡(선지식 124 + 주 예수님/Lord Jesus 21)은 수록하지 않음. `주 예수` / `Lord Jesus` 표현 0건 · `thepattern.co.kr` 0건.
- 카드 370 + 정적 상세 370 (`악보 | 가사 | 💃 율동`). 한글 146곡 악보는 `sheets/<곡ID>.webp` (CDN).
- 💃 율동 79곡 = Drive preview 68곡(탭 누를 때만 iframe 마운트) + YouTube 전용 11곡(`▶ YouTube에서 열기` 버튼 하나).
- `🗑 이 곡 빼기` / 토스트 되돌리기 / `🗑 뺀 곡 (N)` 칩 / `↩ 다시 넣기`, 즐겨찾기 `ch-fav-{id}`, 최근 본 곡 `ch-recent`.
- **해시 딥링크:** `…/children-hymn/#<song_id>` 로 열면 즉시 그 곡 상세가 열립니다(예: `#k2c3a9be` → 오늘까지 일생 동안). `hashchange` 도 처리하고, 뒤로(‹)를 누르면 해시를 비우고 목록으로 돌아갑니다. `lessons/` 의 `🎵 어울리는 찬송` 항목이 이 링크(`../#<id>`)로 곡의 악보·가사·율동 화면에 바로 갑니다.
- 상단 `📖 공과` 링크(`href="lessons/"`)로 공과 페이지에 갑니다.

## 🌱 어린이 공과 인상 가이드 (`lessons/index.html`)

- 135편 전체(누락 0) · `만 5–6세 | 만 2–3세` 전환(`localStorage` `cl-age`) · 쉬운 속담·격언 46편(빈 89편 숨김) · 회복역 관련 말씀 432구절.
- `☰ 목차` 드로어(135편 전체) · `전체 / 안 읽음 / 읽음` 분류 · 즐겨찾기(`cl-fav-{code}`) · 메모(`cl-note-{code}`) · 읽음(`cl-done-{code}`) · 글씨 크기.
- **🎵 어울리는 찬송:** `work/children-lessons-app/hymn_map.json` — 오직 `data.json` 370곡에 있는 곡만. 135편 모두 한글 찬송 2~4곡(총 369개) + 132편에 영문 1~2곡(총 210개) = 579개 링크 · 고유 209곡. 각 항목은 `<a href="../#<song_id>">` 로 찬송 상세(악보·가사·💃 율동)에 직결, `한글`/`영문` · `💃 율동` · `🎼 악보` 배지.
- 상단 `🎵 찬송` 링크(`href="../"`)로 찬송 목록에 갑니다.
- 정적 페이지라 Pickle 미니 앱 전용 백엔드(`api/lesson-pages/*`, `api/pdf-page/*`)와 `📄 원본 PDF 보기` 버튼은 없습니다(호출 0 · 깨진 링크 0). 원본 PDF 뷰어는 Pickle 미니 앱(`8b037a77-eb60-4f11-9659-86459b911b9f`)에만 있습니다.
- 수정할 때: `cd work/children-lessons-app && python3 make_hymn_map.py && python3 build_static.py` → 커밋·푸시 → 1~2분 안에 반영.

## 빌드·검증 명령

```bash
python3 work/children-hymns-app/build_standalone.py          # index.html + downloads/어린이-찬송-전체링크.html
NODE=/workspace/.local/lib/python3.12/site-packages/playwright/driver/node
$NODE work/children-hymns-app/standalone_smoke.js            # 197항목 ALL PASS
cd work/children-lessons-app && python3 make_hymn_map.py && python3 build_static.py
$NODE work/children-lessons-app/static_smoke.js              # 164항목 ALL PASS
```

`.nojekyll` 은 GitHub Pages가 Jekyll 처리 없이 정적 파일을 그대로 올리도록 하는 표시입니다.
