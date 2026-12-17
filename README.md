# MAOF 기술연구 문서고 | TECH-001~084

목동AI청과 MAOF 기술연구 문서고(TECH-001~084) 내보내기입니다. 노션 원본에서 이 부분만 분리해 정리했습니다.

## 색인

## 최신 통합 연구 색인 · 2026-12-15

누적 연구 번호 84개(고유 저장소 84개를 의미하지 않음). 기존 001~028 개별 문서 및 029 보고서, 030~043 종합보고를 보존하고 044~084를 추가 등록했다.

| 번호 | 연구 분야 | 상태 |
| --- | --- | --- |
| 001~028 | 에이전트·하네스·보안·도구·Skills | 기존 문서 보존, 검증 수준 개별 참조 |
| 029 | Karpathy Skills | README·[CLAUDE.md](http://CLAUDE.md)·[SKILL.md](http://SKILL.md) 직접 확인, 실행 미검증 |
| 030~043 | Visual Production Engine | 예비 분류 |
| 044~063 | Creative Production Studio | 예비 분류, 중복·정확한 경로 확인 필요 |
| 064 | Advisor 계층형 라우팅 | 전달 자료 기반, 옵션·비용 미검증 |
| 065~084 | MCP 자체 서버·SDK·확장 | 전달 자료 기반, 규격·호환성 미검증 |

## 통합 아키텍처 연구 방향

MAOF 핵심: 거버넌스·Task Bus·Skills·공유 맥락·Harness·Router·Evaluation·Control Tower. MCP는 표준 도구 접점, Creative Production Studio는 선택형 생산 모듈. 결정론적 처리와 경량 모델, 전문 모델, 상위 자문, 독립 검수를 구별한다. 1인 기업 및 소상공인이 업종별로 재사용 가능한 오픈소스 기술을 지향한다. GitHub 공개 및 라이선스는 미확정. 추가 비용 0원, 승인 범위 준수, 실행 증거 및 재현성 우선. 모든 신규 도입은 연구 후보이며 실제 개발·배포 승인 아님.

기존 아래의 28건 안내는 최초 등록 기록으로 보존한다.

등록일: 2026-12-15 · 정리: 귀리(OAT) · 연구 참고자료, 미승인 기술규격

대표 전달 자료 28건을 개별 기술문서로 보존한다. 원문 링크와 전달 설명, 사내 적용 가설을 구분한다. TECH-001~008의 이전 대화 분석은 원문 재검증 전 참고용이며, TECH-009~020 및 022~028은 수신 설명 기반 분류다. TECH-021은 GitHub README·패키지 설정·라이선스 확인, 실행 미검증.

## 분류

- 001~008: 에이전트 설계·기억·도구·Skills
- 009~012: 하네스·평가
- 013~016: 보안
- 017~020: 대규모 운영
- 021: 모델 독립 실행환경
- 022~028: 개발 및 실무 적용

## MAOF v0.4 연구 초안

지능, 오케스트레이션, 맥락 관리, 지식 검색, 도구 설계, 실행 엔진, Agent Skills, Agent Harness, 평가, 거버넌스, 보안, 자원 관리, 확장성, 버전 관리, 모델 라우팅, 플러그인, 자율 스케줄러, 개발 키트.

추가 비용 0원 및 정상 운영 중 대표 개입 최소화 원칙을 고려하되 무료 한도·호환성·보안·실행 증거는 별도 검증한다. 기존 직제·규정 변경이나 설치·배포 승인으로 간주하지 않는다.

- TECH-001 | Building Effective Agents

- TECH-002 | Multi-Agent Research System

- TECH-003 | Effective Context Engineering

- TECH-004 | Contextual Retrieval

- TECH-005 | Writing Effective Tools for Agents

- TECH-006 | Advanced Tool Use

- TECH-007 | Code Execution with MCP

- TECH-008 | Agent Skills

- TECH-009 | 장시간 실행 에이전트 하네스

- TECH-010 | 애플리케이션 개발용 하네스

- TECH-011 | 매니지드 에이전트 확장

- TECH-012 | 에이전트 평가

- TECH-013 | 클로드 코드 샌드박싱

- TECH-014 | 클로드 코드 자동 모드

- TECH-015 | 클로드의 실행 환경 통제

- TECH-016 | 기밀 추론

- TECH-017 | 코딩 벤치마크의 인프라 노이즈

- TECH-018 | 클로드 16개로 C 컴파일러 개발

- TECH-019 | Messages API의 Rust 마이그레이션

- TECH-020 | 소스 제어 시스템 재설계

- TECH-021 | Free Claude Code

- TECH-022 | Claude Code Playground

- TECH-023 | Skills

- TECH-024 | Claude Plugins Official

- TECH-025 | Launch Your Agent

- TECH-026 | Knowledge Work Plugins

- TECH-027 | Claude Quickstarts

- TECH-028 | Prompt Engineering Interactive Tutorial

- TECH-029 | Karpathy Skills — AI 업무 실행 품질 표준 연구보고

- TECH-030~043 | Visual Production Engine — 시각 콘텐츠 제작 기술 종합보고

- TECH-044~063 | Creative Production Studio

- TECH-064 | Advisor 기반 계층형 모델 라우팅

- TECH-065~084 | MCP 자체 서버 및 기술체계 연구

## 문서 목록

- [TECH-001 | Building Effective Agents](docs/TECH-001-building-effective-agents.md)
- [TECH-002 | Multi-Agent Research System](docs/TECH-002-multi-agent-research-system.md)
- [TECH-003 | Effective Context Engineering](docs/TECH-003-effective-context-engineering.md)
- [TECH-004 | Contextual Retrieval](docs/TECH-004-contextual-retrieval.md)
- [TECH-005 | Writing Effective Tools for Agents](docs/TECH-005-writing-effective-tools-for-agents.md)
- [TECH-006 | Advanced Tool Use](docs/TECH-006-advanced-tool-use.md)
- [TECH-007 | Code Execution with MCP](docs/TECH-007-code-execution-with-mcp.md)
- [TECH-008 | Agent Skills](docs/TECH-008-agent-skills.md)
- [TECH-009 | 장시간 실행 에이전트 하네스](docs/TECH-009.md)
- [TECH-010 | 애플리케이션 개발용 하네스](docs/TECH-010.md)
- [TECH-011 | 매니지드 에이전트 확장](docs/TECH-011.md)
- [TECH-012 | 에이전트 평가](docs/TECH-012.md)
- [TECH-013 | 클로드 코드 샌드박싱](docs/TECH-013.md)
- [TECH-014 | 클로드 코드 자동 모드](docs/TECH-014.md)
- [TECH-015 | 클로드의 실행 환경 통제](docs/TECH-015.md)
- [TECH-016 | 기밀 추론](docs/TECH-016.md)
- [TECH-017 | 코딩 벤치마크의 인프라 노이즈](docs/TECH-017.md)
- [TECH-018 | 클로드 16개로 C 컴파일러 개발](docs/TECH-018-16-c.md)
- [TECH-019 | Messages API의 Rust 마이그레이션](docs/TECH-019-messages-api-rust.md)
- [TECH-020 | 소스 제어 시스템 재설계](docs/TECH-020.md)
- [TECH-021 | Free Claude Code](docs/TECH-021-free-claude-code.md)
- [TECH-022 | Claude Code Playground](docs/TECH-022-claude-code-playground.md)
- [TECH-023 | Skills](docs/TECH-023-skills.md)
- [TECH-024 | Claude Plugins Official](docs/TECH-024-claude-plugins-official.md)
- [TECH-025 | Launch Your Agent](docs/TECH-025-launch-your-agent.md)
- [TECH-026 | Knowledge Work Plugins](docs/TECH-026-knowledge-work-plugins.md)
- [TECH-027 | Claude Quickstarts](docs/TECH-027-claude-quickstarts.md)
- [TECH-028 | Prompt Engineering Interactive Tutorial](docs/TECH-028-prompt-engineering-interactive-tutorial.md)
- [TECH-029 | Karpathy Skills — AI 업무 실행 품질 표준 연구보고](docs/TECH-029-karpathy-skills-ai.md)
- [TECH-030~043 | Visual Production Engine — 시각 콘텐츠 제작 기술 종합보고](docs/TECH-030~043-visual-production-engine.md)
- [TECH-044~063 | Creative Production Studio](docs/TECH-044~063-creative-production-studio.md)
- [TECH-064 | Advisor 기반 계층형 모델 라우팅](docs/TECH-064-advisor.md)
- [TECH-065~084 | MCP 자체 서버 및 기술체계 연구](docs/TECH-065~084-mcp.md)
