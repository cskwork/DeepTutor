# 2026-06-10 — 한국어 전체 현지화 (feat/korean-full)

## 목표
UI와 LLM 응답이 모두 한국어인 DeepTutor를, 업스트림(HKUDS/DeepTutor) 패치를 쉽게 받아올 수 있는 모듈식 구조로 구축.

## 결정과 이유

### 1. 브랜치 전략: main 위에 cherry-pick
기존 `feat/korean-translation`(main보다 261커밋 뒤)을 rebase하는 대신, 최신 main에서
`feat/korean-full`을 만들고 ko 커밋(eb38b035)을 cherry-pick.
업스트림이 그 사이 i18n 구조를 리팩토링(스토리지 헬퍼를 `app-shell-storage.ts`로 분리,
zh 로케일을 `ensureLanguage` 동적 import로 lazy-load)했기 때문에, 충돌 해결은
HEAD 구조를 기준으로 ko를 새로 끼워 넣는 방식으로 진행.

### 2. 프롬프트: 전체 복제 대신 부분 오버레이 병합 (핵심 설계)
`PromptManager.OVERLAY_LANGUAGES = {"ko"}` 도입. ko 프롬프트 YAML은 UI에 노출되는
키(labels/notices/status/trace)만 담은 **부분 번역**이며, en 베이스 파일 위에
deep-merge된다. LLM 프로토콜 프롬프트는 en 원본을 그대로 쓰고, 응답 언어는
`append_language_directive`(이미 ko 라벨 보유)가 강제한다.
→ 업스트림이 프롬프트를 수정/추가해도 ko 파일은 재번역 없이 그대로 동작.
en/zh 로딩 경로는 기존 코드 그대로 유지(동작 변화 없음).

### 3. 언어 코드 보존: 이진(zh|en) 강제 변환 제거
ko가 zh 또는 en으로 뭉개지는 지점을 모두 수정:
- `parse_language` (services/config/loader.py): ko/korean/kr → "ko" (이전엔 zh로 추락 → 중국어 응답 버그)
- `PromptManager.LANGUAGE_FALLBACKS["ko"] = ["ko","en","zh","cn"]`
- `AgenticChatPipeline.__init__`, notebook summarize/analysis agent: ko 보존 + 언어 지시문 추가
- `auto/prompts.py pick_language` + `_localized_system_prompt`: ko면 en 템플릿 + 한국어 지시문
- chat 라우터 언어 게이트, 세션 제목 생성(ko 프롬프트), answer-now 스킵 공지(ko 문자열)

### 4. 웹 로케일: 1,223키 일괄 번역
en/app.json이 2,076키로 성장해 ko에 1,223키 누락. 6개 병렬 번역 에이전트로 분할 처리
(스타일 가이드: 합니다체/명사형 라벨/{{placeholder}} 보존, 기존 ko 톤 일치).
zh를 번역 공격성 기준으로 사용해 cowardly non-translation 1건(RAG) 수정.
`i18n_parity.mjs`를 en↔(zh,ko) 범용 검사로 확장 — 향후 패치 시 누락 자동 감지.

### 5. 기본 언어 ko는 별도 커밋
업스트림 PR 시 드롭할 수 있도록 `chore: default UI language to Korean (fork-only)`로 분리.

## 검증
- `node web/scripts/i18n_parity.mjs` → OK (2,076키 × zh/ko)
- `npx tsc --noEmit` → 신규 오류 0 (.next 스테일 validator 오류는 기존 것)
- `.venv/bin/python -m py_compile` 변경 파일 전체 통과
- PromptManager 통합 테스트: ko 오버레이 병합(한국어 라벨 + en 프로토콜 키 공존),
  en/zh 동작 불변, `parse_language("ko") == "ko"`, 지시문 "한국어" 확인
- 플레이스홀더 검증: en↔ko {{...}} 불일치 0건

## 업스트림 패치 통합 절차 (요약)
1. `git fetch origin && git merge origin/main` (또는 rebase)
2. `node web/scripts/i18n_parity.mjs` → ko 누락 키 목록 출력됨 → 해당 키만 번역
3. 프롬프트 YAML 충돌은 en 파일에만 발생 (ko는 부분 오버레이라 충돌 면적 최소)
4. 새 capability/pipeline이 생기면 labels/notices/status 섹션만 ko로 추가
