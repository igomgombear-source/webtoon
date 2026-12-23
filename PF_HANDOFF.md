# PF_HANDOFF — 《마지막 접속》 제작 총괄 인수인계
기준일: 2026-11-29 | 관리 브랜치: pf-handoff
이 문서는 공개 저장소용 운영 인수인계이며 미공개 줄거리·개인정보·원본 사진은 기록하지 않는다.

## 1. 승계 및 운영 규칙
- 새 총괄 세션은 이 문서와 최신 원격 브랜치·커밋·작업 문서부터 확인. 실제 최신 기록 우선, 미확인 상태 추측 금지.
- 기존 총괄과 예비 총괄의 동시 작업 배정 금지. 사용자 업무 승계 지시 후 활성 총괄 전환.
- GitHub 중심 작업 지시·승인 장부·결과물·QA·다음 작업 관리. 파일 첨부와 프롬프트 복사 최소화.
- 매 작업 종료 후 이 문서의 상태와 다음 작업 갱신. 세부 결과는 기존 문서/작업 브랜치에 기록하고 링크 연결.
- 작업마다 ID, 담당 도구/모델/추론 수준/세션, 기준 브랜치·커밋, 범위, 완료 조건, 결과 커밋, 검수, 승인 여부 명시.
- 채팅 보고는 서술어 생략, 핵심 요약(작업 ID / 상태 / 결과 경로·커밋 / 문제 / 다음 작업). 상세 보고는 GitHub.
- GPT 직접 수행 가능한 작업 우선. Work: 원화·디자인·시각 QA, Codex/Claude Code: 개발·통합·테스트, 일반 Claude: 서사·콘티 검수.
- 피드백 반영·단순 수정 Light 고정. 심층 검수·복잡한 작업 High. Work Sol 우선, Astra는 예외적 고난도 작업 및 사유 명시. 모델 실제 선택 가능 여부 확인. 기존 세션 우선.
- 병렬 가능 여부 판단, 동일 컷·파일 동시 수정 금지. 기존 승인 원화 임의 교체·재생성·삭제 금지.
- Codespaces 금지. 추가 비용 0원. 사용자 승인 없는 공식 배포·병합·공개 설정 변경 금지.
- 공개 저장소·Pages에 미공개 스포일러, 원본 개인 사진, 개인정보, 비밀키 업로드 금지. 검수 URL은 비공개가 아님.
- 최신 소스 및 실제 동작 확인 후 개선. 미실행 검수는 미실행으로 기록. 권한 실패 시 오류와 미반영 상태 명시.

## 2. 콘티 기준 (사용자 전달 기록)
6화 완결. 관리 574컷, 독자 노출 예정 569컷.
EP01 104/99, EP02 80, EP03 96, EP04 98, EP05 96, EP06 100.
전 회차 상세 콘티 승인 및 종합 검수(89점) 후 필수 수정 3건·선택 개선 반영 보고 수령. 콘티 동결 기준. 반복 서사 검수 금지.
EP01 v3: 관리 번호 104 유지, 숨김 16·59·60·85·86, 90 노출 복구, 85 독백→84, 60 독백→61, 15 공지 알림 처리. 실제 데이터 반영은 원격 상태 대조 필요.
EP02~06 최종 승인 문서의 원격 보관 여부 미확인. 원문 미공개 내용은 공개 저장소에 자동 등록하지 않음.
인물 설정: 최신 승인 기록 우선. 과거 나이 표기 충돌은 승인 근거 확인 후 정정. 외형 승인과 개별 원화 승인 구분.

## 3. EP01 현황 및 근거 위치
아래는 2026-11-29 기존 원격 확인 스냅샷. 최신 HEAD 재확인 필수.
- 기준 원화/제작 문서: ep01-redesign-v3 (e8be72ad18)
- 제작 문서: docs/EP01_HANDOFF.md, docs/EP01_V3_STATUS.md, docs/EP01_PRODUCTION_RULES.md, docs/EP01_V3_ART_PRODUCTION_LIST.md, docs/EP01_VISUAL_CHECKLIST.md (위 브랜치)
- 독자 99컷: ep01-reader99-20261123 (17b1e94365)
- 원화 수정: ep01-local-revisions-redraft-20261123 (dda7002dd1), ep01-local-revisions-compare-20261123 (3973e7e0c5)
- 검수 배포: official-pages (9f37527669)
- 검수 URL: https://igomgombear-source.github.io/webtoon/review/
- 말풍선 편집기: https://igomgombear-source.github.io/webtoon/review/bubble-editor.html
- 기존 사용자 원화 수정 및 승인 장부를 최신 기록과 대조. 미확인 초상·의상·공간·공용 자산 승인 상태 확인 후 신규 작업. 미확인 상태를 승인으로 처리 금지.
- 실제 현재 배포·최종 QA 재확인 필요. 과거 보고의 QA 실패/보류 항목이 모두 해결됐다고 가정 금지.

## 4. Studio 현황
- 코어: studio-core-20261123 / c192273e49
- 2단계 A: studio-bubbles-20261124 / 7b6f791839
- 2단계 부분 통합: studio-integration-phase2-20261124 / 7b3bb23f2b (268 테스트 통과 보고, 재실행 미확인)
- 2단계 B: studio-cuts-art-20261124, 로컬 커밋 6eab43977f5a4f1a7a0491e84a393fba25a2581c, 118 테스트 통과 보고. 2026-11-29 원격 브랜치 미확인. 기존 Codex Cloud 작업공간 또는 보관된 bundle/patch 복구 우선. 중복 재개발 금지.
- 복구 후 부분 통합 브랜치 기반 통합 및 QA. 사용자 보류 해제 전 신규 Studio 개발 금지.
- 다음 단계: 휴대폰 UI 및 자막·효과 편집. 통합/검수 후 별도 승인 배포.
- 참조: docs/STUDIO_ARCHITECTURE.md, docs/STUDIO_PARALLEL_DEV.md, docs/studio/integration-phase2.md (관련 Studio 브랜치 확인).

## 5. 현재 운영 및 다음 작업
| ID | 작업 | 상태 |
|---|---|---|
| PF-001 | GitHub 연동 범위 확인 및 인수인계 브랜치 생성 | 완료 |
| PF-002 | 최신 제작 브랜치·승인 장부·작업지시·결과 보고서 대조 | 완료 — [PF_STATUS.md](PF_STATUS.md) |
| PF-003 | 원화 수정/승인 현황 및 제작 준비 체크리스트 갱신 | 완료 — [PF_ART_READINESS.md](PF_ART_READINESS.md) |
| PF-003A | 인물 설정 충돌 범위 확인 및 정정 계획 | 완료 — [PF_CAST_CORRECTION.md](PF_CAST_CORRECTION.md) |
| PF-003A-APPLY | 독립 브랜치 설정 정정 및 검수 | 완료(미병합) — `pf-cast-correction-20261129` / `bd603a6` |
| PF-003B | 최신 DRAFT 비교 도구 검수 준비 | 완료(미배포) — `pf-review-revisions-20261129` / `894a92c` |
| PF-003C | 비교 도구 실행 검수 및 검수판 배포 준비 | 부분 완료 — JS 동작 14항목 통과, 실제 브라우저 검수 대기 |
| PF-003C-BROWSER | 실제 원화·모바일 브라우저 실행 검수 | 보류(원격 파일을 로컬 환경에 가져올 수 없음) |
| PF-004 | Studio B 복구 가능 여부 확인 | 보류(기존 작업 보존 및 사용자 지시 우선) |
| PF-005 | GitHub 기반 작업 배정·결과·승인 기록 운영 | 운영 중 |
| PF-005A | 정확한 원화 버전 승인 장부 및 작업 대기열 | 완료 — [PF_APPROVAL_LEDGER.json](PF_APPROVAL_LEDGER.json), [PF_TASK_QUEUE.json](PF_TASK_QUEUE.json) |
| PF-007 | 기존 제작 자산 재사용 가능 범위 및 부족 자산 확인 | 완료 — [PF_ASSET_INVENTORY.json](PF_ASSET_INVENTORY.json) |
| PF-008 | 공용 UI·합성·문자 레이어 재사용 범위 확인 | 완료 — [PF_SHARED_RENDERING.md](PF_SHARED_RENDERING.md) |
| PF-009 | 담당 도구별 보류 작업 및 재개 조건 정리 | 완료 — [PF_RESUME_PLAN.md](PF_RESUME_PLAN.md) |
| PF-006 | 기존 검수판 보존형 추가 패키징 | 완료(모의 파일시스템 검증) |
| PF-006-BUILD | 실제 파일 패키징 및 배포 전 검수 | 보류(PF-003C-BROWSER 이후) |

