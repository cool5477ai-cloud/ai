# 진도개 하나 v0.2.0 Beta · Build 2026.06.22.3

로컬 모델과 작업공간을 연결하는 Windows·Linux용 개발 Agent입니다. v0.2.0 Beta의 핵심은 **작업장 안의 여러 작업 세션을 분리해 관리하는 구조**입니다.

> **개발 인수인계:** 소스를 이어서 수정하는 세션은 먼저 [`NEXT_SESSION_START_HERE.md`](NEXT_SESSION_START_HERE.md)를 읽고, [`docs/DEVELOPMENT_RULES.md`](docs/DEVELOPMENT_RULES.md)의 테스트 규칙을 따릅니다.

## Build 2026.06.22.3 누적 핵심

### Build 2026.06.22.3 읽기 전용 완료 계약

- `수정하지 마`, `변경하지 마`, `읽기만`을 편집 키워드보다 먼저 해석
- READ_ONLY 작업에는 읽기 Tool과 `finish_task`만 노출
- 파일 변경·실행·테스트 없이 요청한 정보 확인만으로 완료
- `.git`이 없는 일반 작업장에는 Git Tool을 숨기되 명시적 Git 작업은 유지
- 실제 Runtime·Tool source·MCP 사용 여부를 세션과 완료 보고에 기록
- Pi/MCP 설치 성공과 현재 Agent 세션 사용을 UI에서 분리 표시

상세 기준은 [읽기 전용 작업 계약](docs/READ_ONLY_TASK_CONTRACT.md)을 참고하세요.

### Build 2026.06.22.2 UI 시작 Hotfix

- 실제 실행되는 `LocalCodexUI.__init__`에 Pi/MCP 설치 상태를 레이아웃 생성 전에 초기화
- 클래스 내부에 중복 정의되어 아래쪽 생성자에 덮어쓰이던 이전 `__init__` 제거
- Pi·MCP 버튼 상태 갱신 중 `_pi_install_active` 또는 `_mcp_install_active`가 없어서 UI가 종료되는 오류 수정
- 유효 생성자가 정확히 하나이고 두 상태값이 `_build_layout()` 전에 초기화되는지 회귀 테스트 추가

### Build 2026.06.22.1

- Pi Runtime을 사용자가 설치·복구·Self-test할 수 있는 Models 화면 버튼
- Windows에서 Node.js 22.19.0 미만이면 winget으로 LTS 자동 준비
- Pi SDK를 `modules/pi-runtime`에만 설치하고 Worker 문법·SDK export 자동 검사
- MCP 서버 프로필 선택과 설치·연결 테스트·삭제·폴더 열기 버튼
- MCP 서버별 프로젝트 로컬 격리 설치와 Filesystem 작업장 경계
- 안전 Tool만 자동 허용하고 안전 Tool이 없으면 자동 활성화하지 않는 정책

자세한 설치 흐름은 [Pi Runtime·MCP 서버 원클릭 설치](docs/PI_MCP_ONE_CLICK_INSTALL.md)를 참고하세요.

### Build 2026.06.21.8

- MCP JSON-RPC 2.0 stdio initialize/list/call 생명주기
- MCP 서버 명시적 활성화·Tool allowlist·외부 경계 메타데이터
- 설명 뒤 단일 balanced JSON Tool 요청의 제한적 안전 복구
- 변경 전 mutation revision 0을 검증 필요 상태로 오인하던 Controller 수정
- Build .5~.8 혼합 구조의 누적 문서화와 회귀 테스트

### Build 2026.06.21.7

- 작업장 밖 백업 루트의 Checkpoint와 파일별 SHA-256 manifest
- Checkpoint 이후 추가·수정·삭제 Diff
- Payload 검증 후 원자적 복원과 선택적 추가 파일 제거
- Checkpoint 생성·목록·Diff·복원 Tool의 Gateway 연결
- 로컬·격리·원격 실행으로 확장 가능한 WorkspaceRuntime 인터페이스

### Build 2026.06.21.6

- Python AST와 Java/JavaScript/TypeScript/Kotlin 패턴 기반 Repository Map
- 원본 SHA-256·발생 횟수를 확인하는 결정적 Patch Engine
- 문서 생성과 소프트웨어 변경을 분리하는 Acceptance Contract
- SYNTAX/UNIT/INTEGRATION/RUNTIME/ACCEPTANCE 검증 등급
- 모델 문구가 아닌 Evidence로 생성하는 사실 기반 완료 보고서

### Build 2026.06.21.5

- Pi Coding Agent SDK용 선택적 Node 자식 프로세스 Bridge와 Python↔Node JSONL 프로토콜
- 외부 Runtime도 진도개 Tool Gateway를 통해서만 파일·명령 행동 수행
- 전체 JSON Schema 기반 Tool 인자 검증과 `parallel_tool_calls=false`
- 모델 Capability Probe와 Runtime 비교 인터페이스
- 기존 모델 보존 및 신규 Agent·코드 전문 후보 6종 `registered_unverified` 등록

