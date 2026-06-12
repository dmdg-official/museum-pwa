# Museum PWA (뮤지엄 PWA)

## 프로젝트 소개
이 프로젝트는 박물관(Museum) 전시 및 안내를 위한 Progressive 실시간 Web App(PWA) 클라이언트입니다. 웹 기술(HTML, JS, CSS)을 기반으로 작성되었으며, 모바일 환경에서 앱처럼 동작하도록 `manifest.json`과 서비스 워커(Service Worker)가 구성되어 있습니다.

## 주요 구성 요소
- `index.html`, `new_index.html`: 메인 애플리케이션 진입점 및 UI
- `manifest.json`: PWA 앱 설치 및 네이티브 앱 메타데이터 설정 파일
- `public/`: 정적 애셋(이미지, 아이콘 등) 디렉토리

## 시작하기
별도의 빌드 과정 없이 정적 파일 호스팅을 통해 바로 실행할 수 있습니다.

### 로컬 테스트 방법
VS Code의 Live Server 확장 프로그램 등을 사용하여 `index.html`을 실행하세요.

## PWA 설치
모바일 브라우저(Chrome, Safari 등)에서 이 웹앱에 접속한 후, '홈 화면에 추가' 기능을 통해 네이티브 앱처럼 설치 및 사용할 수 있습니다.