기존 403 원인: GitHub 앱 설치 대상에 webtoon 누락. 2026-11-29 사용자 설정 변경 후 설치 대상 webtoon 확인 및 pf-handoff 브랜치 생성 성공.
기존 main/원화/Studio/공식 배포 변경 없음. 이 문서 등록은 관리 브랜치 한정.
별도 저장소 last-connection도 설치 목록에 존재하나 웹툰 프로젝트의 기준 저장소 변경 승인 없음. 현재 webtoon 유지.

## 6. 갱신 양식
날짜 / 작업 ID / 담당·모델·추론 / 상태 / 기준 및 결과 커밋 / 결과 문서 링크 / 검수 / 사용자 승인 / 문제 / 다음 작업.
최신 사용자 지시와 원격 근거로만 갱신. 보고서 장황한 재작성 금지.

## 7. 최근 작업 기록
- 2026-11-29 / PF-002 / GPT 직접 / 원격 상태 및 승인 장부 대조 완료. [PF_STATUS.md](PF_STATUS.md), 커밋 4cbeace. 작업 브랜치 104/99 확인, 승인 장부 스냅샷 9컷 14개 파일, 46·89 보류, 최신 DRAFT 수정 원화 12개 및 SVG 1개. 서진석 나이 충돌 및 Studio B 미복구. 공식 배포 정의의 소스 분리 확인. 실제 브라우저 테스트 미수행. 기존 코드·원화·배포 미변경. 다음 PF-003.

- 2026-11-29 / PF-003 / GPT 직접 / [PF_ART_READINESS.md](PF_ART_READINESS.md), 커밋 1dbd6e6. 원화 수정안·승인 상태·제작 준비 항목 정리. 비교 도구의 구버전 경로 확인. 개별 원화 시각 QA 미실시, 미승인 상태 유지. 다음 PF-003A.

- 2026-11-29 / PF-003A / GPT 직접 / [PF_CAST_CORRECTION.md](PF_CAST_CORRECTION.md), 커밋 e1100b9. 현행 설정 충돌 6개 파일 확인, AGENTS/CLAUDE 직접 나이 표기 없음 확인. 실제 설정 변경은 다음 작업. 기존 브랜치·코드·원화·배포 무변경.

