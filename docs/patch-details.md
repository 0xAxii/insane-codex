# 패치 상세 문서

`insane-codex` 0.177.0 패치의 범위와 검증 내용을 정리합니다.

## 1. 기준 소스

| 항목 | 값 |
| --- | --- |
| 원본 저장소 | `openai/codex` |
| 태그 | `rust-v0.177.0` |
| 커밋 | `bc9a4ef2a0554de1e1f8f31733098cf4879efcab` |
| 패치 파일 | `patches/no-client-guardrails.patch` |

패치는 깨끗한 공식 태그에 적용하도록 작성했습니다. Guardian·Daybreak 실행 경로,
사이버 모델의 권한 강제 변경, 콘텐츠 필터 후속 지침과 배포본의 기본 권한
모드, 대화형 세션의 기본 app-server 선택만 수정합니다. 서버나 모델 자체의 정책을
변경하지는 않습니다.

## 2. 동작 변화

### Guardian 승인

패치 적용본의 Guardian 판단 함수는 호출 형식을 유지하지만 항상 결과 없음(`None`)을
반환합니다. 따라서 Guardian이 승인을 대신 결정하지 않으며, 승인이 필요한 작업은 원본
Codex의 승인 정책과 사용자 승인 절차가 처리합니다.

```text
추가 권한이 필요한 도구 호출
        │
        v
Guardian 자동 판단 없음
        │
        v
원본 사용자 승인 절차
```

다음 Guardian 연결도 비활성화합니다.

- 모델별 자동 검토 요구
- Guardian v2·v3 app-server 확장 기능과 v3 그림자 검토
- Guardian 음성 전사 기능과 v3 피드백 보드 연결
- 네이티브 도구의 실행 전 검토
- 서버 Guardian 평가를 도구 실행 컨텍스트에 연결하는 처리
- Guardian 거절 재검토와 응답 재샘플링
- `thread/guardianReview` 직접 검토 요청
- 자동 검토와 `node_repl` 강제 검토 메타데이터 전송
- Guardian v3 기능, 중첩 승인 컨텍스트와 증거 보드 정리 경로
- Guardian이 하위 에이전트에 재시도 금지 지침을 남기는 경로

`thread/guardianReview` 프로토콜 타입은 호환성을 위해 유지하지만, 요청하면 이
빌드에서는 사용할 수 없다는 오류를 반환합니다.

### Daybreak

`CyberAccessProgram::for_provider`와 `for_auth`는 접근 프로그램을 만들지 않습니다.
따라서 ChatGPT 로그인, API 키와 0.177.0의 헤더 인증 모두 API 요청에 Daybreak
프로그램을 전달하지 않습니다. 호스트가 스레드에 필수 프로그램을 첨부하는 경로와
부모 선택을 네이티브 헬퍼에 전달하는 경로도 결과를 만들지 않습니다.
대화형 턴의 Daybreak 사전 검사는 접근 프로그램을 선택하거나 사이드 채팅을 막지 않습니다.

TUI의 안전 차단 후속 처리에서는 “Enable Daybreak” 항목과 “Apply for Daybreak”
제안을 제거합니다. 차단 이유,
안전한 재작성 후보, 대화 분기와 재제출 기능은 원본대로 유지합니다.

### 기본 YOLO와 권한 보존

대화형 TUI와 `codex exec` 모두 권한 모드를 명시하지 않으면 `--yolo`와 같은
구성을 적용합니다. 다음 명시적 선택이 있으면 기본 YOLO를 적용하지 않습니다.

- `--sandbox`
- `--approve-for-me`
- `--ask-for-approval`
- `--yolo`

사이버 모델을 선택할 때 클라이언트가 기존 세션의 권한 프로필, 승인 정책과
검토자를 `workspace-write + on-request + auto_review`로 강제 변경하던 코드는 제거합니다.
실행 중 `/permissions`로 변경하는 원본 경로는 그대로 남습니다.

### 기본 내장 app-server

대화형 TUI, `resume`, `fork`와 `agents`는 명시적인 원격 서버가 없으면 공유 데몬을
검색하지 않고 패치 바이너리 내부의 app-server를 사용합니다. CLI만 갱신되고 실행 중인
관리형 데몬은 구버전으로 남는 경우에도 세션 처리 버전과 패치 범위를 일치시킵니다.
`--remote`를 명시한 실행과 app-server 데몬 관리 명령은 원본 동작을 유지합니다.

### 프롬프트 경로

