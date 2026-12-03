<div align="center">

# 오민근 · Backend Developer

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&center=true&vCenter=true&width=560&color=7AA2F7&lines=Backend+Developer;Java+%C2%B7+Spring+Boot+%C2%B7+JPA;Reproduce.+Measure.+Fix.)](https://github.com/mingeunoh5312-svg)

**재현하고, 숫자로 확인한 뒤에 고치는 백엔드 개발자**

SSAFY 15기에서 세 번의 팀 프로젝트 백엔드를 맡아 우수상과 반 1등을 받았습니다.

</div>

---

### About

- 돌아간다고 넘어가지 않습니다. 틀린 곳을 **재현**하고, **숫자로 확인**한 뒤에 고칩니다.
- 동시성, 대기열, 정산처럼 **조용히 틀리는 문제**를 테스트로 드러내는 일을 좋아합니다.
- 찾은 문제는 담당자가 바로 고칠 수 있게 **근거와 함께 문서로** 전달합니다.
- 개발 전에는 4년 넘게 학생들을 가르쳤습니다. 상대의 속도에 맞춰 설명합니다.

### Projects

| 프로젝트 | 한 줄 소개 | 역할 | 성과 |
|---|---|---|---|
| **preface** | 휴대폰 영상으로 내 3D 얼굴을 만들어 바꿔 보는 성형 시뮬레이션 웹 서비스 | Backend · 촬영 화면 · 발표 | 자율 프로젝트 반 1등 · 전시 발표회 발표 부문 2등 |
| **불러요** | 공동 공연의 팀별 수익을 정해 둔 규칙대로 자동 정산하는 티켓 서비스 | Backend · Blockchain | 데모데이 라이브 시연 |
| **도담** | 아이의 그림과 대화로 보호자에게 관찰 리포트를 주는 앱 | 팀장 · Backend | SSAFY 팀 프로젝트 우수상 |
| [**Slate**](https://github.com/mingeunoh5312-svg/PJT_SLATE) | 영화·창작 종사자를 위한 포트폴리오·팀 매칭·공모전 플랫폼 | 기획 · Backend | 1학기 최종 프로젝트 |

<sub>팀 프로젝트 저장소는 비공개입니다.</sub>

#### preface <sub>2026.10 ~ 2026.11 · 7명</sub>

- **3D 작업 대기열**: 접수, Redis 대기열, GPU 워커용 작업 배정·결과 보고 API. 끊긴 작업을 회수해 **부하 실험 378건에서 중복·유실 0건**
- **영상 업로드**: S3 직접 업로드와 조각 업로드. 끊긴 조각만 다시 보내 **끊김 시 250MB 167.0초 → 115.4초**
- **촬영 화면**: 거리·각도 실시간 검사와 음성 안내. **시험 촬영 3/7단계 → 7/7단계 완주**
- `Java 25` `Spring Boot 4` `MySQL` `Redis` `Amazon S3` `Next.js` `TypeScript` `MediaPipe` `k6` `Testcontainers`

#### 불러요 <sub>2026.08 ~ 2026.09 · 5명</sub>

- **정산 확정 반영**: 잠금 순서를 통일해 deadlock 해소. **동시 반영 실패 회당 N−1건 → 0건**
- **결제·환불 후속 처리**: 체인 작업 실패·만료 때 상태 정리. **남아 있던 상태 30/30 → 0/30**
- **좌석 재고**: 재고 선점 결함을 Lua 스크립트로 수정. **영구 매진 30/30 → 0/30**
- **정산 스마트 컨트랙트**: 분배 규칙과 정산 확정 로직, 테스트
- `Java` `Spring Boot 3.5` `JPA` `MySQL` `Redis (Lua)` `Solidity` `Hardhat` `Kaia`

#### 도담 <sub>2026.07 ~ 2026.08 · 6명</sub>

- **알림**: FCM 푸시 발송, 기기 토큰 암호화. 사라지던 알림을 수정해 **저장 0/200 → 200/200**
- **리포트**: 실기기 검증으로 생성 장애 수정. **완료 0/20 → 20/20**
- **보호자 계정**: 잠기지 않던 PIN 수정. **허용 오답 9,999회 → 25회**
- **통합 테스트 84개 추가**, 찾은 결함 9건을 담당자별 문서로 전달
- `Java 21` `Spring Boot 3.5` `JPA` `MySQL` `Redis` `FastAPI` `JUnit 5` `Testcontainers`

### Side Projects

| 프로젝트 | 설명 | Stack |
|---|---|---|
| **Agent Dashboard** | 여러 AI 코딩 에이전트가 지금 무엇을 하는지 실시간으로 보는 로컬 현황판. 테스트 270개 | Python (표준 라이브러리) · Vanilla JS |
| **Jira 챗봇** | 메신저에서 말로 Jira 이슈를 조회·수정·생성하는 팀 공용 봇 | Cloudflare Workers · TypeScript · Gemini function calling |

### Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Test**

![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-17A6B2?style=flat-square)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

**Frontend · Blockchain**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)

**Infra · Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

**AI**

![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-000000?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-4B5563?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini%20function%20calling-4285F4?style=flat-square)

### Awards · Certificates

| 구분 | 내용 |
|---|---|
| 2026.11 | SSAFY 자율 프로젝트 대전 2반 1등 · 전시 발표회 발표 부문 2등 (preface) |
| 2026.08 | SSAFY 웹·모바일 팀 프로젝트 우수상 (도담) |
| 2026.06 | SSAFY 1학기 성적 우수상 |
| 자격 | 정보처리기사 · SQLD · ADsP · SW 역량테스트 A형 |
| 어학 | TOEIC 925 · TOEIC Speaking AM |

### Contact

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mingeunoh5312@gmail.com)
[![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)](https://www.notion.so/SSAFY-15-2e54ceb880c58030944dc47f292eba79)
