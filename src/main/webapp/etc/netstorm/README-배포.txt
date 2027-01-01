NetStorm 11.01 웹 판 (축소 배포본)

이 폴더를 정적 웹 서버의 문서 루트로 삼고 index.html을 엽니다. 파일을 직접 더블클릭(file://)하면 자료를 읽지 못합니다.
예: 이 폴더에서  python -m http.server 9803  또는  npx http-server -p 9803  을 실행하고 http://localhost:9803/ 을 엽니다.
저장과 설정은 브라우저의 localStorage에 남습니다.
https:// 또는 localhost로 열면 앱으로 설치할 수 있고, 한 번 연 뒤에는 네트워크 없이도 실행됩니다. dist/homepage.js 말고 다른 파일은 고치지 마십시오.

Serve this folder with any static web server and open index.html (file:// does not work).