기존 검토에서 0.172.0의 번들 모델 기본 지침, 당시 로컬 모델 캐시의 Astra·Sol 지침,
`codex-rs/prompts`와 런타임 컨텍스트 조각을 전체 내용 기준으로 확인했습니다.
모델 기본 지침에서 사이버보안 작업 자체를 금지하는 별도 문구는 확인되지
않았습니다. 위험 평가와 거절 문구는 Guardian 검토 프롬프트에 집중돼 있으며,
이 패치에서는 그 실행 경로를 비활성화합니다.

서버가 콘텐츠 필터 오류를 반환한 뒤 클라이언트가 세션에 추가하던
`content_filter_guidance`는 더 이상 기록하지 않습니다. 서버의 필터 자체나 응답은
수정하지 않습니다.

## 3. 파일별 변경 사항

### 기능 설정

`codex-rs/features/src/lib.rs`에서 다음 기능은 `Removed` 상태이며
`Features::enabled()`가 항상 `false`를 반환합니다.

- `GuardianApproval`, `GuardianIncludeAdditionalContext`, `GuardianRecordedItems`
- `GuardianThreadContext`, `GuardianReuseParentCompaction`, `GuardianRootHandoffContext`
- `GuardianAudioTranscription`, `GuardianNativeMultiAgentHistory`, `GuardianNativeActionFraming`,
  `GuardianNestedApprovalContext`
- `GuardianEnhancedNodeReplTranscripts`
- `GuardianNodeReplTranscriptImages`, `GuardianTrustOrchestratorConnectors`
- `GuardianConversationHistoryTools`, `GuardianDenialReconsideration`
- `GuardianV2`, `GuardianV2DecisionsComparison`, `GuardianV3`, `GuardianV3Shadow`, `GuardianExt`
- `CliDaybreak`, `ApiKeyCyberAccessPrograms`, `DaybreakProgramPropagation`

설정 파일이나 기능 오버라이드에서 위 기능을 켜도 활성화되지 않는 테스트를 추가했습니다.

### Guardian 실행 경로

- `codex-rs/config/src/config_requirements.rs`: 모델별 자동 검토 요구를 끕니다.
- `codex-rs/app-server/Cargo.toml`: Guardian v2를 제품 빌드 의존성에서 제거하고,
  Guardian v3는 테스트 전용 의존성으로만 남깁니다.
- `codex-rs/app-server/src/extensions.rs`: Guardian v2·v3 확장 기능을 등록하지 않습니다.
- `codex-rs/app-server/src/request_processors/feedback_processor.rs`: Guardian v3 보드 첨부를
  시도하지 않습니다.
- `codex-rs/app-server/src/message_processor.rs`: Guardian v3 증거 보드 정리 코드를
  제품 런타임에 연결하지 않습니다.
- `codex-rs/app-server/src/request_processors/turn_processor.rs`:
  `thread/guardianReview` 실행을 거부합니다.
- `codex-rs/core/src/guardian/decision.rs`: Guardian 판단 결과를 만들지 않습니다.
- `codex-rs/core/src/guardian/response_resampling.rs`: 거절 재검토와 재샘플링을 시작하지 않습니다.
- `codex-rs/core/src/session/turn.rs`: 스트림의 Guardian 평가를 도구 실행에 연결하지 않습니다.
- `codex-rs/core/src/tools/registry.rs`: 네이티브 도구 실행 전 Guardian 검토를 호출하지 않습니다.
- `codex-rs/core/src/tools/mod.rs`: 기존 검토 모듈은 테스트 호환성을 위해 테스트 빌드에만 노출합니다.
- `codex-rs/core/src/turn_metadata.rs`: 자동 검토 요구 메타데이터를 전송하지 않습니다.
- `codex-rs/codex-mcp/src/elicitation.rs`: Guardian 판단이 없으면 강제 거절하지 않고
  원본 MCP 권한 및 사용자 승인 경로를 따릅니다.
- `codex-rs/core/src/session_prefix.rs`: Guardian의 재시도 금지 후속 지침을 일반
  하위 에이전트 오류 지침으로 바꿉니다.

### Daybreak 실행 경로

- `codex-rs/core/src/cyber_access_program.rs`: 일반·헤더 인증과 호스트 필수 경로에서
  접근 프로그램을 선택하거나 전달하지 않습니다.
- `codex-rs/core/src/session/session.rs`: 호스트가 스레드에 첨부한 필수 접근 프로그램을
  모델 클라이언트의 검증 상태로 전달하지 않습니다.
