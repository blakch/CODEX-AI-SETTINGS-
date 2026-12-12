# Codex 설정 템플릿

Windows 원본을 복제한 백업이 아니라, 새로 작성한 공개용 기준 설정입니다.

- `AGENTS.md`: 한국어 응답, 기술 근거와 단위 기록, 원본 보호, 검증 보고 지침
- `config.toml`: 작업공간 쓰기와 필요 시 승인 요청을 사용하는 기본 설정
- `.gitignore`: 흔한 인증·세션 파일의 실수로 인한 커밋 방지

## 적용

Windows의 기본 Codex 폴더는 `%USERPROFILE%\.codex`입니다. `CODEX_HOME`을 지정했다면 해당 폴더를 사용하세요. 현재 파일을 먼저 백업하고, 필요한 항목만 병합하세요. `config.toml` 전체를 덮어쓰면 이미 설정한 모델이나 MCP 연결이 빠질 수 있습니다. 적용 후 새 Codex 세션에서 확인하세요.

공개 저장소에는 인증 정보, 로컬 경로 및 회사 데이터를 넣지 마세요. `.gitignore`는 추적 중인 파일이나 커밋 이력에 이미 올라간 값을 보호하지 않습니다.

공식 문서: [설정 참조](https://learn.chatgpt.com/docs/config-file/config-reference) · [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
