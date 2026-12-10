# AI_LEARN_SESSION

AI 도구를 활용해 만든 학습용 웹앱, 자동화 스크립트, 기획 문서를 모아 둔 저장소입니다. 각 프로젝트는 폴더별로 분리되어 있으며, 필요한 앱만 실행할 수 있습니다.

## 프로젝트

| 경로 | 내용 |
| --- | --- |
| `todo_app/` | 할 일 추가·수정·삭제, 완료 상태, 우선순위·마감일 정렬을 지원하는 브라우저 Todo 앱 |
| `weather_app/` | 도시 검색과 현재 위치를 이용해 날씨 및 7일 예보를 보여주는 브라우저 앱 |
| `file_based_app/` | 증권 시장 스냅샷 웹앱의 요구사항과 설계 문서 |
| `CLI_CHROME_NANOBANANA/` | Gemini API를 이용해 Markdown 요약을 인포그래픽 이미지로 만드는 CLI |
| `learn/` | 프로젝트별 작업 요약과 학습 기록 |
| `book-summary-infographic/`, `pepe-pepe-infographic/` | 책 요약 및 인포그래픽 제작을 위한 작업 가이드 |

## 웹앱 실행

Node.js를 설치한 뒤, 저장소 루트에서 각 앱의 서버를 별도 터미널로 실행합니다. 앱마다 독립 실행되며 `npm install`은 필요하지 않습니다.

### Todo 앱

```bash
cd todo_app
node server.js
```

브라우저에서 [http://localhost:8000](http://localhost:8000)을 엽니다. 할 일 데이터는 서버가 아니라 해당 브라우저의 `localStorage`에 저장됩니다.

### 날씨 앱

```bash
cd weather_app
node server.js
```

브라우저에서 [http://localhost:8001](http://localhost:8001)을 엽니다. 도시 검색과 예보 조회에는 Open-Meteo API를 사용합니다. 현재 위치 기능을 쓰면 좌표가 Open-Meteo 및 Nominatim 서비스로 전송되고 브라우저 `localStorage`에 저장됩니다. 위치 정보 사용 방식은 앱 화면의 안내를 확인하세요.

## 인포그래픽 CLI

이미지 생성에는 Node.js 20 이상과 Gemini API 키가 필요합니다. CLI 폴더로 이동한 뒤 `.env` 파일에 키를 설정합니다. 이 폴더의 `.gitignore`는 `.env`를 제외하므로 실제 키를 코드나 문서에 입력하지 마세요.

```dotenv
GEMINI_API_KEY=발급한_API_키
```

범용 인포그래픽 생성 예시:

```bash
cd CLI_CHROME_NANOBANANA
node scripts/generate-ghibli-infographic.mjs \
  --input files/nietzsche-ui-mal/nietzsche-ui-mal-summary-middle-school.md \
  --output nietzsche-summary.png \
  --title "니체의 말 요약" \
  --style ghibli
```

페페 스타일은 `scripts/generate-pepe-infographic.mjs`를 사용합니다. 생성 결과는 입력 파일명과 스타일을 기준으로 `output/` 아래의 작업별 폴더에 저장됩니다. 자세한 옵션과 Windows 실행 방법은 [CLI 안내](CLI_CHROME_NANOBANANA/README.md)를 참고하세요.

## 작업 기록과 설계 문서

- [파일 기반 앱 설계](file_based_app/README.md)
- [Todo 앱 명세](todo_app/todo_app_spec.md)
- [날씨 앱 명세](weather_app/WEATHER_APP_SPEC_260312.md)
- 프로젝트 작업 요약: `learn/` 아래의 세션 문서

## 참고

- 앱별 `server.js`는 개발·학습용 정적 파일 서버입니다.
- 날씨 앱의 자동 갱신과 브라우저 알림은 앱이 열려 있을 때 동작합니다.
- API 키가 필요하다면 프로젝트의 `.gitignore` 설정을 확인하고, 키가 포함된 파일을 커밋하거나 공개하지 마세요.