### 모델 정책

- 기존 모델은 삭제하지 않고 호환성과 사용자 선택을 위해 유지한다.
- 기존 기본 모델: Qwen2.5-Coder 7B, Qwen2.5-Coder 14B, Qwen3-Coder 30B-A3B.
- 신규 후보는 실제 Tool·수정·검증·실행·Acceptance 인증 전까지 `registered_unverified`로 표시한다.

신규 후보:

- Gemma 4 31B IT
- Gemma 4 26B-A4B IT
- Gemma 4 12B IT
- Qwen3-Coder-Next
- Qwen3-Coder-480B-A35B-Instruct
- Devstral 2 123B Instruct 2512

모델의 등록 여부와 실행 가능 하드웨어를 분리하며, 모델 등급은 실제 Agent 완주 증거로 판정한다.


## 실행 구조

압축을 푼 `JINDOGAE_ONE_v0.2.0_BETA` 폴더 안에서 프로그램이 완결됩니다.

```text
JINDOGAE_ONE_v0.2.0_BETA/
├─ START_JINDOGAE_WINDOWS.bat
├─ START_JINDOGAE_LINUX.sh
├─ CREATE_DEBUG_REPORT_WINDOWS.bat
├─ CREATE_DEBUG_REPORT_LINUX.sh
├─ data/       설정·기억·작업장·작업 세션 등록
├─ models/     GGUF 모델
├─ runtime/    llama.cpp 실행 파일
├─ cache/      재생성 가능한 캐시
├─ debug/      최신 로그·세션·오류 ZIP
└─ jindogae_one/
```

실제 사용자 프로젝트는 외부 폴더를 작업장으로 등록할 수 있으며 프로젝트를 `data` 안으로 복사하지 않습니다.

## Windows 실행

```text
START_JINDOGAE_WINDOWS.bat
```

기본 Python 탐색 순서에는 기존 `local-codex` Conda 환경이 포함됩니다. 다른 Python을 사용하려면 `JINDOGAE_PYTHON` 환경변수에 전체 `python.exe` 경로를 지정합니다.

## Linux 실행

```bash
chmod +x START_JINDOGAE_LINUX.sh
./START_JINDOGAE_LINUX.sh
```

## 다중 작업 세션

작업장은 프로젝트 파일과 공통 정책을 공유하고, 작업 세션은 다음 상태를 독립적으로 보관합니다.

- 대화 기록과 현재 작업
- 작업 유형과 Agent 상태
- 적용 Skill과 허용·차단 Tool
- 변경 파일과 테스트 결과
- 실행 중 프로세스 PID
- Agent 실행 로그 세션 ID

UI에는 왼쪽 작업 세션 목록, 채팅 위 세션 탭, 오른쪽 현재 작업 상태 패널이 표시됩니다.

```text
작업장: breakout-game
├─ 게임 최초 개발      ✓ 완료
├─ 게임 실행 확인      ● 진행 중
└─ 충돌 판정 오류 수정 ! 실패
```

`실행해줘` 같은 짧은 지시는 현재 선택된 작업 세션의 대화와 현재 작업을 기준으로 처리합니다. 다른 세션의 문맥은 자동으로 섞이지 않습니다.

`응`, `yes`, `はい`, `好的` 같은 짧은 반응은 무조건 승인으로 처리하지 않습니다. 직전 대화가 확인 질문인지, 대상 선택인지, 단순 설명인지 먼저 판정합니다. `그거 해`, `do it`처럼 의미가 모호한 표현은 현재 세션 문맥을 넣어 모델이 의도를 구조화해 판단하고, 실제 실행 권한은 Controller가 다시 검사합니다.

상세 구조는 [다국어 짧은 대화·명령 제어 구조](docs/MULTILINGUAL_DIALOGUE_CONTROL.md)를 참고하세요.

이번 단계는 **여러 세션을 보관하되 한 번에 하나의 Agent 작업만 안전하게 실행**합니다. 여러 Agent의 완전 병렬 실행은 후속 단계입니다.

상세 구조는 [다중 작업 세션 아키텍처](docs/MULTI_SESSION_ARCHITECTURE.md)를 참고하세요.

## 핵심 범위와 모델 정책

기본 모델 목록에는 코드 특화·승인 모델만 표시합니다. 현재 기본 모델은 Qwen2.5-Coder 7B, Qwen2.5-Coder 14B, Qwen3-Coder 30B-A3B입니다. 일반 대화 모델과 Tool Router는 기본 목록에서 제외했습니다. 작업장 내부 파일 생성·수정·이동·삭제와 프로젝트 로컬 패키지 설치는 개발 모드에서 자동 허용하고, 작업장 밖과 OS 위험 명령만 제한합니다.

