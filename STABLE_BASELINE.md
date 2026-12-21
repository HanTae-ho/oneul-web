# 오늘 한 걸음 — 최신 정상 기준본

## 실기기까지 확인된 정상 기준본

- 앱 버전: `V9.2.6`
- Android versionCode: `927`
- Android versionName: `9.2.6`
- 정식 GitHub Release: `v9.2.6`
- 웹 전체 회귀검증: 통과
- Android APK/AAB 빌드·서명 연속성 검증: 통과
- 실제 Android 기기 설치·동작 확인: 완료
- V9.2.6 협심자·후원자 등록·전화 연결 포함 실기기 정상 동작 확인: 완료

## V9.2.6 사람 연결·듣는 글 음원 안정화

- Web BUILD: `V9.2.6`
- Android versionCode: `927`
- Android versionName: `9.2.6`
- 정식 GitHub Release: `v9.2.6`
- 마음 처방전 아래에 당사자 전용 `협심자·후원자에게 전화하기` 추가
- 이름·전화번호 최대 3명을 `supportContacts`에 로컬 저장하고 `tel:` 연결만 사용
- 가족모드에서는 해당 연락처와 카드를 읽거나 표시하지 않음
- 음악 15번 엘가 직접재생 후보 안정화, 18번 바흐 아리아 음원 교체
- 백업·복원·전체삭제·역할전환·cold-start·브라우저 전체 회귀검증 대상에 연락처 기능 포함
- `DATA_SCHEMA = 7`, `ohg.v1`, `ohg.social.v1`, Android 네이티브 알림/TTS 계보 유지
- V9.2.6 실제 Android 기기 정상 동작 확인이 완료되어 **실기기 검증 완료 최신 정상 기준본으로 승격**

## V9.1.4 정합성 패치

V9.1.4는 위 V9.1.3 정상 기준본 위에서 전체 소스 감사 후 확인된 현재판 문서·표기·배포 메타데이터 불일치만 정리한 패치다.

- 앱 기능 로직 신규 변경 없음
- Android versionCode: `920`
- Android versionName: `9.1.4`
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- 기존 Android 알림/TTS 엔진 유지
- V9.1.4 실기기 확인 전까지 V9.1.3을 실기기 검증 완료 기준본으로 본다.

## V9.2.0 간단히 보기 · 사용설명서/FAQ 현행화 · Android 릴리스

V9.2.0은 V9.1.4 정합성 패치 위에서 홈 복잡도를 줄이는 간단히 보기와 자기점검→자기이해 흐름을 적용한 릴리스다.

- Web BUILD: `V9.2.0`
- Android versionCode: `921`
- Android versionName: `9.2.0`
- 신규 설치: 홈 간단히 보기 기본
- 기존 사용자·viewMode 없는 구형 백업: 전체 보기 유지
- 간단히 보기 차이: 매일의 명상 숨김 · 오늘의 문장 숨김 · 오늘 일정 최초 표시 5→3
- 사용설명서·도움말/FAQ를 V9.2.0 실제 동작에 맞게 함께 현행화
- 헬프 상단 119·109 고정, 기존 가족 위기 112 유지
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- Android 네이티브 알림/TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.0` 배포
- 실기기 확인 전까지는 V9.1.3을 실기기 검증 완료 기준본으로 유지하고, V9.2.0은 사용자가 설치 후 알림·TTS·화면 OFF·재부팅 동작을 확인하면 승격한다.

## V9.2.1 헬프콜 영역별 표시 · 도움화면 간소화

V9.2.1은 V9.2.0 위에서 헬프 화면의 정보량을 줄이고 선택한 회복영역에 맞는 상담전화를 우선 표시하는 패치 릴리스다.

- Web BUILD: `V9.2.1`
- Android versionCode: `922`
- Android versionName: `9.2.1`
- 119·109는 설명문 없이 상단 고정
- 기본 헬프콜: 정신건강 상담전화 1577-0199 · 보건복지상담센터 129
- 도박 영역 선택 시 1336 추가
- 약물 영역 선택 시 1342 추가
- 복수 영역 선택 시 해당 전화 중복 없이 함께 표시
- 내 주변에서 찾기의 중복 설명문 제거
- 사용설명서·도움말/FAQ를 같은 규칙으로 현행화
- 기기 안전백업 관리 화면의 버튼 연결 오류 수정 및 실제 UI 회귀검증 추가
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- Android 알림·부팅복원·치료알림·Relax/MindPro TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.1` 배포
- V9.2.1 실기기 설치·동작 확인이 완료되어 실기기 검증 완료 기준본으로 승격했습니다.

## V9.2.2 내 회복요약 설명 정리

V9.2.2는 V9.2.1 실기기 검증 완료 기준본 위에서 내 회복요약의 해석 문구만 정리한 패치 릴리스다.