- 2026-11-29 / PF-003A-APPLY / GPT 직접 / 독립 브랜치 `pf-cast-correction-20261129`, 커밋 [`bd603a6`](https://github.com/igomgombear-source/webtoon/commit/bd603a694c15c50fccee67b448cc3cbb226e7c95). 대상 6개 파일, 정확한 문자열 치환 8건, 변경 파일 목록·브랜치 HEAD 재조회 일치. 서진석 50대 현행값, 최기훈 40대 및 과거 이력 보존. CSV 구분자·줄바꿈 구조 검사 통과. JS 실행·브라우저 QA 미실시. 원화·기존 브랜치·배포 미변경, 병합 대기. 다음 PF-003B(정정 브랜치를 후속 작업 기준으로 활용하되 공식 적용 금지).

- 2026-11-29 / PF-003B / GPT 직접 / `pf-review-revisions-20261129` 커밋 [`894a92c`](https://github.com/igomgombear-source/webtoon/commit/894a92c2e1f36e787406253ed9d98f01639cf735). PF-003A-APPLY 기반 독립 브랜치. tools/compare-local-revisions.html만 변경. 최신 12장·기존 4장, 10컷 SVG 겹침/확대 보기, 18a 후보 제외(원본 보존), 14컷 확인 대기, 판정 저장 키 분리 및 파일명 포함 요약. 16개 후보 및 기존 연결본 경로·SVG 원격 존재 확인, 컷/패널 인덱스 확인, 변경 파일 1개 재조회 검증. 브라우저 실행·SVG 배치 시각 검수 미실시. 실제 승인/채택 없음. 검수·공식 배포 미변경. 다음 PF-003C: 실행 검수 및 배포 준비(실제 배포는 사용자 승인 전 금지).
- 사용자 보고 방식: 채팅에는 결과와 다음 작업 및 중요한 한계만 간결히. 커밋 해시는 GitHub에만 기록.

- 2026-11-29 / PF-003C / GPT 직접 / 원격 894a92c의 실제 인라인 JS 및 104컷 데이터, 모의 DOM·localStorage로 14항목 동작 시험 통과(16후보 표시, 구판 판정 격리, 18a 제외, 10컷 SVG, 기존본 전환, 겹침/슬라이더, 확대/닫기, 판정·저장·요약·재로드·해제). 실제 브라우저 테스트 아님. 로컬 Chromium/Playwright 존재하나 GitHub DNS 접속 불가, 원격 Actions 조회도 제한. 실제 원화 로드·SVG 위치·모바일 레이아웃 검증 미완료. `pf-review-revisions-20261129`에 `tools/qa/compare-local-revisions.browser.cjs` 추가, 커밋 899f295. 이 테스트는 실행하지 않았음. 저장소 체크아웃 가능 환경에서 로컬 서버와 playwright-core/Chrome으로 5개 폭 실행 후 시각 검수. 배포 없음. 새 Studio 개발 보류 유지. 다음: 원격 파일 접근 가능한 환경에서 실제 브라우저 검수, 또는 PF가 직접 진행 가능한 독립 작업 선별.

- 2026-11-29 / PF-006 / GPT 직접 / `pf-review-revisions-20261129` 커밋 [`9227ed8`](https://github.com/igomgombear-source/webtoon/commit/9227ed88c0c3f67ed19dc3ddd0dc05a870cb05d3). `tools/package-revision-review.cjs` 추가. 기존 검수판/말풍선 편집기/공식 독자 파일을 덮어쓰지 않고 별도 최신 비교 페이지 및 누락 후보 자산만 추가하는 도구. 기존 검수용 데이터와 최신 비교 브랜치의 data/ep01v3.js Git blob SHA 동일 확인. 모의 파일시스템으로 실제 스크립트 7개 시험 통과(추가만 수행, 기존 보존, 경로, 재실행, 파일 충돌/데이터 불일치/누락 거부). 실제 파일 패키징 및 브라우저 검수 미실행. 공식 워크플로 변경·배포 없음. PF-003C-BROWSER 후 실제 패키징 및 승인 대기. 다음: 독립 가능 작업 선별, 승인 장부·작업 기록 체계 정비(PF-005).

- 2026-11-29 / PF-005A / GPT 직접 / PF_APPROVAL_LEDGER.json(62e09dd), PF_TASK_QUEUE.json(53630682d20014f531000b9b86524ac0a2842cc4). 원격 정확한 파일 경로·Git blob SHA 기준 16개 미승인 후보, 14개 기존 데이터 승인 표시, 4개 예외 기록. 개별 승인 근거와 데이터 표시 분리. 작업 의존성 및 보류 사유 명문화. 신규 승인·원화 변경·배포 없음. 다음 PF-007 기존 자산 목록/누락 확인. 관리 문서 갱신 때 대기열과 승인 장부 해당 항목도 동기화.

- 2026-11-29 / PF-007 / GPT 직접 / PF_ASSET_INVENTORY.json (1303fc3). 현행·과거 제작 브랜치의 공용 자산 94개 경로/블롭 기록(배경 15, 글꼴/라이선스 7, 휴대폰 4, 인물 47, 오버레이 11, 소품 10), 현재 컷 이미지·명판 참조 123종 확인. 기존 자산의 시각 적합성·개별 승인 미검증, 부족/미확인 자산 4개 분류 기록. 과거 자산 자동 복원·원화 변경·배포 없음. 다음 PF-008 공용 UI 및 합성 재사용 범위 확인. Studio 신규 개발 보류 유지.

- 2026-11-29 / PF-008 / GPT 직접 / PF_SHARED_RENDERING.md (8fb398f). 공용 렌더러·UI·문자·합성 구현 9개 분류와 설정 데이터 22키/23인스턴스 확인. 실제 브라우저·시각 검수 없음. 사용자 재확인: Claude/Claude Code/Codex/Work 담당 전문 작업은 보류·보존, GPT 독립 작업만 수행. 다음 PF-009 도구별 재개 조건·대기열 정리. 독립 작업 소진 시 억지 신규 작업 금지.

- 2026-11-29 / PF-009 / GPT 직접 / PF_RESUME_PLAN.md (4ba166c). 전문 도구별 잔여 작업·권장 설정·의존성·재개 조건 기록. 현 권한 및 자료 기준 독립 작업 소진. 다음은 사용자 새 지시, 전문 도구 재개 또는 원본 Studio B 복구 신호 대기. 실제 작업 배정·코드·원화·배포 변경 없음.

- 2026-12-12 / EP02-001 / GPT 직접 / 기존 총괄 승계 및 사용자 EP02 원화 착수 지시. 비공개 Library의 80컷 승인본 파일 및 제작 준비 체크리스트, 기존 승인 캐릭터 설정표 위치 확보. 승인본 파일 내부 DRAFT 문구와 나이 표기의 정정 기준 충돌 확인: 해당 설정 신규 변경 보류, 정확한 최신 승인 근거 우선. 외형 승인과 개별 초상 승인 분리. EP02 이름 검색에서 원격 브랜치 미발견. 기존 기준/비교/수정/배포 브랜치 HEAD 유지 확인. 원화 생성 및 시각 QA 미실시. 비공개 원문·참고 이미지 미등록. EP01 잔여 및 Studio 보류 보존. 다음 EP02-002: 기존 Work 세션에서 2~4컷 연속성 파일럿, 기존 참고 자료 실물 및 승인 근거 확인 후 진행; 신규 미확정 디자인은 승인 전 본편 적용 금지. 기준 `pf-review-revisions-20261129` / `9227ed88c0c3f67ed19dc3ddd0dc05a870cb05d3` 참조, 독립 작업 환경, 공개 저장소에 미공개 내용 업로드 금지. 실제 배정은 사용자 전달 필요. [대기열](PF_TASK_QUEUE.json) 갱신.
- 2026-12-12 / 운영 규칙 추가(사용자 지시): 타 AI 작업 프롬프트 영어, 본문에 도구명·모델명·추론 수준 미기재. 각 기존 작업 세션에 최초 1회만 지속 운영 규칙을 기억하도록 지시(결과·검수·한계·오류·미완료를 지정 관리 기록에 남기되 비공개 자료는 비공개 경로에 보관, 채팅 보고는 정확히 `done`, 허위 완료 금지). 이후 작업마다 반복 삽입하지 않으며 새 세션은 기억 여부에 따라 재전달. 총괄이 결과 검수 및 사용자 보고. 이전 인계 기록은 이 최신 지시와 충돌하는 범위에서만 대체.

- 2026-12-12 / EP02-002 / Work GPT-6 (추론 설정 미확인) / 기준 pf-review-revisions-20261129 @ 9227ed8. 비공개 002–004 v01 DRAFT WebP 3건 총괄 검수 대기. [승인 장부](PF_APPROVAL_LEDGER.json) 90b4169d private_review_EP02_002에 파일명·SHA-256·규격, [대기열](PF_TASK_QUEUE.json) e9b69323에 검증 및 한계 기록. EP01 035·050·066과 비교해 펜선·셀 명암 유지, 음영은 다소 부드러움. 참고 수 제한 해결, 002 구도·004 방향 수정 후 출력 및 디코딩 확인. 088 참조 불일치로 100 우선, 004 시점 재구성. 최종 인체·공간 검수 및 사용자 승인 대기. 설정 충돌 보류 유지. 원화 공개·통합·병합·배포 없음.

- 2026-12-12 / EP02-002 → EP02-003 / 사용자 2~4컷 화풍 일치 판정 및 5~14컷 착수 승인. 개별 원화 최종 승인과 총괄 실물 비교 검수는 별도 대기. 승인 장부 및 대기열 갱신. 기존 Work 원화 세션, 요청 설정 Astra Medium(실제 설정 미확인), 5~14컷만 제작, 기존 원화·비공개 자료 보존. 실제 작업 전달 및 신규 원화 제작 미실시. 공개·통합·배포 없음.

- 2026-12-12 / EP02-003 / Work Codex(세부 설정 미확인) / 기준 pf-review-revisions-20261129 @ 9227ed8. 005–014 신규 12장과 원본 부분 재사용 1장 비공개 DRAFT 등록. [장부](PF_APPROVAL_LEDGER.json) 0e91803c, [대기열](PF_TASK_QUEUE.json) 882484e3. 파일 13건 디코드·규격·해시·저장 크기 및 컷별 축소 비교, 재사용 RGB 일치 확인. 전송 오류 복구 및 3컷 수정. 비공개 EP02-003-private-QA-v01.json에 컷별 근거·한계 기록. 총괄 인체·공간·소품·레이어 가독성 검수 및 개별 승인 대기. 원본 변경·통합·공개·배포 없음.
- 프로젝트 상시 지침 재확인. 산출물·검증·한계·오류·미완료 사항은 지정 기록에 남기고 미공개 자료는 비공개 유지. 사용자에게 사진·요약·진행 보고 전송 금지. 성공 시에만 정확히 `done`으로 응답. 미완료를 완료로 보고하지 않음.

- 2026-12-12 / EP02-003R / 사용자 검수: 음악실·교무실 배경 컷 간 불일치 지적. 후속 신규 컷 보류. 기존 원화 및 실물 참고 자료 우선 대조, 장소별 고정 구조(평면도·주요 시점·고정 집기·인물 좌석) 정본화, 미확정 구조 사용자 승인 후 불일치 컷만 새 버전으로 수정. 모든 후속 회차에서 승인 장소 정본 재사용, 카메라·시간대 변화와 공간 구조 변경 구분, 컷 간 공간 비교 QA 필수. 원본 v01 및 기존 승인 원화 유지. 장부·대기열 갱신. 총괄 실물 독립 비교 및 정확한 결함 패널 식별 미실시. 작업 전달·수정·배포 미실시.

- 2026-12-12 / EP02-003R 추가 사용자 지시: 교무실(B11)에 수업용 칠판 금지. 기존 승인 근거가 있는 업무 일정용 화이트보드는 별개로 보존(총괄 해석, 콘티 변경 금지). 음악실(B10)은 칠판 앞 가구로 필기 면이 가려지지 않도록 배치, 전체 필기 면 사용 가능 및 시점별 일관성 검수. 배경 설정표와 관련 컷 검수 기준에 추가. 수정 원화 제작 및 실물 재검수 미실시.

- 2026-12-12 / EP02-003R / Work Codex(세부 설정 미확인) / 기준 9227ed8. [승인 장부](PF_APPROVAL_LEDGER.json) bd173cb1 및 [대기열](PF_TASK_QUEUE.json) b6c717a1. 비공개 공간 설정안 v01과 판정 목록 등록. 평면 2개·시점 8개·주야 16개 투시를 장소별 단일 모형에서 산출. B10 필기 면 가림과 고정 집기 통로, B11 수업용 칠판 제외 검토. 기존 12개 파일 해시 일치, 수정 제안 7개·조건부 수정 1개·조건부 유지 3개·보존 1개. 실사 2장 원본 전송 DNS 오류 및 미리보기 로그인 제한으로 기존 판독 기록과 승인 책상 시안 사용. 원본 직접 대조 및 사용자 승인 대기. 미확정 구조·실측치 확정 금지. 승인 후 전 회차에서 승인 버전 필수 참조, 연속 컷 공간 검수 후 수정은 별도 새 버전으로만 진행. 원화 수정·공개·통합·배포 없음. 후속 제작 보류 유지.

- 2026-12-12 / EP02-003R / Work Codex(세부 설정 미확인) / 기준 9227ed8. 사용자 첨부 실사 2장 직접 대조 완료. 자료 접근 문제 해소. 비공개 설정안과 판정 목록 v02 등록, [승인 장부](PF_APPROVAL_LEDGER.json) f1fc8c9b, [대기열](PF_TASK_QUEUE.json) 0b9127f9. 평면 2개·시점 9개·주야 투시 18개, 필기 면 및 동선 재검증, 기존 원화 12개 해시 일치. 수정 대상 분류 유지. 실측·문 작동 방식·미지정 좌석은 보류. 소유자 승인 전 원화 수정 및 후속 제작 보류. 승인 후 모든 회차에 승인 버전 의무 적용. v01 보존, 사진·원화 공개 및 배포 없음.

- 2026-12-12 / EP02-003R / Work Codex(세부 설정 미확인) / 기준 9227ed8. [승인 장부](PF_APPROVAL_LEDGER.json) 707e1d4d · [대기열](PF_TASK_QUEUE.json) d706c704. 이전 공간 승인 대기를 다음 결정으로 갱신한다. 전 회차 필수 기준은 B06 소유자 지정 실사(기존 등교 외경 포함), B10 승인 v02 그대로 및 칠판 전면 확보, B11 두 자리씩 마주 보는 2×2 묶음과 수업용 칠판 금지다. 비공개 v03 설정표·검수 기록 사용. EP01 후보 2개(019c는 연속성 대안), EP02 후보 10개 별도 등록. 008 본판·인셋과 014는 유지. 초기 대면 배치 판독 문제 재작업. 주야 투시 18개, 좌석 8개, 필기 면·동선, 비교 검수와 보존 해시, WebP 규격, 비공개 저장 14건 확인. 실측·미확정 구조는 보류. 소품·표 여백·선과 조건부 011c 포함 개별 감독 검수 대기. 기존 승인본 교체·공개·통합·배포 없음. 후속 제작 재개 지시 전까지 별도 보류.
- 프로젝트 상시 운영 지시 적용. 결과·검증·한계·오류·미완료 항목을 관리 기록에 남기고 사진·비공개 자료 및 스토리 외부 공개 금지. 사진 전송과 채팅 요약·경과 보고 생략. 성공 시에만 done 응답.

- 2026-12-12 / EP02-003R2 / 사용자 007·009·013 수정 요청. B11 정본 구조: 2×2 대면 책상 4묶음(총 16석), 승민 자리는 출입문이 있는 벽 쪽에 붙은 자리, 효은은 승민 오른쪽(기존 콘티). 총괄 실제 시안 3장 및 v03 설정표 대조: 007 책상 6개, 모델의 양쪽 복수 열과 불일치, 실제 수량 미확정으로 방치. 인물과 배경의 원근/스케일 부조화, 정확한 생성 원인은 미확인. 009·013 4묶음 및 벽쪽 좌석 검증 불충분, 이전 QA는 예시 두 묶음 8석만 검증. 공식 승민 키 수치 cast.js에서 미확인. 장소 정본 및 공통 좌표 기준 재검수, 지정 3컷만 신규 버전으로 수정; 다른 연관 컷 검토만 하고 추가 수정은 승인 대기. 원화·기존 버전·비공개 자료 보존. 장부·대기열 갱신, 실제 수정·통합·배포 미실시.

- 2026-12-12 / EP02-003R2 추가 확정: 앞서 제시한 4묶음 평면도 방향 기준 승민 좌석은 좌측 하단 묶음의 좌측 하단 모서리 자리(출입문 벽 인접). 효은은 기존 콘티대로 승민 바로 오른쪽. 평면도 방향 고정 및 카메라에 따른 좌우 재해석 금지. 장부·대기열 반영, 실제 설정표/원화 수정 및 검수 대기.

- 2026-12-12 / PF-010 / GPT 직접 / [WEBTOON_PRODUCTION_PLAYBOOK.md](WEBTOON_PRODUCTION_PLAYBOOK.md) v1.0 신규 작성 및 원격 재조회 본문 일치 검증(a85b01e82bb61c3fd27f13a999355375cf2623b0). 사용자 요청에 따라 기존 웹툰에서 채택한 운영·분업·원화·공간·웹 구현·검수·승인·GitHub·AI 지시 방식을 작품 독립형 표준으로 정리. 미공개 콘티·원화·사진·개인정보 제외. 정량 효율 개선 검증 없음. 관리 문서만 변경.
- 2026-12-12 / PF-011 / 사용자 프리프로덕션 우선 방식 채택. 기존 승인 자산 재사용 및 후속 전체 회차 미확정 자산 목록/승인 우선. 기존 EP02-003R2 수정 작업 보존, 후속 대량 신규 원화는 관련 자산 승인 전 보류. 세부 자산 목록 재검증·신규 설정표 제작은 미실시. 대기열 등록.

## 2026-12-12 · EP02-REF-01 · 최신 우선

- 사용자 취소로 EP02-003R2 종료. 앞선 수정 배정과 PF-011의 R2 유지 문구를 대체한다. 이번 범위는 근거 수집, 공간 검증, 기준 갱신까지다. Work / Codex 기존 세션, 세부 모델·추론 설정 미확인. 기준 pf-review-revisions-20261129 @ 9227ed88c0c3f67ed19dc3ddd0dc05a870cb05d3.
- [공간 대조표 v04](PF_EP01_CONTINUITY_v04.html) @ b872a1fc489535dbc0e8723f9799460a6a38c09d. 장부 spatial_preflight @ 9582a64effb60e1b9f343bd2c31058b02cd26271, 대기열 @ 1546b7e4a053d3285c822bd0aaa3f52391bc15e9. 세 파일 원격 재조회 본문 일치. 기존 비공개 시트와 함께 2화 전체 및 후속 회차 필수 대조. 충돌 시 최신 사용자 결정 우선.
- 1화 104컷 제작판과 원화 폴더 119개 대조. 외부 3, 음악실 4, 교무실 연속 조각 33, 비례·화풍 7, 중복 제외 44개. 장소별 원화 시각 확인. 로컬 파일명·CRC32 연결 방식으로 원본 재게시 없이 비교한다. 008·019c·015·019b·038 후속 교정 대상. 강당 연결동, 복도 시선, 유리장 중첩, 문 개폐 방식, 좌석과 기기 방향의 조건부 대상은 장부 및 조각별 기록 참조.
- B06 사용자 사진 필수. B10 승인 구조에 중앙 통로 양쪽 두 책상씩 최소 5행, 책상·의자 각각 최소 20개. B11 대면 4석×4섬, 입구 벽 쪽 왼쪽 아래 섬 왼쪽 아래 승민·바로 오른쪽 효은. 업무 보드만 유지. 종전 6책상·8석 검증으로 대체 금지. 정적 충돌·경계·판서 여유·좌석 수 확인. 중앙 방향 12개 관측점과 판서면 82×47점 조합 46,248건에서 피아노·수납장 좌우 범위 및 학생 가구 상단과 분리 확인. 010·021·023b·078 비교 및 동일 지면·소실점 기준 양발 투영 검산. 035·050·066 화풍 유지.
- 작업 환경 연결 시간 초과 후 저장소 직접 조회로 전환. 대조표 스크립트 모의 실행 및 좌석 수 확인. 실제 브라우저 폴더 선택 미시험. 공식 신장·별도 전신 설정화 미확인. 도식은 실측값이 아니며 동적 통행과 최종 컷별 가림·비례는 재검수 필요. 기존 원화·버전 보존. 신규 원화·통합·병합·배포 없음. PF-011 목록화 우선, 관련 충돌 해소 및 별도 지시 전 작화 보류.
- 상시 운영 규칙은 산출물·검증·제약·오류·미완료 기록, 비공개 콘티·참고 사진·미공개 내용 보호, 사진 전송 및 중간·요약 보고 생략, 실제 완료 시에만 done 단독 응답이다.

- 2026-12-12 / 총괄 EP02-REF-01 기록 대조: 원격 대조표 v04 HTML 및 spatial_preflight/대기열 내용 확인. 로컬 폴더 연결형 참조 목록 44개(작업자 시각 감사 보고)와 음악실 20석·교무실 16석 도식 검증 기록 확인. 총괄 원화 전수 독립 시각검수와 실제 브라우저 검증 미실시. 별도 승인 전신 모델·공식 키·실측·화풍 적용 완성 배경 설정표는 확정 확인되지 않음. 전체 프리프로덕션 완료 아님. WEBTOON_PRODUCTION_PLAYBOOK.md v1.1에 기존 회차 관련 컷 전수 감사와 단계별 통과 조건 추가. PF-011 전체 회차 필요 자산 목록화 우선, 본편 작화 보류 유지.

- 2026-12-12 / PF-011 / 작업자 EP01 목록 감사만 부분 완료 보고. 후속 5회차 원문 미접근, 비공개 MD/CSV 작업자 환경에 남아 총괄 미열람. 총괄은 비공개 Library에서 후속 5회차 파일을 확보하고 원본 바이트 동일 ZIP으로 제공. 2화 내부 DRAFT 표기와 승인 파일명 충돌은 최신 승인 근거로 판단. 기존 작업자에게 비공개 첨부 후 재개 필요. 신규 원화 보류.
- 2026-12-12 / PF-012 / 공개 저장소 내 후속 회차 관련 서술 및 식별 정보 노출 가능성 보고. 지목 문서가 기존 세 브랜치에 동일 blob으로 존재하고 후속 회차 참조를 포함하는 점 독립 확인. 전체 노출 범위·세부 판정 추가 감사 필요. 원문 및 스포일러 재기록 금지. 삭제·이력 재작성·공개 범위 변경·배포 미실시, 별도 승인 필요.

- 2026-12-12 / PF-011 / 비공개 원문 전달 문제 해소. 작업자 78행 잠정 목록(A7/V24/C6/M41, P0 9/P1 21/P2 32/P3 16) 보고. 제작 준비 섹션 위주 조사로 컷 본문 전수 대조 미완료; 산출물 MD/CSV는 작업자 임시 경로, 총괄 접근·독립 검증 미완료. 다음: 전체 관리 컷·분할·숨김·회상 재사용 참조 전수 대조, 근거·중복·누락 검증, 비공개 파일 직접 제공, 사용자 결정 목록 정리. 본편 작화 보류. PF-012 추가 메타데이터 노출 보고 건은 지목 브랜치에서 존재 확인, 민감 내용 재기록 금지. 삭제·이력 변경·배포 미실시.

- 2026-12-13 / PF-011 / 작업자 전체 관리 컷 574/574 및 자산 88행(A6/V30/C3/M49, P0 7/P1 21/P2 37/P3 23) 대조 완료 보고. 보고 집계 합계 일치. 이전 78행 잠정 목록 대체. 일부 보조 섹션 선별 확인 및 실물 시각 검수 미실시. 비공개 최종 4파일 및 별도 보안 접수 문서 실제 접근 불가(라이브러리 검색 미발견), 총괄 독립 검수·사용자 결정 8건 대기. 파일 직접 전달 필요. 기존 자산 승인 변경·원화 제작·공개 없음. PF-012 별도 유지.

- 2026-12-13 / 사용자 확정: 기존 승인 외형·원화 유지, 1화 기준 상대 신체 비례 활용, 승민의 정확한 cm 신장은 필수 선행 조건에서 제외. 부족한 자산만 제작하고 명백한 오류 컷만 별도 승인 범위에서 수정. 1화 일괄 재제작 금지. PF-011 목록과 차단 조건에 반영, 실제 비공개 산출물 독립 검수 및 자산별 제작 미실시.

- 2026-12-13 / PF-011A / 비공개 ZIP 11파일 무결성 확인 및 작업목록·병렬계획·배경기준·결정표 대조. 61행 독립 재구성(필수 후보 20), 기존 88행 원본 미확보로 직접 감축 비교 불가. 실제 이미지 검수 및 개별 승인 미완료. 기존 인물 외형 재설계 금지 및 일반 소품 이월 유지. 사용자 착수 지시로 PF-013A 등록: 우선 배경 4곳과 상대 비례 기준만 준비, 집은 기존 배치 스케치, 미확정 문·좌석·구조는 후보/보류로 구분. 설정화 승인 전 본편 신규/수정 금지. 실제 작업 전달은 사용자 필요. 비공개 산출물 미게시.

- 2026-12-13 / PF-013A / Work Codex 기존 세션, 모델·추론 설정 미확인. pf-review-revisions-20261129 @ 9227ed88c0c3f67ed19dc3ddd0dc05a870cb05d3 및 PF-011A, v02·03·04, 사용자 자료 대조. 네 장소와 상대 비례 자료를 비공개 ZIP 1건으로 제출. 원화 119점 및 별도 후보 7점 대조, 좌석·판서면·주야 형상·PDF 13쪽·압축 171항목 검증. 장부 4b0c1fac573d167d6b5a68bfa612ccfd7f1d3044, 대기열 a0aa9522548dc27173d81693eabb0d20bf38735f 원격 본문 일치. 세부 근거와 한계는 비공개 QA 기록 참조. 브라우저 실행 불가로 정적 링크 검사, 별도 전화 UI 및 구형 소품 경로 오류는 필수 배경 범위 밖. 도식은 실측·최종 원화가 아님. 문·미배정 좌석·장비·보관함·교문·집 연결 미결. 감독 검수와 사용자 승인 대기. 본편·기존 자산·콘티 수정, 병합 및 배포 없음.

- 2026-12-13 / PF-013A / 총괄 비공개 ZIP 실제 수령. 장부 SHA256 일치 및 ZIP CRC 검증, QA 기록 확인, 평면/비례 5장과 주간 시점 17장 모음 육안 검토. 공간 작화 참고용 도식으로 판단, 완성 화풍 배경 원화 아님. 집은 부분 배치도. 전체 원본 대비 독립 시각감사·조명별 전수 확인·브라우저·사용자 승인 미완료. 신규 본편 작화 보류. 비공개 파일 미게시.

- 2026-12-13 / PF-013A B10 v02 / Work Codex, 설정 미확인. v01 기준 음악실만 7행 3열로 갱신. 기존 짝 배치 지침 대체. 고정물 비교 범위에 가변 책상 2개를 포함한 초기 검사 오류 수정 후 고정 152개 전수 일치. PF-013A_B10_v02.zip SHA256 f2f601cc356dfdcc3c1b5a5b6a270e4ee06e552b49ce5c525ade7994061c2f3e. 32 ZIP entries verified. 6 cameras, 14 projections, 19270 board samples clear. Static proxy only. Dynamic clearance unverified. 승인 대기. 다른 장소와 원화 보존.

- 2026-12-13 / PF-013A B10 v02 / B10 v02: owner superseded prior 20-seat paired layout with three columns of seven, 21 desks and 21 chairs, center occupied; retain all other locations, fixed fixtures and unobstructed board. Private ZIP received, CRC and manifest hashes verified; director inspected floor plan and six daytime views, geometry compared to v01 (152 initial fixed boxes identical, fixture list and six numeric camera poses identical; 21 seat records, seven per column). Dynamic circulation, physical dimensions, lighting variants and board-ray calculation not independently verified. Final v02 owner visual acceptance pending; no episode edits or release.

- 2026-12-13 owner B10 override: three columns of paired individual desks, five rows per column, exactly 30 desks and 30 chairs (2×5×3), two longitudinal aisles. Supersedes v02 21-seat arrangement and earlier seating rules. Preserve B11 and other locations, fixed B10 architecture/fixtures and unobstructed chalkboard. B10 v03 preparation only, final visual approval pending. Actual revision not yet produced.

- 2026-12-13 / PF-013A B10 v03 / Work Codex 설정 미확인. v02 보존, 음악실만 3열 5행 15쌍 30석 및 세로 통로 2개 반영. PF-013A_B10_v03.zip SHA256 e9a188bde828ba02e3a48c00dd372df812c51dfca3ced1461412eb9855d2e329. 32 entries CRC and readback passed. 152 fixed elements and 6 cameras preserved, 14 projections, 19270 board rays clear. Static circulation verified, dynamic clearance untested. 시각 승인 대기. 다른 장소와 본편 변경 없음.

- 2026-12-13 / PF-013A B10 v03 / B10 v03 private ZIP received; SHA256 e9a188bde828ba02e3a48c00dd372df812c51dfca3ced1461412eb9855d2e329, CRC and manifest verified. Director inspected floor plan and six daylight views, confirmed 15 paired desks/30 individual desks and chairs, five rows and three paired columns, two aisles, board visible. First 152 fixed geometry boxes, fixture data and all six camera records equal to v02. Archive contains B10 only; no independent global file comparison. Physical measurements, dynamic movement and all lighting variants not independently verified. Owner visual approval pending; no episode edits.

- 2026-12-13 owner explicitly approved B10 v03 (30 individual desks/chairs, 15 pairs, five rows, three paired columns) and retention of B11 v01 (16 seats, four islands, fixed owner-approved seat positions) as canonical spatial reference geometry. Approval is for background geometry, not final episode art or unresolved incidental details. Preserve earlier versions. Other locations and remaining preproduction tasks retain their existing status. No episode redraw or deployment authorized.

- 2026-12-13 owner approved remaining submitted PF-013A v01 reference geometry for B06 and B16 and relative scale guide SC-01. Prior B10 v03 and B11 v01 approvals remain. Scope is submitted reference geometry only; unresolved incidental details and unseen spaces are not canon. Unproduced locations not approved. No episode redraw, publication or deployment authorized.
- PF-013B: remaining three essential background references queued for private preparation. Actual worker dispatch and new asset production pending; no bulk artwork.

- 2026-12-13 / PF-013B / Work Codex 설정 미확인. PF-013A 승인 기준 보존. 비공개 공간 도식 제출, 사용자 승인 대기. PF-013B_Private_v01.zip SHA256 d003e4d832ea538862d425f2806050cc272027adff5032e4fc9c9f475cfd69b8. 34 entries CRC and byte readback passed. 3 plans, 12 view files, 11 PDF pages rendered. Prior approved archive hashes preserved. Proposed geometry only. Initial occlusion adjusted. Static overlap and limited sightlines checked. Full blocking and dynamic clearance pending. No episode changes.

- 2026-12-13 PF-013B director received private ZIP; SHA256 matches worker receipt, 34 ZIP entries CRC passed and SHA256SUMS checked. Visually reviewed 3 floor plans and 12 reference images. Suitable as proposed spatial references, not final artwork. Culture venue stage positions are indicated in plan, not detailed in rendered stage; stair/railing and character sightlines, actual blocking, physical measurements, and full storyboard/source art continuity not independently verified. Cafe and interview room are partial scene-specific layouts; unresolved doors and connections remain proposals. Owner review pending. No episode changes or publication.

- 2026-12-13 / PF-013B_B28_v02.zip e1b57359936609130918352af84e57a2a90cb3ead35976cddd39d4ac49472859. B28 room approved. Keyboard, mouse and rear-integrated PC added for review. Geometry, cameras and originals preserved. Static clearance and ZIP CRC/readback passed. Hardware implementation unmeasured.

- 2026-12-13 / PF-013B B28 v02 / Owner approved all three PF-013B v01 spatial references, with B28 computer equipment correction requested. Private B28 v02 ZIP received (SHA256 e1b57359936609130918352af84e57a2a90cb3ead35976cddd39d4ac49472859; seven entries CRC passed). Director inspected plan and three views; old 37 interior geometry boxes identical prefix, entrance geometry, P1 image and all camera records unchanged. Added all-in-one PC rear housing/vents, keyboard and mouse. Equipment choice is a worker proposal pending owner acceptance; exact hardware, wiring, real clearance and full rotation not independently verified. All seven background spatial references approved; B28 equipment detail acceptance pending. No episode edits or publication.

- 2026-12-13 owner approved B28 v02 all-in-one PC configuration, keyboard and mouse. Seven essential spatial reference packages now approved; geometry references only, not final webtoon art. Preserve previous versions. No episode edits or release authorized.
- PF-014: remaining essential non-background references queued, reuse-first and source-linked. Actual dispatch and production pending. File delivery required; no episode artwork or publication.

- 2026-12-13 / PF-014 / Private review submitted. PF-014_Private_v01.zip SHA256 8ffe8b3cc5d797f251e11699916d057278aa215445dd68eb029088ebde71b8f8. ZIP CRC and byte comparison passed for 77 entries. 34 reuse hashes, 36 SVG parses and renders, 12 PDF pages, 22 legacy screen groups checked. All approved geometry preserved. Owner review pending for proposals and D4/D5. Legacy label lookup returned 404. Browser launch failed, mobile overlay verification outstanding. No episode edits or release.

- 2026-12-13 / PF-014 / PF-014 private ZIP received; SHA256 8ffe8b3cc5d797f251e11699916d057278aa215445dd68eb029088ebde71b8f8, 77 entries CRC passed, 76 manifest hashes and 34 reuse CSV hashes independently verified, 36 SVG XML parsed, 12 PDF pages rendered and visually inspected. Existing assets: 7 data flags not individual approval, 21 linked references, 2 model candidates, 4 implementation files. New costume/prop/UI references are proposals. Existing approved character appearances and seven backgrounds preserved per worker report. Remaining: verify two character references before any new design, costume/prop/UI owner acceptance; missing legacy label source; browser/mobile compositing, final fonts and per-cut perspective unverified. Independent full storyboard comparison and prior archive byte comparison not performed. No episode edits or publication authorized.

- 2026-12-13 owner clarified the webtoon is intended primarily for one personal reader and other people viewing the work is acceptable. Spoiler protection for general readers is not a production priority. Defer PF-012 broad spoiler/exposure audit; do not block production on it. Continue protecting private reference photographs and personal information; this is not authorization to publish private source materials or alter repository visibility/history.

- 2026-12-13 / PF-015 / Private readiness review submitted. PF-015_Private_v01.zip SHA256 d87f22af05495ad5f9a091fa66e6ebfcad6e9d7e50f9dcc8dbd7fc0d65fe5826. Seven entries CRC and byte verified. 80 cuts, 95 units. 26 existing draft hashes matched. Local Chrome checks at four widths, five screen surfaces each, scroll and Korean layout tests. One inset RGB discrepancy, spatial corrections, individual approval holds and later cast lookup gaps recorded privately. Device and final per-cut verification pending. PF-014 proposals remain unapproved. No artwork changes or deployment.

- 2026-12-13 / PF-015·PF-016 / 비공개 ZIP 수령 및 CRC 확인, PF-015 해시 일치와 첫 배치 CSV 대조. PF-016 재사용표는 제작 참고용 채택, 원화 개별 승인 아님. 사용자 2화 첫 제작 묶음 착수 승인으로 EP02-004 등록. 지정 수정 4컷, 인셋 보정 1컷, 신규 분할 원화 2장만 제작 대상으로 설정. 기존 원화·콘티 보존, 미승인 PF-014 관련 컷만 보류. 실제 작화·통합·배포 미실시. 비공개 다운로드 ZIP 전달 필수.

- 2026-12-13 / EP02-004 / EP02-004 private ZIP received via Library, SHA256 7d22f8010ca6218fd47c0416f63ca573539300a0d0822ddad5ceb769c4731d49; 46 entries CRC passed, 45 SHA256SUMS entries verified, all 21 keep/before artwork hashes match PF-015 source CSV. Director inspected all seven new candidates and five previous drafts in comparison contact sheet; checked source storyboard 006–015 and PF-015 batch. Recommend owner review; 009 teacher cluster facing/position relative to whiteboard needs targeted continuity check; 007 left furniture overlap, warmer lighting and 013 background extras omission noted. 008 crop equality to original and mobile tests are worker-reported, not independently rerun. No exact visible seat count or projection proof, full episode or device QA, individual owner approval, integration or deployment. Existing approvals unchanged.

- 2026-12-14 EP02-005R v02 private ZIP received from Library, SHA256 b2558d61fdf30051d517a165c0b483a8d85d490b895620da596ac51550a8615f; 40 entries CRC passed, 39 SHA256SUMS verified, all 12 WebP RGB pixel arrays match packaged PNGs. Director visually reviewed 11 story candidates and 021 alternative via contact sheet. 017/019 supporting character appearance consistent; 021 phone eyeline and warm versus cool light transition 021/022, 024 phone lens continuity should be checked. Recommend owner review; 021 alternate preserved outside sequence. Prior v01 archive byte preservation and browser checks worker-reported, not independently rerun; full storyboard/source reference and actual phone device verification pending. No individual approval, integration or deployment.

- 2026-12-14 owner explicitly approved EP02-005 Private v02 story panels 016–026 (11 panels). The alternative 021 remains preserved outside the sequence; no separate approval of that alternative. Director observations on 021 eyeline, lighting transition and 024 phone design retained as nonblocking continuity notes. EP02-004 and PF-014 approval states unchanged. No integration, merge or deployment authorized by this approval.

- 2026-12-14 owner explicitly approved EP02-005_Private_v02 main sequence panels 016–026 after director review. Preserve the 021 alternate separately as unapproved/non-sequence. Previously noted minor continuity observations retained for final episode QA; no regeneration authorized. EP02-004 individual approval remains separate; no integration, merge, or deployment authorized.

- 2026-12-14 / EP02-006 / 사용자 다음 배치 착수 지시. 027–038 총 12컷 신규 원화 후보 배정, 11/2 교실 장면 종료까지. PF-015 컷별 기준과 기존 승인 콘티 대조. 수첩은 콘티 명시 외형 우선, PF-014 제안은 미승인 상태 유지. 원화별 즉시 저장·검증, 비공개 ZIP/Library 링크 필수. 기존 승인·후보 원화 보존, 실제 작화·통합·배포 미실시.

- 2026-12-16 EP02-006 private ZIP received via Library; SHA256 d4b10895d0244d73414e4b453b632ead0cec8daf58c0555bdf8bf349c516c74a. 52 entries CRC passed, 51 manifest lengths/hashes matched, 12 WebPs decoded, 14 SVGs parsed. Director inspected 12-art contact sheet, full supplied 360px static composite in three sections, compared storyboard 27–38 and prior approved 021/026. 029 elastic band not clearly visible and desk/object placement differs from 027; 030 speaker moves relative to 021, 033/036 reverse-view board and seating continuity unresolved. 028/035 editable text legible in supplied static render; 034/037 face/costume continuity broadly satisfactory. Seven same-size WebPs equal corresponding PNG RGB; five resized/cropped outputs not exact simple crops of originals in director test, conversion input not available for independent losslessness verification. Browser/device tests and EP01 student identity not independently verified; B07/B08 standalone references unavailable per worker QA. Recommend targeted continuity check/correction before approval; no owner acceptance, integration or deployment.

- 2026-12-16 owner explicitly approved EP02-006_Private_v01 panels 027–038 following director review. Preserve all 12 approved artwork candidates and original files. Retain noted minor notebook and classroom continuity observations for final episode QA; no regeneration or modification authorized by this approval. EP02-004 and PF-014 approval states unchanged. No integration, merge or deployment authorized.

- 2026-12-16 owner changed approval cadence: continue episode production without requesting owner approval after each batch. Director/worker QA, version preservation, actual file delivery, and manifest tracking remain mandatory. Assemble completed panels and editable overlays into a private full-episode reading preview for one consolidated owner review. Interim candidates may be used in that private preview without being marked owner-approved. Existing explicit approvals remain valid; earlier pending candidates stay pending until consolidated review. Record minor issues for final review; escalate only genuine blockers that cannot be resolved within established canon. No public merge, deployment, or overwrite of approved artwork authorized.

- 2026-12-16 / EP02-009 / final artwork batch 066–080 queued after checking approved storyboard and PF-015. 15 new artwork units, 4 exact-source derivatives, standalone U19, editable U18/U20/U21. Register accessible private archive and QA in designated records; successful worker response exactly done, no user-facing report. EP02-007 receipt and EP02-008 completion remain unverified; no new approval or publication.

- 2026-12-18 / Director takeover / New director assumed project. Reviewed EP02-010 record (task queue). EP02-010 Reading_v01.html (sha256 45675181…9f) and Private_v01.zip (sha256 9f4a1d78…b0) registered in Library; worker-reported verification: 80/80 IDs, 95/95 units, 259 ZIP entries CRC, Chrome widths 320–768, no missing paths. Director verified records only; Library files not accessible this session, not independently opened. Status: ready for consolidated user review, owner_approved false. Records gap fixed (handoff/queue had no EP02-010 sync). EP02-007/008/009 and EP02-003/004, PF-014 proposals remain pending until consolidated review. No artwork, approval, deployment or public change. Next: owner review EP02; EP03 readiness review in parallel, no EP03 artwork before it.


## EP03-001 · 2026-12-19 · Readiness review delivered

- completed — 2026-12-19
- archive — EP03-001_Private_v01.zip
- location — /웹툰 <마지막 접속>/EP03-001_Private_v01.zip
- private_library — https://chatgpt.com/library?file_id=libfile_463c0c6e0d1481918a21988f12ff99d1&account_id=personal
- bytes — 84263
- sha256 — d8856b6e6c05fbc2bfab74cd168bb2903de6d7a5f6d85faf067ede64cbc1ee40
- verification — 96 unique frozen cuts, CSV round trip and 8 batch ranges passed. All referenced files hashed. 20 PF-016 source prefixes matched. EP02-010 manifest and 95 production hashes matched. Library readback byte-identical, CRC 9/9, manifest 8/8 and SHA-256 passed. No verification errors.
- limitations — Planning only. No artwork, editor runtime, device or visual acceptance tests. Batch history from integrated records. Individual approvals, candidate continuity and a future dependent source remain open per private Decisions and Conflicts. No approval or deployment.

- 2026-12-19 / Director / EP03-001 record-verified (ZIP contents not opened by director). EP03-002 assigned: Batch 1 artwork per EP03-001 plan, no per-batch owner approval per 2026-12-16 cadence; blocked cuts excluded and recorded. No approval, deployment or public change.


## EP03-002 · 2026-12-19 · Conditional delivery with exclusions

- completed — 2026-12-19
- archive — EP03-002_Private_v01.zip
- location — /웹툰 <마지막 접속>/EP03-002_Private_v01.zip
- private_library — https://chatgpt.com/library?file_id=libfile_b2bda92fceb08191804375fc4faaf48c&account_id=personal
- bytes — 2214158
- sha256 — d8b65d58d4423367c88be728edeebae5983f1262b983ef740bef480010a6ce09
- coverage — Batch 1 conditional delivery, 12 accounted for, 11 excluded. No new illustrations or approval changes. Private index.html contains 012 only.
- per_cut — {"001":"excluded D1","002":"excluded D4 shared placement dependency","003":"excluded D4 shared placement dependency","004":"excluded D4 shared placement dependency","005":"excluded D4 shared placement dependency","006":"excluded D4 shared placement dependency","007":"excluded D4 shared placement dependency","008":"excluded D4 shared placement dependency","009":"excluded D4 shared placement dependency","010":"excluded D4 shared placement dependency","011":"excluded D4 shared placement dependency","012":"delivered a+b exact derivatives v01, unapproved"}
- verification — Library readback byte identical. CRC 14/14, internal hashes 13/13 passed. 2 PNG and 2 lossless WebP decoded 1080 square, zero RGB pixel differences against source regions. SVG bounds and Korean line checks passed.
- errors_fixes — Chromium binary absent. Used Node DOM simulation plus static XML and Noto glyph bounds checks. No art corrections.
- limitations — Five widths arithmetic only. Browser, runtime font substitution, device, editor round trip and visual acceptance unverified. Revisit 001 after D1 and 002–011 after D4 per private exclusions. Adjacent transition 011–012 pending.

- 2026-12-20 / Director / EP03-002 record-reviewed: 012 delivered, 001–011 excluded (D1, D4). Owner directed continued production, owner reviews at consolidation. EP03-003 assigned: provisional D1/D4 resolution within canon, draw 001–011, then Batch 2. No approval or deployment.


## EP03-003 · 2026-12-20 · Private candidate delivery

- completed — 2026-12-20
- archive — EP03-003_Private_v01.zip
- location — /웹툰 <마지막 접속>/EP03-003_Private_v01.zip
- private_library — https://chatgpt.com/library?file_id=libfile_8ce9931093788191b6c0cf41e977acb6&account_id=personal
- bytes — 142871510
- sha256 — 610e7010411b483bbd674016af935d6f0120748ef7acd50ebcf592eddbf20adf
- coverage — 001–024 in private index.html. 001 reused 5 rows, 002–011 and 013–024 new candidates, 012 retained unchanged. No exclusions. 008 and 021 include source derivatives. Detailed per-file hashes and versions in records/status.json and production.json.
- decisions — D1 001, D4 002–011 and 013–017, D2 018–024, D5 applicable props and layers: provisional — review at consolidated owner review. See private Decisions.md. No owner approval.
- verification — Library re-download byte equal, SHA-256 matched, CRC 157/157 and manifest 156/156 passed. 59 PNG, 43 WebP and 35 SVG decoded. Cut ratios, derivatives RGB equality, retained files, local image paths, 29 panels, 27 lettering entries, 8 projected screens at five synthetic widths checked. Adjacent review includes 011/012 and 012/013.
- errors_fixes — Reference path, metadata key and version-selection errors corrected and rerun. 007/009/010/016/018/023/024 v02 selected, earlier versions retained. Browser unavailable, static and Node geometry checks used.
- limitations — Physical devices, browser layout, effective fonts, editor round trip, fine occlusion, prop contacts and owner visual acceptance pending. See QA.md and Continuity.md. Studio and deployment unchanged.

- 2026-12-20 / Director / EP03-003 record-verified (001–024 delivered, no exclusions, provisional D1/D2/D4/D5). EP03-004 (Batch 3) assigned. No approval or deployment.

- 2026-12-23 / Director / EP03-004 reported done, but no delivery record exists on any remote branch; status unverified. EP03-005 assigned: close out EP03-004 first, then Batch 4. No approval or deployment.

- 2026-12-23 / Director / EP03-004 worker status check: no local files, Library archive or delivery commit found; start of production unknown; batch plan unreadable (DNS failure). Prior done message void. EP03-004 reissued with source-access check; EP03-005 on hold, not sent.

- 2026-12-23 / EP03-004 reissue / Verified private delivery 025–037, cumulative 001–037, no exclusions. [EP03-004_Private_v01.zip](https://chatgpt.com/library?file_id=libfile_1d5b2dd85bc08191ae37dacdddb8dc89&account_id=personal) · 179856050 bytes · SHA-256 60dfe38dc448dc297836a99d57cece677b771a9fd93a9802a7c775c203c18e8a. Library readback identical, CRC 195/195, manifest 194/194. [Queue](PF_TASK_QUEUE.json) fafe0c6. D1/D2/D4/D5 carried forward. Browser executable unavailable. Live editor round trip, device typography, motion, 032 inset occlusion, 037 phone readability, fine hand contact and consolidated owner review pending. No approval or deployment. EP03-005 awaiting director.

- 2026-12-23 / Director / EP03-004 record-verified (025–037, no exclusions; ZIP not opened by director). EP03-005 (Batch 4, from 038) released. No approval or deployment.

- 2026-12-23 / EP03-005 / Verified private delivery 038–049, 12 new cuts, no exclusions. Cumulative 001–049. [EP03-005_Private_v01.zip](https://chatgpt.com/library?file_id=libfile_42980a888bcc8191bc65a482b8c2577b&account_id=personal) · 105792470 bytes · SHA-256 0ed52ebd060c0bde5c1f807ab47cad8e025e4216f870abd1dc20a8b0f8224102. Readback matched, CRC 192/192 and manifest 191/191. [Queue](PF_TASK_QUEUE.json) 7ebb902a. D1/D2/D4/D5 and 037 maintained. Device fonts, scrolling, motion, zoom, editor round trip and fine contact/occlusion pending. See QA.md. No approval or deployment.

- 2026-12-23 / Director / EP03-005 record-verified (038–049, no exclusions; ZIP not opened by director). EP03-006 (Batch 5, from 050) assigned. No approval or deployment.

- 2026-12-23 / Director / Owner agreed to larger production units: about 24 cuts per assignment, ending at scene boundaries, with a save and continuity checkpoint midway. EP03-006 scope extended to Batches 5–6.

- 2026-12-23 / Director / EP03-006 reduced by owner to Batch 5 (050–061). Worker reports 050–059 saved; 050/057/058 continuity recheck, 060–061, upload and registration outstanding. Not verified.

- 2026-12-23 / EP03-006 / Batch 5 only 050–061 delivered for consolidated review. EP03-006_Private_v02.zip (136560526 bytes), https://chatgpt.com/library?file_id=libfile_241d3101b67c8191ab8c5cfb9e46fed4&account_id=personal SHA-256 8d1af3a6960b01b156e7a1e8c3b1293b2af4c680ae8aa86cb7188ba6a458d6e7. Re-downloaded SHA256 match, CRC 224/224, manifest 223/223. Native RGB crop comparisons, full-resolution scan and 1:1 visual samples. Browser decoded 104 images. 050/057 v02, 058 v03 restores wall-facing paired desks and turned chairs. Archive v01 superseded. Device and editor round-trip pending. Consolidated review pending. No deployment.

- 2026-12-23 / Director / EP03-006 record-verified (050–061, no exclusions; ZIP not opened by director). EP03-007 (Batch 6, from 062) assigned as a single batch, following the owner's reduced batch size. No approval or deployment.

- 2026-12-23 / EP03-007 / Batch 6 only 062–073 delivered for consolidated review. EP03-007_Private_v01.zip (139321895 bytes), https://chatgpt.com/library?file_id=libfile_a04b64eee3148191a6563688e3da9586&account_id=personal SHA-256 09014b9a4a370bfdcffa3b16ae4e9856d51fc258109aff3d7cf961abbd13fd71. Re-downloaded SHA256 match, CRC 254/254, manifest 253/253. 110 raster files decoded, lossless RGB crop checks, native edge scan and 1:1 visual samples. Chrome decoded 121 images. Strike and split lettering edit tested. 070b crop02 removes upper discontinuity. Original retained. Device and consolidated review pending. No deployment.

- 2026-12-23 / Director / EP03-007 record-verified (062–073, no exclusions; ZIP not opened by director). 062 reuses provisional 049, so a change to 049 affects both. EP03-008 (Batch 7, from 074) assigned. No approval or deployment.

- 2026-12-23 / EP03-008 / Batch 7 only 074–085 delivered for consolidated review. EP03-008_Private_v01.zip (159621269 bytes), https://chatgpt.com/library?file_id=libfile_da6e0833761881918e67faa3c90efed9&account_id=personal SHA-256 a6fdd48aefad08b557f4884b39452c747567d730383f008a8d50ced7d43daba0. Re-downloaded SHA256 match, CRC 295/295, manifest 294/294. 125 raster files decoded, RGB crops and both memory hashes checked, native scan and 1:1 outline samples. Chrome decoded 139 images. Insets and lettering edit tested. No split cuts. Separate frame for 080 enlargement. No confirmed outline defects. Physical device and consolidated review pending. No deployment.

- 2026-12-23 / Director / EP03-008 record-verified (074–085, no exclusions; ZIP not opened by director). EP03-009 (Batch 8, final, 086–096) assigned. Owner repeated: workers must not send images or commentary in chat; reply only "done", or "BLOCKED:" when stopped. No approval or deployment.

- 2026-12-23 / EP03-009 / Final Batch 8 086–096. 11 new selected panels, 091a source crop, 095 editable UI. No exclusions. Cumulative index 001–096 verified. Earlier PNG archive and individual hashes referenced. EP03-009_Private_v01.zip (178131436 bytes), https://chatgpt.com/library?file_id=libfile_56dbfb09af448191a15679f81503f588&account_id=personal SHA-256 198b6a2aeb4c54f245d0052d41b05dfc44d7b98f511832cdf4a33c2e824828f0. Re-download SHA256 matched, CRC 329/329, manifest 328/328. 138 raster decodes, RGB crop checks, native scan and 1:1 samples. Chrome 390 and 720: all 96 cuts, 157 images, 105 editing entries. Split alignment, UI reveal, ending text and 1400px black pause checked. 096 v02 corrects rear camera; v01 retained. Lettering viewboxes matched to panels. Decisions.md consolidates provisional decisions by affected cut, including D1–D5 and inherited compositions and text reflows. Physical devices, precise hand contact and editor file round trip pending consolidated review. No approval or deployment.

- 2026-12-24 / Director / EP03-009 record-verified (086–096, no exclusions; ZIP not opened by director). All 96 EP03 cuts delivered, not owner-approved. EP03-010 (integrated reading edition) and EP04-001 (readiness review, 98 cuts) assigned together. No approval or deployment.

- 2026-12-24 / EP03-010 / EP03-010_Private_v01.zip https://chatgpt.com/library?file_id=libfile_311be74d28bc8191801b0a6bee43e705&account_id=personal SHA-256 d757da73b3aa75b3dc6660e7737df8fa3649d2a33cf320d7c52d8b70c4d7cbf0. 001–096 in order, integrated private HTML and #edit, VERSION_MAP.csv and Korean review list. No new artwork. Three re-downloads SHA256 matched. Manifest 319/319. 157 embedded images byte checked. Five-width static text geometry and JS syntax checked. Browser runtime unavailable for five-width live replay. Native raster decode plus visual sequence review, not exhaustive 1:1 visual verification. Device review pending. No deployment or approval. EP03-010_Reading_v01.html https://chatgpt.com/library?file_id=libfile_741ae42e7b008191a678066a48bfe0fe&account_id=personal 185328c2c8ab045ee94d9e314282a0df3ce9fb80c5bcf7bcf48fed1a8c6ff326 REVIEW_LIST_KO.md https://chatgpt.com/library?file_id=libfile_59c3ac1ad5388191ad0b9a5f8b451a41&account_id=personal bfd9dfdb52645b3a9fb0f4d998398325cdd660a1c45749a65a48e62e5d9400b4

- 2026-12-24 / EP04-001 / EP04-001_Private_v01.zip https://chatgpt.com/library?file_id=libfile_815a3221085c819198abda9b39c6d702&account_id=personal SHA-256 1188d96e11136d8544ff5fda972021983d275d76ad37dc9aa98213236569e5a9. Approved PF-011 EP04 _1. 001–098 planned once each. Eight scene batches 001–008, 009–020, 021–035, 036–046, 047–060, 061–072, 073–083, 084–098. No artwork. Re-download SHA-256 matched. CRC 10/10, manifest 9/9. 98 source blocks checked, 48 input hashes. See Cuts.csv, BatchFiles.csv and Readiness.html. Appearance approvals, exact EP01 label and sound typography, new location and thumbnail dependencies listed in Decisions.md. No approval or deployment. 

- 2026-12-24 / EP03-010 / Additional offline checks: 157/157 source layers rendered at native size and each target width (320, 360, 390, 430, 768 capped at 720); 105 lettering groups checked geometrically. 049/062 use identical WebP. These tests do not constitute live browser playback.

- 2026-12-24 / Director / EP03-010 and EP04-001 record-verified; files not opened by director. EP03-010 ready for owner reading, with five-width live replay and exhaustive 1:1 visual review still open. EP04-002 (001–008) assigned. No approval or deployment.
