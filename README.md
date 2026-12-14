<h1 align="center">박정현 | Backend Developer</h1>
<p align="center"><strong>Java & Spring Boot</strong> | 안정적인 서비스 구조를 고민하는 개발자</p>

<p align="center">
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#education--certifications">Education</a> ·
  <a href="https://github.com/hinoky4693/Algorithm">Algorithm</a>
</p>

서비스의 데이터 흐름을 이해하고, 실패 상황까지 고려한 구조를 만드는 데 관심이 있습니다. 인증과 권한 관리, 파일 전송, 채팅방 설계를 경험하며 기존 코드의 문제를 찾아 개선해 왔습니다.

---

## Tech Stack

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-334155?style=for-the-badge"/>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img alt="Spring Security" src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
  <br/>
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

| 영역 | 사용 경험 |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, JPA, MyBatis, REST API, WebSocket |
| Data | MySQL, PostgreSQL, Oracle, Redis |
| Infrastructure | Docker, AWS EC2, Nginx, Jenkins |
| Additional | Kotlin, Android, React, TypeScript, Vue.js |

---

## Featured Projects

### 01. [SSAIREN](https://github.com/Pong0882/SSAIREN)
**AI 기반 응급의료 지원 플랫폼** · SSAFY 팀 프로젝트

구급대원의 현장 기록과 병원의 환자 인계를 지원하는 서비스입니다. 백엔드 인증 및 인가와 바디캠 영상 처리 기능을 중심으로 개발했습니다.

- Spring Security와 JWT 기반 인증 및 사용자 유형별 권한 관리
- Refresh Token 저장 방식을 DB에서 Redis로 변경하고, 재발급 시 불필요한 사용자 정보 DB 조회 제거
- CameraX 기반 분할 녹화, 파일별 업로드 및 미전송 파일 재업로드
- 병원 통계 API 및 웹 화면 개발 참여

**Code & Contributions**  
[Redis 전환](https://github.com/Pong0882/SSAIREN/commit/8cf82950b62c410c56aa6e6a3739be602c0a86bf) · [재발급 로직 개선](https://github.com/Pong0882/SSAIREN/commit/b14c65130da0a0a251b6f308386443bf4daa89f1) · [바디캠 구현](https://github.com/Pong0882/SSAIREN/commit/bb070587dc5e5ee07040aa7c37596bfa3378edf3) · [Android 보조 모듈](https://github.com/hinoky4693/SSAIREN_module)

<br/>

### 02. [Udong](https://github.com/hinoky4693/Udong-Portfolio)
**동아리 운영 및 커뮤니케이션 플랫폼** · SSAFY 팀 프로젝트

동아리와 행사별로 구성원이 소통하고 운영에 참여할 수 있는 서비스입니다.

- GLOBAL / EVENT 채팅방 초기 설계, 복합 유니크 제약조건 적용
- 채팅방 중복 생성 확인 및 생성자 자동 멤버 등록
- 공유 캘린더 개발 및 API 연동, 행사 참여 후 채팅방 이동 기능 구현

**Repository**  
[Udong-Portfolio](https://github.com/hinoky4693/Udong-Portfolio) — 팀원 동의하에 정리한 공개용 프로젝트 저장소입니다. 원본 팀 저장소는 비공개로 유지합니다.

<br/>

### 03. DowaDream
**MSA 기반 심부름 대행 플랫폼** · KOSTA 팀 프로젝트

고객센터 서버를 담당하며 공지사항, FAQ, 문의 및 답변 기능을 개발했습니다.

- 고객센터 REST API 설계 및 구현
- HTTP Method와 공통 요청 경로 정리
- Spring Cloud Gateway와 Eureka 기반 서비스 연동 경험

**Repositories**  
[CustomerCare](https://github.com/hinoky4693/CustomerCare) · [Gateway](https://github.com/hinoky4693/GateWayServer) · [Eureka](https://github.com/hinoky4693/EurekaServer)

<br/>

### Additional Projects & Practice

| Repository | Description |
| --- | --- |
| [SSAIREN_module](https://github.com/hinoky4693/SSAIREN_module) | SSAIREN 연동 검증을 위한 Android 영상 녹화 및 오디오 스트리밍 테스트 모듈 |
| [ChangeOfBite](https://github.com/hinoky4693/ChangeOfBite) | 식단 기록 및 추천을 목표로 한 Spring Boot / Vue 기반 팀 프로젝트 |
| [SweetHome](https://github.com/hinoky4693/SweetHome) | 지역 추천 및 커뮤니티 서비스. 게시판과 관리자 기능 담당 |
| [Algorithm](https://github.com/hinoky4693/Algorithm) | Java와 SQL 중심의 알고리즘 문제 풀이 및 학습 기록 |

---

## Education & Certifications

| 구분 | 내용 |
| --- | --- |
| 2025 | SSAFY Java 과정 (1,620시간) |
| 2024 | KOSTA 클라우드 네이티브 애플리케이션 과정 (800시간) |
| Awards | SSAFY 프로젝트 우수상(1등), 우수상(2등), KOSTA 우수훈련생상 |
| Certificates | 정보처리기사, SQLD |

