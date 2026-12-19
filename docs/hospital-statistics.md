# 병원별 환자 통계에서 기간과 빈 구간 처리하기

[SSAIREN](https://github.com/Pong0882/SSAIREN)의 환자 통계 API를 개발하면서 화면의 조회 날짜와 SQL에서 비교할 시각을 구분했습니다.

## 마지막 날을 포함하는 범위

11월 1일부터 11월 30일까지 조회하면 시작 시각은 11월 1일 0시, 종료 경계는 12월 1일 0시입니다. 종료일에 하루를 더한 자정을 제외하면 마지막 날의 초 단위 이하 시간을 따로 계산할 필요가 없습니다.

```sql
AND hs.response_at >= :startDateTime
AND hs.response_at < :endDateTime
```

대상 병원의 수용 승인 및 도착 기록을 응답 시각 기준으로 조회하고, 환자 정보와 연결해 성별, 연령대, 의식 상태별 건수를 집계합니다.

## 0건인 연령대가 사라지지 않도록

20대 두 명과 40대 한 명이 조회된 경우 SQL 결과에는 30대 행이 없습니다. 서비스에서 0~9세부터 80세 이상까지 아홉 구간에 0을 채워 두고 집계된 값만 덮어씁니다.

| 연령대 예시 | SQL 결과 | API 응답 |
| --- | --- | --- |
| 20–29 | 2 | 2 |
| 30–39 | 행 없음 | 0 |
| 40–49 | 1 | 1 |

팀의 단위 테스트는 저장소가 빈 목록을 반환해도 응답에 아홉 개의 연령대 키가 모두 존재하는지 확인합니다.

[서비스 처리](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/domain/hospital/service/HospitalStatisticsService.java#L159-L254) / [집계 쿼리](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/domain/hospital/repository/HospitalSelectionRepository.java#L309-L332) / [팀 테스트](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/test/java/com/ssairen/domain/hospital/service/HospitalStatisticsServiceTest.java#L215-L242)
