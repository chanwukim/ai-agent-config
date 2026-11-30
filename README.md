# ai-agent-config

AI 코딩 에이전트(Claude Code, Codex 등)가 따르는 작업 지침의 원본 저장소입니다. 워크스페이스 루트에 이 구조를 그대로 두고 사용합니다.

## 구조

```text
AGENTS.md            지침 색인 (Codex 등이 읽음)
CLAUDE.md            Claude Code용 진입점, AGENTS.md를 가져옴
docs/
├── agent/           에이전트가 지켜야 할 지침
├── tasks/           작업 보드와 상태 폴더 (backlog, in-progress, pending, done)
└── history/         세션 기록 (YYYY-MM 월 폴더)
projects/            개별 프로젝트 (각자 git 저장소, 이 저장소에서는 추적하지 않음)
.agents/             공용 스킬
.claude/             Claude Code 프로젝트 설정
```

## 지침 수정

- 지침 본문은 `docs/agent/`에 두고, `AGENTS.md`에는 링크만 추가합니다.
- 새 지침 문서를 추가하면 `AGENTS.md` 색인에 링크를 추가합니다.
