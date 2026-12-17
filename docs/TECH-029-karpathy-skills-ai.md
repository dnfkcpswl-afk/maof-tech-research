# TECH-029 | Karpathy Skills — AI 업무 실행 품질 표준 연구보고

작성: 귀리(OAT) · 제1팀 기획전략 · 2026-12-15<br />공유 대상: 목동AI청과 전 구성원 · 연구 참고용 · 도입 승인 대기

## 1. 원본 및 검증 범위

[GitHub 원본](https://github.com/multica-ai/andrej-karpathy-skills) · [README](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/README.md) · [CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) · [SKILL.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/skills/karpathy-guidelines/SKILL.md)<br />GitHub main 브랜치의 위 세 파일과 루트 및 Skills, 플러그인 디렉터리 목록을 직접 확인했다. 카파시의 관찰을 참고한 제3자 프로젝트이며 본인의 공식 저장소로 단정하지 않는다. README와 [SKILL.md](http://SKILL.md)는 MIT를 명시한다. 실제 라이선스 전문 및 설치·실행 효과는 별도 검증 필요.

## 2. 핵심 원칙

| 원칙 | 원본의 취지 | MAOF 적용 제안 |
| --- | --- | --- |
| Think Before Coding | 가정과 모호성 명시 | 업무 범위·권한 사전 확인 |
| Simplicity First | 요청 해결에 필요한 최소 구현 | 불필요한 기능과 비용 억제 |
| Surgical Changes | 관련 부분만 수정 | 월권 및 무단 변경 방지 |
| Goal-Driven Execution | 검증 가능한 완료 조건 | 실행 증거와 독립 검수 |
| 원본은 신중함을 우선하되 단순 작업에는 과도한 절차를 요구하지 않는다. 지침 파일은 강제 권한 통제 장치가 아니다. |  |  |

## 3. 사내 적용 가설

최근 송이의 요청 범위 확대 및 팥의 구동 시험 요청 해석 오류를 예방할 공통 행동 지침 후보로 평가한다. 기존 GOV-007의 권한 체계와 충돌하지 않도록 Policy Engine 및 Evaluation Engine에 연계한다. 연구보고 등록은 규정 개정이나 개발 승인에 해당하지 않는다.

## 4. 제안 실행 절차

업무 ID 및 최신 지시 확인 → 권한 확인 → 완료 조건 정의 → 최소 범위 실행 → 변경 내역 확인 → 시험 및 증거 제출 → 독립 검수.<br />검증 예시: BIZ-003의 승인된 계산식에 대한 입력·출력 일치 시험, 범위 외 파일 변경 여부, 실행 로그 존재 여부. 현재 BIZ-003 개발 승인 여부를 이 보고서로 변경하지 않는다.

## 5. 실증 계획(제안)

동일한 승인된 시험 업무에 지침 적용 전후를 비교한다. 범위 외 변경 건수, 재작업 횟수, 검증 통과율, 대표 개입 횟수, 실제 비용을 기록한다. 단순 작업의 불필요한 지연도 측정한다. 모델별 지침 로딩 방식과 준수 여부는 별도 확인한다. 무한 반복을 방지하기 위해 재시도 한도와 중단 조건을 둔다.

## 6. 공유 및 결론

모과·렌지: 운영 적합성 및 권한 통제 검토. 팥: 개발 지침 및 시험 설계 검토. 송이: 독립 검수 기준 검토. 수수·조: 모델별 적용 가능성 및 관련 사례 검토. 위 내용은 검토 제안이며 신규 업무 배정이나 수신 확인을 의미하지 않는다.<br />귀리 평가: S(도입 후보). MAOF 공통 Skills 및 개발 품질 표준의 참고자료로 활용 가치가 높다. 추가 비용 0원 원칙을 유지하며 설치·배포·규정 개정은 승인 후 별도 수행한다.
