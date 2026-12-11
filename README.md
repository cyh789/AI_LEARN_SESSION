# AI_LEARN_SESSION

AI 도구를 활용해 만든 학습용 웹앱, 자동화 스크립트, 기획 문서를 모아 둔 저장소입니다. 각 프로젝트는 폴더별로 분리되어 있으며, 필요한 앱만 실행할 수 있습니다.

## 시작하기

저장소를 복제한 뒤 프로젝트 루트에서 각 앱을 실행합니다.

```bash
git clone https://github.com/cyh789/AI_LEARN_SESSION.git
cd AI_LEARN_SESSION
node --version
```

웹앱 실행에는 Node.js가 필요합니다. 인포그래픽 CLI는 Node.js 20 이상과 Gemini API 키가 필요합니다. 웹앱은 별도 패키지 설치 없이 실행할 수 있습니다.

## 프로젝트

| 경로 | 내용 |
| --- | --- |
| [todo_app/](todo_app/) | 할 일 추가·수정·삭제, 완료 상태, 우선순위·마감일 정렬을 지원하는 브라우저 Todo 앱 |
| [weather_app/](weather_app/) | 도시 검색과 현재 위치를 이용해 날씨 및 7일 예보를 보여주는 브라우저 앱 |
| [file_based_app/](file_based_app/) | 증권 시장 스냅샷 웹앱의 요구사항과 설계 문서 |
| [CLI_CHROME_NANOBANANA/](CLI_CHROME_NANOBANANA/) | Gemini API를 이용해 Markdown 요약을 인포그래픽 이미지로 만드는 CLI |
| [learn/](learn/) | 프로젝트별 작업 요약과 학습 기록 |
| [book-summary-infographic/](book-summary-infographic/), [pepe-pepe-infographic/](pepe-pepe-infographic/) | 책 요약 및 인포그래픽 제작을 위한 작업 가이드 |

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

## 문제 해결

- **`EADDRINUSE` 오류**: 해당 포트(토도 앱 `8000`, 날씨 앱 `8001`)를 다른 프로세스가 사용 중입니다. 기존 서버를 종료하거나 프로젝트의 `server.js`에서 포트를 조정하세요.
- **Gemini API 키를 찾을 수 없음**: `CLI_CHROME_NANOBANANA/.env`에 `GEMINI_API_KEY`가 있는지 확인하고, CLI 디렉터리로 이동한 뒤 명령을 실행하세요.
- **Gemini API `429` 또는 할당량 오류**: 요청 한도나 계정 요금제 문제일 수 있습니다. Google AI Studio에서 할당량과 결제 상태를 확인하세요. 반복 재시도만으로 해결되지 않을 수 있습니다.
- **입력 Markdown 파일을 찾을 수 없음**: CLI 명령의 `--input` 경로는 `CLI_CHROME_NANOBANANA/` 기준인지 확인하세요.

## 참고

- 앱별 `server.js`는 개발·학습용 정적 파일 서버입니다.
- 날씨 앱의 자동 갱신과 브라우저 알림은 앱이 열려 있을 때 동작합니다.
- API 키가 필요하다면 프로젝트의 `.gitignore` 설정을 확인하고, 키가 포함된 파일을 커밋하거나 공개하지 마세요.

## 개인정보 및 보안 안내

이 저장소는 공개 저장소이므로 커밋한 코드, 문서, 이미지와 Git 이력은 누구나 볼 수 있습니다. 개인 정보나 비밀 값은 저장소에 올리지 마세요.

- **API 키와 비밀 값**: Gemini 키는 `CLI_CHROME_NANOBANANA/.env`에만 저장합니다. 해당 폴더의 `.gitignore`는 `.env`를 제외하지만, 다른 위치의 비밀 파일까지 자동으로 제외하지는 않습니다. 커밋하기 전에 변경 파일을 확인하세요. 키가 노출되었다면 파일에서 지우는 것만으로는 충분하지 않으므로 제공자 콘솔에서 즉시 폐기하고 새 키를 발급하세요.
- **이미지 생성 입력**: 인포그래픽 CLI에 전달한 Markdown 요약은 Gemini API 요청에 포함됩니다. 외부 서비스에 전송해도 되는 내용만 입력하세요.
- **위치 정보**: 날씨 앱에서 현재 위치를 사용하면 좌표가 Open-Meteo와 Nominatim에 전송되고 브라우저 `localStorage`에 저장됩니다. 사용 여부를 직접 선택하고, 공용 기기에서는 브라우저 저장 데이터를 주의해서 관리하세요.
- **Todo 데이터**: Todo 항목은 서버가 아닌 해당 브라우저의 `localStorage`에 저장됩니다. 같은 브라우저 프로필에 접근할 수 있는 사람은 내용을 볼 수 있습니다.
- **로컬 서버**: 앱의 `server.js`는 `127.0.0.1`에만 바인딩되며, 인증이나 접근 제어가 없는 학습용 정적 서버입니다. 로컬 테스트 용도로만 사용하고, 인터넷이나 신뢰할 수 없는 네트워크에 공개하지 마세요.
- **커밋 작성자 정보**: 커밋의 작성자 이름과 이메일은 Git 이력에서 공개될 수 있습니다. GitHub 계정의 noreply 이메일을 사용하고, 공개 전 과거 커밋 이력도 확인하세요. 이력을 수정하더라도 이전 커밋의 직접 링크가 계속 열리거나 기존 복제본·포크·캐시에 정보가 남을 수 있습니다. 이메일 노출 이력을 재작성한 경우 GitHub Support에 이전 커밋 객체의 제거를 요청하고, 포크 및 복제본은 별도로 확인하세요.

## 라이선스

저장소 루트에는 현재 프로젝트 전체에 적용되는 `LICENSE` 파일이 없습니다. GitHub에서 코드를 볼 수 있다는 것만으로 재사용이나 재배포 권한이 부여되는 것은 아니므로, 코드를 가져다 쓰기 전 권리자에게 확인하세요. 참고 자료, 이미지 및 포함된 외부 도구에는 각각 별도의 이용 조건이 적용될 수 있습니다.
