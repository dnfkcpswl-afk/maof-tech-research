# TECH-065~084 | MCP 자체 서버 및 기술체계 연구

귀리(OAT) · 전사 연구 참고용 · 2026-12-15

| 번호 | 기술 | 전달 링크 | 적용 후보 |
| --- | --- | --- | --- |
| TECH-065 | Tools | [원본 전달 링크](https://t.co/1CdPltt7dp) | 업무 함수 |
| TECH-066 | Resources | [원본 전달 링크](https://t.co/B498JA3HZ3) | 규정·문서 조회 |
| TECH-067 | Prompts | [원본 전달 링크](https://t.co/UcKKzk7MB0) | 지시 템플릿 |
| TECH-068 | Elicitation | [원본 전달 링크](https://t.co/s84ZIlmA27) | 추가 정보 요청 |
| TECH-069 | Python SDK | [원본 전달 링크](https://t.co/TEK9odeWeP) | 자체 서버 |
| TECH-070 | TypeScript SDK | [원본 전달 링크](https://t.co/luxluaybZJ) | 웹 인프라 |
| TECH-071 | Go SDK | [원본 전달 링크](https://t.co/guUjCNDtEt) | 경량 서버 |
| TECH-072 | Rust SDK | [원본 전달 링크](https://t.co/RmmyoVmbSD) | 실행환경 |
| TECH-073 | Server Discovery | [원본 전달 링크](https://t.co/0TEs7VTo2E) | 기능·버전 확인 |
| TECH-074 | stdio | [원본 전달 링크](https://t.co/lHq0gNYxUW) | 로컬 연결 |
| TECH-075 | Streamable HTTP | [원본 전달 링크](https://t.co/7RAOAdK1ZN) | 원격 연결 |
| TECH-076 | Authorization | [원본 전달 링크](https://t.co/oXsvccZoVk) | 인증·접근통제 |
| TECH-077 | Protocol Schema | [원본 전달 링크](https://t.co/utnqY4nQF9) | 메시지 규격 |
| TECH-078 | Reference Servers | [원본 전달 링크](https://t.co/OerHRszZRA) | 파일·Git·기억 |
| TECH-079 | Inspector | [원본 전달 링크](https://t.co/LyCOy9oGsz) | 연결·기능 시험 |
| TECH-080 | Registry | [원본 전달 링크](https://t.co/2rsMmeNf51) | 공개·검색 |
| TECH-081 | Apps | [원본 전달 링크](https://t.co/lN7WCc9Flk) | 대화형 대시보드 |
| TECH-082 | Tasks | [원본 전달 링크](https://t.co/t90o96U4Dr) | 장시간 업무 |
| TECH-083 | Skills over MCP | [원본 전달 링크](https://t.co/7nrQEgJqgE) | 전문 지침 조회 |
| TECH-084 | Bundles | [원본 전달 링크](https://t.co/miN4yC3Qcn) | 설치 패키지 |

## 분류 및 적용

065~068 기본 구성요소, 069~072 SDK, 073~076 연결·인증, 077~080 개발·배포, 081~084 확장. 우선 연구 Python/TypeScript SDK·Inspector·Tasks·Apps. 자체 MCP 도구 후보: get\_latest\_policy, check\_authority, request\_approval, get\_agent\_roles, get\_agent\_status, get\_task, assign\_task, submit\_result, save\_checkpoint, resume\_task, search\_documents, get\_latest\_version, load\_agent\_skill, verify\_result, check\_scope, validate\_artifact. 모두 설계 가설이며 기존 기능 아님.

Notion 경영관리, Drive 증빙, GitHub 코드, Workers/D1 실행·상태 후보를 MCP로 연결하고 Skills·Harness·Policy·Evaluation과 결합. Registry 및 Bundles로 공개·설치 간소화 연구. Tasks의 지속 실행은 서버 런타임과 상태 저장 필요. OAuth 등 인증과 별도 업무 권한 통제 필요.

[공식 문서](https://modelcontextprotocol.io/) · [공식 GitHub](https://github.com/modelcontextprotocol). 게시물의 15줄 서버, 무료 실행, SDK 런타임 지원, 확장 규격 성숙도 및 클라이언트 호환성은 개별 원본·실행 미검증. 잠정 S+ 핵심 기반 기술. 추가 비용 0원 원칙, 도입 미승인.
