# Parallax 작업 인수인계

기준 브랜치는 `main`입니다. 인수인계 직전 코드 커밋은 `d45dcbb`(하이픈 분철은 쪽 간격을 따지지 않는다)입니다. 직전 리팩터링(`82f0f6b`)에서 Electron과 단일 HTML 뷰어가 공용 리더를 쓰도록 정리했고, 웹 사전 조회를 복원했습니다.

## 다른 PC에서 시작하기

Windows PowerShell 기준입니다. 기존 복제본이 있으면 그 디렉터리에서 `git status --short --branch`를 확인하고 `git pull --ff-only`로 업데이트합니다.

```powershell
git clone https://github.com/jangwonboo/parallax.git
cd parallax
npm ci
npm test
```

인수인계 환경은 Node.js 24.15.0과 Python 3.14.6입니다. Electron은 `npm start`로 실행하고 HTML판은 Chrome이나 Edge에서 `html/parallax.html`을 엽니다. API 키 없이도 기존 번역을 읽을 수 있습니다.

## API 키와 작업 파일

- `parallax-keys.zip`에는 두 API 키가 들어 있는 `.env`를 AES-256으로 암호화해 담았습니다. 7-Zip 등 AES 암호화를 지원하는 도구로 저장소 루트에 풉니다. 암호는 기존 PC의 `passcode.txt`에서 별도 경로로 전달받아 입력합니다. `.env`가 이미 있으면 필요한 항목만 병합합니다.
- `DATALAB_API_KEY`는 PDF OCR에서 루트 `.env`를 읽어 사용합니다. Electron 번역은 `.env`에 있는 `ANTHROPIC_API_KEY`를 앱의 **파일 → Anthropic API 키**에서 등록하거나, 실행 셸의 환경변수로 지정합니다.
- 실제 작업 책 `ebook__output__signals.parallax`는 Git에서 제외됩니다. 이 책을 이어서 편집하려면 기존 PC에서 앱을 닫은 후 파일을 별도로 옮깁니다. 원본 PDF와 중간 산출물도 작업에 필요할 때 별도로 복사합니다.

## 코드와 검증

- 실행 절차는 [README.md](README.md)와 [USAGE.md](USAGE.md)를 따릅니다. [CONTEXT.md](CONTEXT.md)는 이전 결정과 작업 기록입니다.
- 두 뷰어의 공용 렌더링은 `src/reader/`에 있습니다. `html/parallax.html`은 템플릿과 공용 소스를 바꾼 뒤 `node html/build.mjs`로 다시 생성합니다.
- PDF 파이프라인은 `pdf2parallax.zip`을 풀어 사용합니다. OCR 모듈 사본은 `vendor/vlmparse/`에 있습니다.
- 인수인계 전 `npm test`와 브라우저·Electron 스모크 테스트가 통과했습니다. 화면 검증을 다시 하려면 `python scripts/make-reader-fixture.py`로 가상 책을 만든 후 `node scripts/smoke-browser.mjs`와 `node scripts/smoke-browser.mjs --electron`을 실행합니다.

## 다음 세션에 붙여 넣을 프롬프트

> Parallax 작업을 이어받아 줘. 먼저 handoff.md, README.md, USAGE.md를 읽고 git status --short --branch와 최근 커밋을 확인해. npm ci가 필요한지 확인하고 npm test로 기준 상태를 검증해. 뷰어 변경은 src/reader의 공용 코드와 Electron·HTML 양쪽 진입점을 함께 확인해. PDF 변환 변경이면 pdf2parallax.zip의 최신 내용부터 확인해. API 키 값과 실제 작업 책은 출력하거나 Git에 추가하지 마. API를 호출하기 전에 가상 책으로 확인할 수 있는 범위부터 검증해. 이번에 이어서 할 작업은 [여기에 작업을 적어 주세요].
