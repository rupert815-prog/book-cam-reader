# book-cam-reader

카메라로 그림책 쪽을 비추면 글자를 읽어 주고, 한 번 읽어 준 책을 기기에 기억해 두었다가
다시 비추거나 책장에서 카메라 없이 다시 읽어 주는 개인용 단일 HTML 웹앱입니다.
서버는 없으며, Gemini API 키와 읽은 책 기록은 방문자의 브라우저(이 기기)에만 저장됩니다.
저장소에는 API 키가 포함되어 있지 않습니다.

- 앱: https://rupert815-prog.github.io/book-cam-reader/
- 소스: `index.html` (단일 파일)

## 읽은 책 기억 · 📚 읽은 책(책장)

- **자동 기억**: 쪽을 읽으면(또는 기억한 쪽을 다시 비추면) 쪽 글(`text`)과 지각 해시(`dhash`),
  만들어진 구연 목소리 오디오를 브라우저 **IndexedDB**(`bcr_library_db`)에 저장합니다.
  - `books`: `id`, `title`, `createdAt`, `updatedAt`, `pageCount`, `lastPageIndex`, `voice`, `coverHash`
  - `pages`: `id`, `bookId`, `pageNum`, `text`, `dhash`, `note`, `createdAt`, `updatedAt`, `ocrModel`, `audioMime`, `audioSize`, `audioVoice`, `audioTs`
  - `audio`: `pageId`, `voice`, `mime`, `bytes`(ArrayBuffer), `size`, `ts` — 오디오 원본은 따로 두어 목록·기억 찾기가 가볍고, ‘오디오만 비우기’가 쉽습니다.
- **책 묶기**: 처음 읽은 쪽에서 `새 그림책 M/D HH:MM` 책이 자동으로 만들어지고, 화면의 ‘지금 읽는 책’에서
  `＋ 새 책`으로 새 책을 시작하거나 제목을 눌러 바꿀 수 있습니다. 마지막으로 읽던 책은 `localStorage`의 `bcr.curBook`에 기억합니다.
- **다시 비추면 기억에서 바로 재생**: 카메라가 잡은 쪽의 `dhash`가 저장된 쪽과 **해밍 거리 5 이하**(64비트 중 5비트, 약 92% 일치)로
  가까우면(현재 책 우선 → 없으면 전체 책) Gemini OCR을 부르지 않고 저장된 글을 바로 보여 주며,
  같은 목소리의 저장 오디오가 있으면 Gemini TTS 없이 즉시 재생합니다. API 키가 없어도 기억한 쪽은 읽어 줍니다.
  - 오인(다른 쪽 글·소리를 들려주는 것)을 피하려고 임계값은 보수적으로 5비트입니다. 6비트 이상 다르면 기억으로 보지 않고 새로 읽습니다.
  - 같은 책 안에 해밍 거리 5 이하인 쪽이 이미 있으면 새 쪽을 만들지 않고 그 쪽을 갱신합니다(중복 저장 방지).
  - 다른 책의 쪽이면 그 책으로 ‘지금 읽는 책’을 바꾸고 이어서 읽습니다.
  - 상태 배지에 `저장됨` / `기억한 쪽 · 《책》 N쪽`을 띄우며, 기억한 쪽에는 `✨ AI로 다시 읽기`(강제 재인식·재생성) 버튼이 나옵니다.
- **📚 읽은 책 화면**: 책 목록(제목·쪽 수·마지막 읽은 시각·오디오 용량, 이어 읽기·제목 수정·삭제),
  전체 사용량(책·쪽·글·오디오 크기)과 `오디오만 비우기`(글은 유지), 책 상세 다시 읽기
  (`◀ 이전` / `▶ 재생·■ 정지` / `다음 ▶`, `연속 읽기` 토글, 현재 쪽 글, 쪽 고르기, 개별 쪽 삭제,
  저장된 목소리가 없는 쪽은 `🎙 목소리 만들기`로 생성·저장).
- **안전 폴백**: IndexedDB를 못 쓰거나(프라이빗 모드 등) 열지 못하면 앱이 죽지 않고 이번 화면에서만 기억하는
  메모리 모드로 동작하며 안내를 띄웁니다. 저장 공간이 부족하면(`QuotaExceededError`) 오디오 저장만 건너뛰고 글은 기억합니다.
- 이 기능은 서버로 아무것도 보내지 않으며, 기존 `localStorage` 설정(`book_cam_gemini_key`, `bcr.ttsMode`, `bcr.ttsVoice`, `bcr.rate` 등)과
  별도로 동작합니다.

## 읽어 주는 목소리

- **Gemini 구연 목소리(기본)**: 저장해 둔 Gemini API 키로 `gemini-3.8-flash-lite-tts`(Gemini 3.8 Flash-Lite TTS, `v1beta` `generateContent`)를 호출해 글자를 그림책 구연가 목소리로 읽어 줍니다.
  - 요청: `contents[].parts[].text`에는 읽을 글자만 넣고, 말투는 `speechMetadata.style`로 전달합니다. `systemInstruction`·`temperature` 등은 보내지 않습니다(모델이 400으로 거부).
  - 응답: unary 요청은 `audio/wav`(24kHz 모노 16-bit PCM)를 `candidates[0].content.parts[0].inlineData.data`에 base64로 돌려줍니다. 헤더 없는 `audio/l16`이 오면 44바이트 WAV 헤더를 붙여 재생합니다.
  - 같은 쪽·같은 목소리는 메모리 캐시(최대 16개, 30분)와 IndexedDB에 저장한 오디오에서 바로 다시 재생하므로 ‘다시 듣기’는 API를 다시 부르지 않습니다.
  - 실패(한도·네트워크·재생 차단)하면 잠시 안내만 띄우고 **폰 기본 음성**(Web Speech API `speechSynthesis`)으로 자동으로 읽어 줍니다.
- **폰 기본 음성**: 브라우저 내장 한국어 음성(ko-KR). 설정에서 두 방식과 구연가 목소리(Sulafat·Vindemiatrix·Aoede·Leda·Kore)를 고를 수 있습니다.

## 검증 한계

- 자동 검증은 모의 DOM·모의 IndexedDB(QuickJS)로 진행했으며 실제 Gemini 키 호출·실제 휴대폰(안드로이드 크롬) 카메라/저장소에서의
  첫 성공 확인은 아직 없습니다. (저장 용량·자동 재생 정책·IndexedDB 할당량은 실제 기기에서 다를 수 있습니다.)
