# AI Video Studio

[최신 설치 파일과 변경 내용](https://github.com/Lasong92/ai-video-studio-releases/releases/latest)

Windows 64비트에서는 이름이 **Windows-x64-Setup.exe**로 끝나는 설치 파일을 사용하세요. Apple Silicon Mac에서는 **Mac-arm64.zip**을 풀어 응용 프로그램 폴더로 옮기세요. OS 배포용 인증서와 Mac 공증은 적용되지 않았습니다. 다운로드 경로와 SHA256SUMS.txt를 확인해 주세요.

0.3.1 이하 사용자는 앱을 완전히 종료한 뒤 새 설치본을 한 번 설치하세요. 보관함은 지우지 마세요. 이후에는 GitHub 로그인 없이 새 버전을 확인합니다. 프로젝트를 저장하고 홈으로 이동한 뒤 업데이트를 선택하세요. 설치 전에 앱이 업데이트 서명과 파일 해시를 검증합니다.

이 저장소는 설치본과 업데이트 배포용입니다. studio-로 시작하는 파일은 자동 업데이트용이므로 직접 설치할 필요가 없습니다. 프로젝트, 영상, 로그인 정보를 게시하지 마세요.

### 구독으로 편집하기

환경 설정에서 ChatGPT, Claude, Gemini를 선택하세요. 계정과 자격 증명은 각 공식 도구에서 관리합니다. AI 사용 전에 회사의 외부 전송 기준, 본인의 구독과 한도를 확인하세요.

- ChatGPT는 앱에서 로그인하고 지원 모델을 고릅니다.
- Claude와 Gemini는 공식 도구(Claude Code 또는 Antigravity CLI)에서 로그인하고 본인이 사용할 모델을 확인합니다. 설치 후 앱을 다시 열어 주세요. 요청을 작성한 뒤 **연결**을 누르고 공식 도구에 안내문을 붙여 넣어 전송하세요. request.txt만 읽고 result.json을 저장하도록 승인하면 스튜디오에서 수정안을 검토할 수 있습니다. 다른 명령 실행은 필요 없습니다.
- 웹을 사용하면 **요청 복사 · 웹 열기**를 선택해 요청을 붙여 넣고, 답변의 JSON을 스튜디오에 붙여 넣습니다. 대본과 장면 번호를 바탕으로 자막 수정, 문장·장면 삭제와 양 끝 조절을 지원합니다.
- 다운로드한 파일 중 **FFmpeg-sources.zip**은 별도 실행 도구의 소스입니다. FFmpeg 9.1, x264, dav1d의 소스와 빌드 정보가 들어 있습니다. Windows에는 [Gyan 배포본](https://github.com/GyanD/codexffmpeg/releases/tag/9.1)을 사용합니다. 추가 라이선스와 출처는 설치본의 licenses 폴더를 참고하세요.