- Web BUILD: `V9.2.2`
- Android versionCode: `923`
- Android versionName: `9.2.2`
- 최근 4주: 최근 상태를 돌아보기 위한 사실 요약
- 최근 90일 반복된 흐름: 함께 나타난 기록을 보여주는 참고
- 함께 나타난 기록을 원인·위험 판정·재발예측으로 해석하지 않음
- 기록이 부족하면 흐름을 생성하지 않고 짧은 기록 초대 문구 표시
- 자동 한 문장 해석 추가 없음
- 기존 회복요약 계산·패턴 엔진 변경 없음
- 사용설명서·도움말/FAQ를 같은 설명 원칙으로 현행화
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- Android 알림·부팅복원·치료알림·Relax/MindPro TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.2` 배포
- 실기기 확인 전까지 실기기 검증 완료 기준본은 V9.2.1로 유지합니다.

## V9.2.3 가족 의미 돌아보기·의미점검 역할 분리

V9.2.3은 V9.2.1 실기기 검증 완료 기준본과 V9.2.2 정식 릴리스 위에서 가족·보호자 자신의 회복을 위한 의미영역을 역할별로 분리한 패치 릴리스다.

- Web BUILD: `V9.2.3`
- Android versionCode: `924`
- Android versionName: `9.2.3`
- 당사자와 가족이 같은 의미 돌아보기 UI 틀을 사용하되 문항·문장·저장기록은 역할별 분리
- 가족 기록은 `familyWbDays / familyMeaningChecks / familyMeaningCheckDraft`에 별도 저장
- 가족 문항은 상대의 중독상태가 아니라 내 마음·경계·자기돌봄·생활과 삶의 방향을 돌아보도록 구성
- 가족 의미 돌아보기에서는 당사자 충동기록을 노출하지 않음
- 내 발자취 의미 필터는 현재 역할의 기록만 조회
- 기존 당사자 `wbDays / meaningChecks` 구조와 기록은 그대로 유지
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- Android 알림·부팅복원·치료알림·Relax/MindPro TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.3` 배포
- 실기기 확인 전까지 실기기 검증 완료 기준본은 V9.2.1로 유지합니다.

## V9.2.4 자가점검 결과 → 오늘 돌아보기 연결

V9.2.4는 V9.2.3 정식 릴리스 위에서 자가점검 결과 이후의 행동 흐름을 의미 돌아보기와 일관되게 연결한 패치 릴리스다.

- Web BUILD: `V9.2.4`
- Android versionCode: `925`
- Android versionName: `9.2.4`
- 자가점검 결과의 `오늘 상태 기록`을 `오늘 돌아보기`로 변경
- 당사자·가족 모두 현재 역할의 `의미 돌아보기 → 오늘 돌아보기`로 연결
- 기존 `내 발자취에서 변화 보기`는 자가점검 변화 조회 전용으로 유지
- 자가점검 점수·결과·저장 구조와 의미 돌아보기 문항·계산 변경 없음
- FAQ·사용설명서 동기화
- 당사자/가족 실제 클릭 + 앱 종료→재실행(cold-start) 시뮬레이션을 브라우저 회귀검증에 포함
- `DATA_SCHEMA = 6`, `ohg.v1`, `ohg.social.v1` 유지
- Android 알림·부팅복원·치료알림·Relax/MindPro TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.4` 배포
- 실기기 확인 전까지 실기기 검증 완료 기준본은 V9.2.1로 유지합니다.

## V9.2.5 당사자·가족 개인기록 저장 완전 분리

V9.2.5는 V9.2.4 정식 릴리스 위에서 당사자와 가족·보호자의 개인기록 저장경계를 앱 전체 회복도구에 일관되게 적용한 구조변경 릴리스다.

- Web BUILD: `V9.2.5`
- Android versionCode: `926`
- Android versionName: `9.2.5`
- 개인 데이터 스키마: `DATA_SCHEMA = 7`
- 개인 저장키 `ohg.v1`, 커뮤니티키 `ohg.social.v1` 유지
- 자가점검·기분/HALT·하루마무리·습관·식사·수면·SMART 기록을 역할별 물리 저장소로 분리
- 기존 의미 돌아보기·의미점검·12단계 역할분리 구조 유지
- 충동·다시 시작·치료관리/복약·외래·위험시간은 당사자 전용 유지
- schema 6 역할미표시 기록은 당사자 저장소에 보존하고 가족으로 추정 이동하지 않음
- schema 6 SMART의 `role:'family'` 기록만 `familySmartWorks`로 안전 이동
- 백업·복원·전체삭제와 역할전환, Android 생활알림 payload, cold-start 재실행까지 자동회귀검증
- Android exact alarm·화면 OFF 알림·부팅 재등록·치료관리 알림·Relax TTS·MindPro Voice TTS 엔진 변경 없음
- APK/AAB 빌드·서명 연속성·자동회귀검증 통과 후 GitHub Release `v9.2.5` 배포
- V9.2.5는 당시 실기기 정상 동작 확인 후 정상 기준본으로 승격되었습니다. 현재 기준본은 V9.2.6입니다.

> 참고: 위 V9.1.x~V9.2.5 섹션의 실기기 기준본 표기는 각 릴리스 당시의 상태 기록입니다. 현재 기준본은 V9.2.6입니다.

## 기준본 운영 원칙

- 수정은 실기기까지 확인된 최신 정상 기준본과 최신 정식 릴리스 상태를 구분해 기록한다.
- 관련 없는 정상 기능은 임의로 변경하지 않는다.
- 변경 후 실제 diff, JavaScript 문법, 연결 기능, 회귀검증을 확인한다.
- Android 네이티브 알림/TTS 계보는 특별한 필요가 없으면 변경하지 않는다.
- 새 릴리스의 실기기 확인이 완료되면 그 버전을 실기기 검증 완료 기준본으로 승격한다.

## 보호 대상

- `DATA_SCHEMA = 7`
- 개인 저장키 `ohg.v1`
- 커뮤니티 저장키 `ohg.social.v1`
- Android package `io.github.hantae_ho.twa`
- Android exact alarm / `setExactAndAllowWhileIdle`
- 화면 OFF 상태 알림
- 부팅 후 알림 재등록
- 치료 일정 `scheduleNextForOffset`
- Relax TTS
- MindPro Voice TTS