자세한 기준은 [핵심 범위](docs/CORE_SCOPE.md)를 참고하세요.

## 혁신형 로컬 Agent Loop

Build 2026.06.21.4는 “빌드·테스트 성공”과 “사용자 프로그램 실제 실행”을 엄격히 분리합니다. `java -version`, `javac`, `gradle test`, `mvn test`, `node --check` 같은 검증 명령은 더 이상 실행 완료 증거가 될 수 없습니다. 파일을 다시 수정하면 이전 실행 증거도 만료되어 새 코드로 재실행해야 합니다.

- 실제 프로그램 실행과 버전·컴파일·테스트·패키지 명령의 보수적 분류
- 변경 revision과 실행 revision을 연결한 신선도 검사
- `hello.py 파일을 만들어서 실행해` 같은 단일 파일 요청에도 실행 게이트 적용
- 환경 인벤토리 `refresh=true` 강제 새로고침
- Windows Python Launcher `py`와 TypeScript 실행 도구 `npx` 인벤토리 추가
- 기존 단계별 Tool 최소화, Qwen 한 턴 1 Action, Evidence Ledger 유지

상세 구조는 [Core Execution Runtime](docs/CORE_EXECUTION_RUNTIME.md)과 [Build 2026.06.21.4 세션 인수인계](docs/SESSION_HANDOFF_BUILD_20260621_4.md)를 참고하세요.

## 증거 기반 완료 판정과 개발환경 게이트

모델이 코드나 “완료했습니다”라는 문장을 출력한 것만으로 작업을 완료하지 않습니다. 파일 Tool 이벤트, 변경 파일, PID, 종료 코드, 빌드·테스트 출력 같은 실제 증거를 Controller가 확인합니다. 응답이 길이 제한으로 잘리거나 정책으로 차단되면 `COMPLETE`가 아닌 `INCOMPLETE` 또는 `BLOCKED`로 남습니다.

공식 완료 게이트는 Python, Node.js/TypeScript, Java/Maven, Java/Kotlin/Gradle에 집중합니다. 다른 환경 감지 코드는 확장 모드에 남겨 두되 기본 작업 경로에서는 사용하지 않습니다. 상세 기준은 [개발환경별 완료 게이트](docs/DEVELOPMENT_COMPLETION_GATES.md)를 참고하세요.

## 디버그 모드

v0.2.0 Beta는 기본적으로 디버그 모드입니다. 오류 분석에 필요한 최신 자료는 다음 위치에 모입니다.

```text
debug/latest/
├─ app.log
├─ ui.log
├─ agent.log
├─ model_server.log
├─ session.jsonl
├─ model_responses.jsonl
├─ tool_executions.jsonl
├─ artifacts.jsonl
├─ current_session.json
├─ system_info.json
├─ settings_sanitized.json
├─ core_settings_sanitized.json
├─ workspaces_sanitized.json
├─ task_sessions_sanitized.json
├─ workspace_state.json
├─ model_capabilities.json
└─ crash.txt / crash.json
```

Agent 화면의 **디버그 지원 → 오류 ZIP 만들기**를 누르면 다음 파일이 생성됩니다.

```text
debug/reports/JINDOGAE_DEBUG_YYYYMMDD_HHMMSSZ.zip
```

UI를 실행할 수 없으면 다음 실행기를 사용합니다.

```text
Windows: CREATE_DEBUG_REPORT_WINDOWS.bat
Linux:   ./CREATE_DEBUG_REPORT_LINUX.sh
```

공유용 ZIP은 API 키·토큰·비밀번호·이메일·사용자 홈 경로를 자동 마스킹합니다. 작업장의 실제 소스 파일은 포함하지 않으며, 최근 대화와 모델 응답은 오류 재현을 위해 포함됩니다.

## 현재 포함 기능

- 작업장 등록·전환·파일 트리
- 작업 세션 생성·전환·이름 변경·유형 변경·종료
- 세션별 대화·현재 작업·Agent 상태·Skill·Tool 정책 분리
- 다국어 짧은 대화 행위 판정과 정보 부족 `INPUT_REQUIRED` 재질문
- 세션별 변경 파일·테스트 결과·프로세스 PID 추적
- 세션 소유 프로세스 상태 확인과 일괄 중지
- 파일 수정 세션 잠금과 충돌 차단 기반
- v0.1.x 작업장 대화를 기본 세션으로 안전하게 복사하는 호환 마이그레이션
- 비정상 종료 후 RUNNING 상태와 오래된 PID 복구
- 로컬 모델·llama.cpp 서버 관리
- Agent Tool Call 실행
- 모델별 Native·Qwen XML·텍스트·코드 블록 Tool 어댑터
- Tool 필수 작업 분류와 실제 파일·PID·종료 코드 기반 거짓 완료 차단
- 파일 생성·수정·실행과 실제 저장 검증
- `BLOCKED`, `PARTIAL`, `INCOMPLETE`, `INPUT_REQUIRED` 작업 결과 분리
- GUI·게임·서버 장기 실행의 PID 관리와 중지
- 작업장 전체 정리 미리보기·명시 승인·복구 가능한 백업
- 생성·수정·삭제 파일 기록과 되돌리기
- 테스트 종료 코드 기반 성공·실패 판정
- 테스트 실패 후 수정·재검증 강제
- Python, Node.js/TypeScript, Java/Maven·Gradle 핵심 개발환경 완료 게이트
- 한국어·영어·중국어 간체·스페인어 UI 기반
- Ko-fi 상시 후원 카드
- 단일 폴더 데이터 구조와 통합 오류 보고 ZIP