- 네이티브 헬퍼의 Daybreak 선택 전파는 `DaybreakProgramPropagation` 기능을 항상
  비활성화해 시작되지 않도록 합니다.
- `codex-rs/tui/src/chatwidget/safety_recourse.rs`: Daybreak 활성화 제안만 제거합니다.
- `codex-rs/tui/src/history_cell/notices.rs`: Daybreak 신청 제안을 제거하고 차단 설명을 남깁니다.
- `codex-rs/tui/src/app/daybreak.rs`: 대화형 턴에서 Daybreak 프로그램을 선택하지 않습니다.

### 기본 권한과 프롬프트 후속 처리

- `codex-rs/utils/cli/src/shared_options.rs`: 권한 모드가 명시되지 않으면 YOLO를 기본으로 선택합니다.
- `codex-rs/tui/src/startup_orchestration.rs`, `codex-rs/exec/src/lib.rs`: TUI와 exec 시작 경로에
  같은 기본값을 적용합니다.
- `codex-rs/tui/src/startup_orchestration.rs`: 명시적인 원격 서버가 없는 대화형 세션은
  패치 바이너리의 내장 app-server를 기본으로 사용합니다.
- `codex-rs/tui/src/app/thread_settings.rs`: 모델 선택은 권한·승인 설정을 덮어쓰지 않습니다.
- `codex-rs/core/src/responses_retry.rs`: 콘텐츠 필터 오류 후속 지침을 대화에 추가하지 않습니다.

## 4. 수정하지 않는 영역

0.167 패치에서 발생했던 권한 갱신 회귀를 피하기 위해 다음 코드는 건드리지 않습니다.

- `permission_profile`, `active_permission_profile`, `profile_workspace_roots`
- `sandbox_policy`, `approval_policy`, `approvals_reviewer`
- 세션 설정 적용과 실행 중 `/permissions` 갱신
- `sandbox_workspace_write.network_access`
- 관리형 네트워크의 `review_domains`
- 안전 차단 설명, 재작성, 대화 분기와 재제출
- 캐시, MCP, 스킬, 플러그인과 그 밖의 0.177.0 기능

0.175.0부터 계정에 업로드된 스킬의 참조 목록을 Plugin Service에서 읽는
`core-plugins/src/remote/account_skills.rs`가 추가됐습니다. 이 파일과 스킬·플러그인
설치 경로는 패치하지 않습니다. CLI 소스에는 스킬 ZIP을 직접 업로드하는 명령이
없으므로, 데스크톱 앱의 업로드 화면 문제까지 이 패치의 검증 결과로 간주하지 않습니다.

이 패치는 클라이언트 소스만 수정합니다. 서버나 모델의 정책을 변경한다고 표현하지 않습니다.

## 5. 검증

로컬에서는 Rust 1.99.0으로 다음 검증을 수행하고, 릴리스 CI에서는 Rust 1.99.1로
여섯 대상 바이너리를 빌드합니다.

```bash
git apply --check patches/no-client-guardrails.patch
cargo fmt --all --check
cargo check --locked --bin codex
cargo test --locked --no-run -p codex-app-server -p codex-tui \
  -p codex-core-plugins -p codex-features
cargo test --locked --no-run -p codex-mcp -p codex-config
```

추가로 다음 동작을 테스트했습니다.

- Guardian과 Daybreak 기능을 설정으로 켜도 비활성 상태인지 확인
- 계정 스킬 목록을 여러 페이지에서 읽는 원본 테스트가 통과하는지 확인
- Daybreak 차단 안내에 활성화·신청 제안이 남지 않는지 확인

## 6. 빌드와 설치

```bash
./scripts/build.sh rust-v0.177.0
```

빌드 스크립트는 임시 디렉터리에 공식 태그를 복제하고 패치 적용을 확인한 뒤
공식 패키지 빌더로 CLI, Code Mode 호스트와 실행 서버를 묶습니다. 로컬 설치는 바이너리의
`--version`을 먼저 확인한 다음 버전별 디렉터리에 두고 공용 심볼릭 링크를 교체합니다.

공개 배포는 macOS, Linux와 Windows의 x86_64·ARM64 여섯 빌드가 모두 성공한 뒤에만
완료로 간주합니다. 실행 바이너리는 Git 저장소가 아니라 GitHub Releases 자산으로만
배포합니다.
Linux x86_64·ARM64는 Ubuntu 22.04에서 빌드하고 ELF 버전 정보를 검사하여 요구하는
glibc 버전이 2.35를 넘지 않는지 확인합니다.
