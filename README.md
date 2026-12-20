# 박정현 | Java 백엔드 개발자

Java와 Spring Boot로 회원 인증과 병원별 통계 API를 개발했습니다. 동아리 운영 서비스에서는 채팅방 중복 생성을 막기 위한 데이터 모델을 설계하고, 공유 캘린더에서 행사 참여 후 해당 채팅방으로 바로 이동할 수 있도록 연결했습니다.

**[백엔드 프로젝트 모음 PDF 6쪽](https://github.com/hinoky4693/hinoky4693/blob/main/portfolio/backend-portfolio.pdf)**　 /　 [알고리즘과 SQL 풀이](https://github.com/hinoky4693/Algorithm)

## 설계와 검증 기록

| 프로젝트 | 구현과 설계 기록 | 코드 |
| --- | --- | --- |
| SSAIREN | [바디캠 영상 중 전송에 실패한 파일만 다시 보내기](https://github.com/hinoky4693/hinoky4693/blob/main/docs/video-upload-retry.md) | [Kotlin 전송 처리](https://github.com/Pong0882/SSAIREN/blob/master/FE/ssairen_app/app/src/main/java/com/example/ssairen_app/service/VideoRecordingService.kt#L413-L455) |
| SSAIREN | [토큰 재발급과 로그아웃에 서로 다른 조회 기준을 둔 이유](https://github.com/hinoky4693/hinoky4693/blob/main/docs/redis-token-management.md) | [인증 서비스](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/global/security/service/AuthService.java#L154-L201) |
| SSAIREN | [조회 기간에 수용 기록이 없는 연령대도 0건으로 표시하기](https://github.com/hinoky4693/hinoky4693/blob/main/docs/hospital-statistics.md) | [집계 SQL](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/domain/hospital/repository/HospitalSelectionRepository.java#L309-L332) |
| Udong | [행사마다 채팅방을 하나만 두는 방법과 검증 결과](https://github.com/hinoky4693/hinoky4693/blob/main/docs/chatroom-unique-constraint.md) | [채팅방 모델](https://github.com/hinoky4693/Udong-Portfolio/blob/main/backend/business/src/main/java/com/udong/backend/chat/entity/ChatRoom.java#L18-L66) |

## 프로젝트별 담당 업무

### [SSAIREN](https://github.com/Pong0882/SSAIREN) | 응급의료 정보 전달 플랫폼

2025.10 – 11 / SSAFY 6인 팀

- 구급대원과 병원의 인증 및 접근 권한을 분리하고 Redis에 토큰과 재발급용 인증 정보를 저장했습니다.
- [Java 테스트 앱](https://github.com/hinoky4693/SSAIREN_module)으로 촬영과 오디오 전송을 확인하고, Kotlin 기반 팀 앱에서 영상 분할 녹화와 파일별 업로드를 구현했습니다.
- 환자 및 재난 유형별 통계 API와 병원 웹의 환자 목록 및 수용 요청 확인 기능 일부를 개발했습니다.

### [Udong](https://github.com/hinoky4693/Udong-Portfolio) | 동아리 운영 서비스

2025.08 – 09 / SSAFY 6인 팀

- 동아리 전체 채팅방과 행사 채팅방의 초기 모델 및 생성 로직을 설계했습니다.
- 공유 캘린더를 개발하고 [행사 참여 응답의 방 ID](https://github.com/hinoky4693/Udong-Portfolio/blob/main/frontend/src/pages/Calendar.tsx#L291-L319)를 이용해 사용자가 해당 채팅방으로 이동할 수 있게 했습니다.

### KOSTA 팀 프로젝트

| 프로젝트 | 담당 업무 | 구현 코드 |
| --- | --- | --- |
| [DowaDream](https://github.com/hinoky4693/CustomerCare) | 공지사항, FAQ, 문의와 답변 API 개발 및 [Gateway 연동](https://github.com/hinoky4693/GateWayServer) | [답변 등록 조건](https://github.com/hinoky4693/CustomerCare/blob/main/src/main/java/com/dowadream/customercare/serviceImpl/InquiryServiceImpl.java#L120-L180) |
| [SweetHome](https://github.com/hinoky4693/SweetHome) | 커뮤니티 게시판, 댓글 및 관리자 기능 개발 | [Oracle 페이지 조회](https://github.com/hinoky4693/SweetHome/blob/main/spring_team_prj/src/main/resources/mapper/board-map.xml#L45-L56) |

[ChangeOfBite](https://github.com/hinoky4693/ChangeOfBite)에서는 Spring Boot와 Vue를 사용한 식단 관리 팀 프로젝트의 전체 구성을 볼 수 있습니다.

## 사용 기술

| 분야 | 기술 |
| --- | --- |
| 백엔드 | Java, Spring Boot, Spring Security, JPA, MyBatis, WebSocket |
| 데이터 | MySQL, PostgreSQL, Oracle, Redis |
| 배포 및 협업 | Docker, AWS EC2, Nginx, Jenkins, Git, Jira |
| 모바일 및 웹 | Kotlin, Android, React, TypeScript, Vue.js |

## 교육과 수상

- **SSAFY 13기** / 2025.01 – 2025.12 / Java 과정 1,620시간 / 프로젝트 우수상(1등) 1회, 우수상(2등) 1회
- **KOSTA** / 2024 / 클라우드 네이티브 애플리케이션 과정 800시간 / 우수훈련생상, 프로젝트 우수상 1회

**자격증**　정보처리기사, SQLD
