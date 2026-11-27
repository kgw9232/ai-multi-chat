# 🤖 멀티 AI 채팅 (GPT · Gemini · Claude)

하나의 질문을 **OpenAI GPT · Google Gemini · Anthropic Claude**에게 동시에 보내고, 답변을 나란히 비교하는
브라우저 전용 멀티 AI 채팅창입니다. 서버 없이 동작하는 **단일 `index.html` 정적 웹앱**이며, GitHub Pages에서 바로 열 수 있습니다.

- 라이브: https://kgw9232.github.io/ai-multi-chat/
- API 키는 **오직 내 브라우저(localStorage)** 에만 저장되고, 요청은 각 AI 제공사의 API로 브라우저에서 직접 전송됩니다.

---

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| 멀티 전송 | 질문 1번으로 켜 둔 AI들이 **동시에(병렬)** 답변 |
| AI 구분 | GPT(🟢 초록) · Gemini(🔵 파랑) · Claude(🟠 주황) 뱃지·말풍선 색상 구분 |
| 응답 시간 | AI별 소요 시간 표시 (`1.2s`), 실패 시 실패 시간과 사유 표시 |
| 1:1 전환 | 사이드바에서 `전체(멀티)` 또는 특정 AI 하나만 선택 |
| 맥락 전달 | `내 답변만` / `다른 AI 답변까지 참고` / `매 질문 독립` 3단계 |
| 페르소나 | 기본 어시스턴트 · 친근한 비서 · 냉철한 분석가 · 시니어 개발자 · 직접 입력 |
| 모델 선택 | 기본 모델 목록에서 고르거나 **모델명을 직접 입력** (datalist 지원) |
| 창의성 | temperature 슬라이더 (0 ~ 1.5) |
| 대화 저장 | `localStorage` 자동 저장, 새로고침 후 이어서 대화 |
| 내보내기 | 대화 전체를 `.md` 파일로 다운로드 |
| 관리 | 대화 초기화, **API 키 전체 삭제** |
| 테마 | 다크 / 라이트 모드 (선택 유지) |
| 반응형 | 모바일(사이드바 슬라이드) · 태블릿 · 데스크톱 |

### 지원 API

| AI | 엔드포인트 | 기본 모델 |
| --- | --- | --- |
| GPT | `POST https://api.openai.com/v1/chat/completions` | `gpt-4o-mini` |
| Gemini | `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` | `gemini-2.5-flash` |
| Claude | `POST https://api.anthropic.com/v1/messages` | `claude-sonnet-4-5` |

Claude는 브라우저 직접 호출을 위해 `anthropic-dangerous-direct-browser-access: true` 헤더를 함께 보냅니다.

---

## 🚀 사용법

1. 페이지 오른쪽 위 **설정**을 엽니다.
2. 사용할 AI의 API 키를 붙여넣고 **저장**합니다.
   - GPT: <https://platform.openai.com/api-keys>
   - Gemini: <https://aistudio.google.com/app/apikey>
   - Claude: <https://console.anthropic.com/settings/keys>
3. 사이드바에서 참여할 AI를 켜고 필요하면 페르소나·맥락 전달을 고릅니다.
4. 질문을 입력하고 **Enter**(줄바꿈은 Shift+Enter)로 전송합니다.
5. 답변 비교 후 이어서 질문하거나, **.md 내려받기**로 대화를 저장합니다.

> 💡 한 AI만 쓰고 싶다면 응답 모드에서 `GPT 1:1`처럼 선택하세요.

### 키 발급 비용 안내

API 키 사용은 각 제공사의 **유료 사용량**으로 과금될 수 있습니다(무료 쿼터 제공 범위는 제공사 정책에 따름).
처음에는 저렴한 모델(`gpt-4o-mini`, `gemini-2.5-flash`, `claude-3-5-haiku-latest` 등)로 테스트하는 것을 권장합니다.

---

## 🔒 개인정보 · 보안

- **서버가 없습니다.** 이 앱은 정적 파일만 호스팅하며, 어떤 키나 대화도 운영자에게 전송되지 않습니다.
- API 키와 대화 내역은 브라우저의 `localStorage`(`amc.keys.v1`, `amc.chat.v1`, `amc.settings.v1`)에만 저장됩니다.
- 요청은 다음 세 도메인으로만 직접 전송됩니다: `api.openai.com`, `generativelanguage.googleapis.com`, `api.anthropic.com`.
- 같은 브라우저에서 실행되는 다른 스크립트는 이론상 `localStorage`를 읽을 수 있으므로, **공용 PC에서는 사용 후 `키 전체 삭제`** 를 눌러 주세요.
- 키는 화면에 마스킹되어 표시되며, 대화 기록에는 저장되지 않습니다.
- 브라우저 확장 프로그램(광고 차단 등)이 API 요청을 막으면 "연결 실패(CORS/네트워크)" 오류가 날 수 있습니다. 해당 사이트를 예외 처리하세요.

---

## 🛠 기술 스택

- HTML + 바닐라 JavaScript (프레임워크·빌드 도구 없음)
- [Tailwind CSS CDN](https://tailwindcss.com/) + 소량의 자체 CSS(다크 모드 변수)
- `fetch` + `AbortController` (요청 중단 지원)
- 마크다운 최소 렌더러(코드 블록·목록·강조·링크) 내장 — 외부 라이브러리 없음

```
.
├── index.html   # 앱 전체 (UI + 로직)
├── README.md
└── .nojekyll    # GitHub Pages Jekyll 처리 비활성화
```

---

## 💻 로컬에서 열기

`index.html`을 브라우저로 열면 바로 동작합니다. (`file://`에서도 동작하지만, 일부 브라우저는 로컬 파일의
`localStorage`를 제한할 수 있어 간단한 정적 서버 사용을 권장합니다.)

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 🌐 GitHub Pages 배포

1. 저장소 → **Settings → Pages**
2. Source: `Deploy from a branch` · Branch: `main` · Folder: `/ (root)`
3. 몇십 초 뒤 `https://<사용자>.github.io/ai-multi-chat/` 에서 열립니다.

---

## ⚠️ 알아둘 점

- **OpenAI 키 오류가 "연결 실패"로 보이는 이유**: OpenAI는 유효하지 않은 키 요청에 CORS 헤더 없이 401을 돌려줍니다. 브라우저는 그 응답을 읽을 수 없어 네트워크 오류처럼 표시합니다. 키를 먼저 확인하세요. (Gemini·Claude는 400/401 사유가 그대로 표시됩니다.)
- API 키가 브라우저에 있다는 것은, 그 브라우저를 쓰는 사람이 키를 쓸 수 있다는 뜻입니다. 개인 기기에서만 사용하세요.
- 제공사 정책·모델명은 바뀔 수 있습니다. 모델명 오류(404)가 나면 설정에서 최신 모델명으로 바꿔 주세요.
- 응답 품질·정확성은 각 모델의 책임이며, 이 앱은 표시만 합니다.
