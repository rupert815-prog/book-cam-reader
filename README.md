# book-cam-reader

카메라로 그림책 쪽을 비추면 글자를 읽어 주는 개인용 단일 HTML 웹앱입니다.
서버는 없으며, Gemini API 키는 방문자의 브라우저 `localStorage`에만 저장됩니다.
저장소에는 API 키가 포함되어 있지 않습니다.

- 앱: https://rupert815-prog.github.io/book-cam-reader/
- 소스: `index.html` (단일 파일)

## 읽어 주는 목소리

- **Gemini 구연 목소리(기본)**: 저장해 둔 Gemini API 키로 `gemini-3.8-flash-lite-tts`(Gemini 3.8 Flash-Lite TTS, `v1beta` `generateContent`)를 호출해 글자를 그림책 구연가 목소리로 읽어 줍니다.
  - 요청: `contents[].parts[].text`에는 읽을 글자만 넣고, 말투는 `speechMetadata.style`로 전달합니다. `systemInstruction`·`temperature` 등은 보내지 않습니다(모델이 400으로 거부).
  - 응답: unary 요청은 `audio/wav`(24kHz 모노 16-bit PCM)를 `candidates[0].content.parts[0].inlineData.data`에 base64로 돌려줍니다. 헤더 없는 `audio/l16`이 오면 44바이트 WAV 헤더를 붙여 재생합니다.
  - 같은 쪽·같은 목소리는 메모리 캐시(최대 16개, 30분)에서 바로 다시 재생하므로 ‘다시 듣기’는 API를 다시 부르지 않습니다.
  - 실패(한도·네트워크·재생 차단)하면 잠시 안내만 띄우고 **폰 기본 음성**(Web Speech API `speechSynthesis`)으로 자동으로 읽어 줍니다.
- **폰 기본 음성**: 브라우저 내장 한국어 음성(ko-KR). 설정에서 두 방식과 구연가 목소리(Sulafat·Vindemiatrix·Aoede·Leda·Kore)를 고를 수 있습니다.
