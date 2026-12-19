# 긴 영상을 파일 단위로 나눠 다시 보내기

[SSAIREN](https://github.com/Pong0882/SSAIREN)에서 구급대원의 긴 영상을 한 파일로 보내면 연결이 끝부분에서 끊겨도 전체 파일을 다시 보내야 했습니다. 다시 전송할 데이터의 양을 줄이기 위해 녹화 시점에 파일을 나눴습니다.

## 테스트 앱과 팀 앱의 역할

| 환경 | 구현 |
| --- | --- |
| [Java 테스트 앱](https://github.com/hinoky4693/SSAIREN_module/blob/main/MockMedApp/app/src/main/java/com/example/mockmed/RecordingService.java#L74-L122) | Foreground Service에서 CameraX 녹화와 오디오 스트리밍을 시작하고 종료 |
| [Kotlin 팀 앱](https://github.com/Pong0882/SSAIREN/blob/master/FE/ssairen_app/app/src/main/java/com/example/ssairen_app/service/VideoRecordingService.kt#L378-L401) | 8분 타이머로 현재 녹화를 끝내고 종료 이벤트에서 다음 파일 녹화 시작 |

## 녹화가 끝난 뒤의 파일 상태

같은 촬영 세션에서 파일 네 개가 만들어지고 두 번째 업로드만 실패한 상황을 예로 들었습니다.

| 단계 | 파일 1 | 파일 2 | 파일 3 | 파일 4 |
| --- | --- | --- | --- | --- |
| 업로드 응답 | 성공 | 실패 | 성공 | 성공 |
| 기기 처리 | 삭제 | 유지 | 삭제 | 삭제 |
| 다음 전송 대상 | 제외 | 전송 | 제외 | 제외 |

[파일별 전송 코드](https://github.com/Pong0882/SSAIREN/blob/master/FE/ssairen_app/app/src/main/java/com/example/ssairen_app/service/VideoRecordingService.kt#L413-L455)는 성공 응답을 받은 경우에만 로컬 파일 삭제를 요청합니다. [미전송 영상 처리](https://github.com/Pong0882/SSAIREN/blob/master/FE/ssairen_app/app/src/main/java/com/example/ssairen_app/data/ApiVideoUploader.kt#L159-L211)는 폴더에서 남아 있는 영상을 찾아 다시 전송합니다.

## 서버에 저장됐지만 응답을 받지 못했다면

기기에는 파일이 남으므로 같은 파일을 다시 보낼 수 있습니다. 이 경우까지 구분하려면 촬영 세션과 파일 식별자를 기준으로 서버 수신 내역과 대조하는 처리가 필요합니다. 위 표는 처리 흐름을 설명한 예시이며 실측 결과는 아닙니다.
