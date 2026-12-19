# 동아리와 행사에 채팅방을 하나씩만 두기

[Udong](https://github.com/hinoky4693/Udong-Portfolio)에서 초기 채팅방 모델과 생성 로직을 설계했습니다. 동아리와 행사는 별도 테이블에서 ID를 발급합니다. 동아리 17번과 행사 17번은 다른 방이 필요하지만, 같은 행사 17번의 두 번째 방은 막아야 합니다.

## 조회와 저장에서 확인하는 조건

[생성 서비스](https://github.com/hinoky4693/Udong-Portfolio/blob/main/backend/business/src/main/java/com/udong/backend/chat/service/ChatRoomService.java#L44-L73)는 같은 유형과 대상 ID의 방이 있는지 먼저 확인합니다. 동시에 들어온 두 요청이 모두 사전 조회를 통과할 수 있으므로 [JPA 엔티티](https://github.com/hinoky4693/Udong-Portfolio/blob/main/backend/business/src/main/java/com/udong/backend/chat/entity/ChatRoom.java#L18-L66)에도 아래 조건을 선언했습니다.

```java
@UniqueConstraint(
    name = "uk_room_type_target",
    columnNames = {"type", "target_id"}
)
```

## 제약조건 재현

포트폴리오 제작 과정에서 SQLite 임시 테이블에 두 열만 옮겨 동일한 순서로 한 행씩 삽입했습니다. 제약이 없는 테이블과 비교한 결과입니다.

| 입력 순서 | 유형 | 대상 ID | 제약 없음 | 복합 유니크 적용 |
| --- | --- | --- | --- | --- |
| 1 | GLOBAL | 17 | 저장 | 저장 |
| 2 | EVENT | 17 | 저장 | 저장 |
| 3 | EVENT | 17 | 저장 | 중복 거부 |
| 4 | EVENT | 18 | 저장 | 저장 |

각 삽입문을 개별 실행하면 세 번째 문장에서 중복 오류가 발생합니다. 아래는 재현용 SQL입니다.

```sql
CREATE TABLE chat_rooms (
    type TEXT NOT NULL,
    target_id INTEGER NOT NULL,
    UNIQUE (type, target_id)
);
INSERT INTO chat_rooms VALUES ('GLOBAL', 17);
INSERT INTO chat_rooms VALUES ('EVENT', 17);
INSERT INTO chat_rooms VALUES ('EVENT', 17);
INSERT INTO chat_rooms VALUES ('EVENT', 18);
```

이 결과는 유니크 제약의 순차 삽입 동작에 한정됩니다. 프로젝트의 MySQL 환경에서 동시 요청과 예외 응답은 검증하지 않았습니다.

## 행사 참여 이후 화면 연결

[공유 캘린더](https://github.com/hinoky4693/Udong-Portfolio/blob/main/frontend/src/pages/Calendar.tsx#L291-L319)에서 참여 응답의 roomId를 받아 임시 저장합니다. 사용자가 이동을 선택하면 [채팅 화면](https://github.com/hinoky4693/Udong-Portfolio/blob/main/frontend/src/pages/Chat.tsx#L334-L360)에서 목록을 받은 후 해당 ID의 방을 선택하고 임시 값을 지웁니다.