## 모델 상태 구분

모델 화면은 다음 상태를 따로 표시합니다.

```text
GGUF 검색·다운로드 폴더
선택 모델
선택 모델 GGUF 경로
현재 실행 모델
llama.cpp 설치 상태·경로·버전
```

A 모델 서버가 실행 중일 때 B 모델을 선택하거나 다운로드해도 실제 실행 모델 표시는 A로 유지됩니다. B를 적용하려면 **선택 모델로 다시 시작**을 눌러야 합니다. 관리 서버 상태는 `runtime/server_state.json`에 기록됩니다.

## Agent Skills

상단의 **스킬** 탭에서 `SKILL.md` 기반 Agent Skill을 등록하고 검사할 수 있습니다. 스킬은 전역으로 설치되고 작업장별로 허용되며, 실제 선택 결과는 작업 세션 상태와 Agent 로그에 기록됩니다.

- 등록 시 이름·설명·Tool 정책·스크립트·라이선스·위험 명령 검사
- 현재 작업장 활성화·비활성화
- 요청 설명과 트리거에 따른 자동 선택
- 다음 Agent 실행에 한 번만 강제 적용
- 상태별 Tool allowlist와 Controller 권한 우선
- 선택 이유와 최종 Tool 목록 기록

상세 형식과 보안 정책은 [Agent Skills](docs/AGENT_SKILLS.md)를 참고하세요.

## 아직 베타인 이유

Windows 보안 제품별 평판, 다양한 GPU·CPU 조합, 실제 장시간 작업, 모델별 Tool Call 변형을 계속 검증해야 합니다. 다중 세션은 현재 안전한 순차 실행 단계이며 병렬 Agent 실행과 분산 파일 잠금은 아직 포함되지 않았습니다. `v1.0.0` 표기는 설치·저장·실행·업데이트가 반복 환경에서 안정된 뒤에만 사용합니다.

- [Build 2026.06.21.4 세션 인수인계](docs/SESSION_HANDOFF_BUILD_20260621_4.md)
- [Build 2026.06.21.3 세션 인수인계](docs/SESSION_HANDOFF_BUILD_20260621_3.md)
- [Build 2026.06.21.2 세션 인수인계](docs/SESSION_HANDOFF_BUILD_20260621_2.md)
- [개발환경별 완료 게이트](docs/DEVELOPMENT_COMPLETION_GATES.md)
- [다중 작업 세션 아키텍처](docs/MULTI_SESSION_ARCHITECTURE.md)
- [v0.2.0 변경사항](docs/RELEASE_NOTES_V0.2.0_BETA.md)
- [릴리스 검증](docs/RELEASE_VALIDATION_V0.2.0_BETA.md)
- [현재 개발 상태](docs/CURRENT_STATE.md)
- [알려진 한계](docs/KNOWN_LIMITATIONS.md)
- [Windows 실행 안내](docs/INSTALL_WINDOWS.md)
- [Linux 실행 안내](docs/INSTALL_LINUX.md)

## 소개와 라이선스

상단 오른쪽의 **소개** 탭에서 프로그램 소개, 버전 정책, 사용법, 라이선스, 제3자 고지와 감사 내용을 확인할 수 있습니다.

```text
LICENSE.txt
JINDOGAE_EULA.md
THIRD_PARTY_NOTICES.md
MODEL_LICENSE_NOTICE.md
PRIVACY.md
ACKNOWLEDGEMENTS.md
licenses/
```

Jindogae One 본체는 독점 라이선스이며 외부 오픈소스 구성요소와 AI 모델은 각각의 원본 라이선스를 따릅니다.

- [프로그램 소개와 사용법](docs/INTRODUCTION_AND_GUIDE.md)
- [확정 개발 결정사항](docs/DEVELOPMENT_DECISIONS_20260619.md)
- [제3자 고지](THIRD_PARTY_NOTICES.md)
- [모델 라이선스 안내](MODEL_LICENSE_NOTICE.md)
