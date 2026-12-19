# 토큰 재발급과 로그아웃의 조회 방향

[SSAIREN](https://github.com/Pong0882/SSAIREN)에서 구급대원과 병원의 인증 및 권한 관리를 맡았습니다. Redis 키를 정할 때 두 요청에서 각각 어떤 값을 알고 있는지부터 정리했습니다.

| 요청 | 시작할 때 아는 값 | Redis 키 | 조회 결과 |
| --- | --- | --- | --- |
| 재발급 | Refresh Token | `token_to_user:{token}` | 사용자 ID, 유형, 이름, 권한 |
| 로그아웃 | 사용자 ID와 유형 | `refresh_token:{userId}:{userType}` | 폐기할 Refresh Token |

## 재발급할 때 DB를 읽는 지점

1. 전달받은 토큰으로 Redis에서 사용자 정보를 찾습니다.
2. 권한 문자열을 Spring Security의 권한 목록으로 변환해 새 Access Token을 생성합니다.
3. 구급대원이면 구급대원 저장소, 병원이면 병원 저장소에서 상세 정보를 읽어 응답에 포함합니다.

토큰 생성은 Redis에 저장해 둔 정보로 처리합니다. 상세 응답까지 만드는 전체 요청에는 DB 조회가 남아 있습니다.

## 두 키의 수명

두 키에는 같은 유효기간을 설정했습니다. 로그아웃할 때는 사용자 키에서 토큰을 먼저 얻고, 사용자 키와 해당 토큰의 역방향 키를 삭제합니다.

두 번의 저장은 별도 연산입니다. 한쪽만 반영되는 상황과 권한 변경 후 기존 정보가 남는 상황은 추가로 검증할 부분입니다. 팀 테스트에는 토큰이 있는 경우와 없는 경우의 삭제 호출을 각각 확인하는 케이스가 있습니다.

[재발급 흐름](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/global/security/service/AuthService.java#L154-L201) / [두 키 저장](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/global/security/service/RefreshTokenService.java#L41-L75) / [키 삭제](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/main/java/com/ssairen/global/security/service/RefreshTokenService.java#L140-L157) / [팀 테스트](https://github.com/Pong0882/SSAIREN/blob/master/BE/SSAIREN/src/test/java/com/ssairen/global/security/service/RefreshTokenServiceTest.java#L238-L265)
