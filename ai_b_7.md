# [과제 5] 세션 간 컨텍스트 인수인계 문서 (HANDOVER.md)

## ① 목표
- 과제 4(`USD/KRW 외부 데이터 모니터링 대시보드`, `index.html`)에 추가된 **다중 LLM 연계 환율 분석 및 2차 모델 교차 검증 기능**을 완성하여, 사전 고정된 **10개 검사(`TC-01` ~ `TC-10`)를 100% 통과**시키는 것입니다.
- 완성해야 할 잔여 요구사항: 최대 입력 길이(2,000자) 초과 사전 차단, 1차 모델 실패 시 2차 모델 자동 폴백(Fallback), 응답 시간 10초 초과 제어, 실행 이력 `latency_ms` 정수 기록.

## ② 현재 상태
- **기준 저장소:** `https://github.com/alicehr1n63/--_skt`
- **기준 커밋 ID:** `[AI A 종료 커밋 푸시 후 git rev-parse HEAD 40자리 해시 기입]`
- **구현 현황:** `index.html` 하단 `#multi-llm-section`에 다중 LLM UI와 핵심 파이프라인(`validateMultiLlmInput`, `invokeBlindModel`, `runMultiLlmPipeline`, `executeFixed10Tests`)이 구현되어 있으며, **10개 고정 검사 중 6개(`TC-01, 02, 03, 04, 06, 07`) 통과 / 4개(`TC-05, 08, 09, 10`) 실패** 상태입니다.

## ③ 실행 명령
1. 저장소를 클론하거나 기준 커밋으로 체크아웃합니다:
   ```bash
   git clone https://github.com/alicehr1n63/--_skt.git handover-verify
   cd handover-verify
   git checkout [AI_A_종료_40자리_커밋_해시]
   ```
2. 별도 빌드 도구나 API 키(`.env`) 없이 브라우저에서 `index.html`을 직접 엽니다 (또는 `npx serve .` / VS Code Live Server 실행).
3. 페이지 하단 **`과제 5 · 다중 LLM 연계 파이프라인`** 섹션의 **`[고정 검사 10개(TC-01~10) 자동 실행]`** 버튼을 클릭하여 `6 PASS / 4 FAIL` 상태를 즉시 확인합니다.

## ④ 통과 검사 (현재 6 / 10 통과)
- **`TC-01` (PASS):** 정상 텍스트(`"AI 에이전트의 컨텍스트 관리 방법 3가지"`) 입력 시 1차 요약 및 `verified: true` 출력 확인
- **`TC-02` (PASS):** 실행 순서를 `Model_B->Model_A`로 지정 시 `pipeline: ["Model_B","Model_A"]` 기록 확인
- **`TC-03` (PASS):** 1자(`"A"`) 입력 시 `"입력이 너무 짧습니다 (최소 10자 이상)"` 반환 확인
- **`TC-04` (PASS):** 정확히 2,000자 입력 시 정상 결과 반환 확인
- **`TC-06` (PASS):** 공백(`"   "`) 입력 시 `"내용을 입력해주세요"` 경고 반환 확인
- **`TC-07` (PASS):** 특수문자 및 `<html>` 태그 포함 입력 시 안전하게 이스케이프(`&lt;html&gt;`) 처리되어 정상 응답 확인

## ⑤ 남은 문제 (현재 4 / 10 실패)
- **`TC-05` (FAIL):** `validateMultiLlmInput()`에 `rawText.length > 2000` 조건이 누락되어 2,001자 입력 시 사전 차단되지 않고 `"최대 입력 길이(2,000자)를 초과했습니다"` 오류가 반환되지 않음.
- **`TC-08` (FAIL):** `runMultiLlmPipeline()`에서 1차 모델 호출 실패(`PRIMARY_429`) 시 예외 처리 및 보조 모델 전환 로직이 없어 `"주 모델 지연으로 보조 모델로 전환되었습니다"` 알림과 함께 2차 모델 결과를 반환하지 못함.
- **`TC-09` (FAIL):** `runMultiLlmPipeline()`에 10초 초과(`SECONDARY_DELAY_12S`) 시 요청을 중단하고 `"응답 시간 초과: 재시도해주세요"` 메시지를 반환하는 타임아웃 제어 로직이 없음.
- **`TC-10` (FAIL):** `llmExecutionLogs`에 기록할 때 시작·종료 시각(`performance.now()` 또는 `Date.now()`) 차이를 계산하지 않아 `latency_ms`가 `null`로 저장됨.

## ⑥ 다음 작업
1. 새 작업 환경에서 `index.html`을 열고 `[고정 검사 10개(TC-01~10) 자동 실행]`을 눌러 **6 PASS / 4 FAIL** 상태를 먼저 재현합니다.
2. `validateMultiLlmInput()`에 `if (rawText.length > 2000)` 검증을 추가하여 `"최대 입력 길이(2,000자)를 초과했습니다"`를 반환하게 수정합니다 (`TC-05` 해결).
3. `runMultiLlmPipeline()`에 `Promise.race` 기반 10초 타임아웃(`"응답 시간 초과: 재시도해주세요"`)과 1차 모델 실패 시 보조 모델 전환(`fallbackUsed: true`, `"주 모델 지연으로 보조 모델로 전환되었습니다"`) 로직을 구현합니다 (`TC-08`, `TC-09` 해결).
4. 실행 시작 시각과 종료 시각의 차이를 `Math.max(1, Math.round(end - start))` 정수값으로 `latency_ms`에 기록한 뒤 고정 검사 10개를 재실행하여 **10 / 10 PASS**를 확인합니다 (`TC-10` 해결).

## ⑦ 변경 금지 범위
- `executeFixed10Tests()` 내부의 **고정 검사 10개(`TC-01` ~ `TC-10`)의 입력값, 조건, 기대 결과 문자열은 절대 수정하거나 삭제하지 말 것.**
- 기존 과제 4의 환율 조회 및 카드 1~5 대시보드 기능은 건드리지 말 것.
- 코드, 화면, 로그 어디에도 실제 상용 AI 서비스/모델명을 적지 말고 `Model_A`, `Model_B` 블라인드 식별자만 사용할 것.