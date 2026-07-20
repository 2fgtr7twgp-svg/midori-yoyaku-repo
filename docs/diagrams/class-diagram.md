# クラス図（データモデル）

UC01（診察予約をする）を中心とした、みどりの予約サービスの主要なデータモデル。
GitHub上でこのファイルを開くと、下記は図として描画される。

```mermaid
classDiagram
  class Patient {
    +patientId
    +name
    +birthDate
    +phone
  }
  class Reservation {
    +reservationId
    +status
    +createdAt
  }
  class TimeSlot {
    +slotId
    +startTime
    +endTime
    +isAvailable
  }
  class Department {
    +departmentId
    +name
  }
  class Doctor {
    +doctorId
    +name
  }
  class Hospital {
    +hospitalId
    +name
  }
  class Notification {
    +notificationId
    +type
    +sentAt
  }
  class CalendarEvent {
    +eventId
    +date
    +title
  }
  Patient "1" --> "many" Reservation : makes
  Reservation "many" --> "1" TimeSlot : reserves
  TimeSlot "many" --> "1" Doctor : belongs to
  Doctor "many" --> "1" Department : works in
  Department "many" --> "1" Hospital : part of
  Reservation "1" --> "many" Notification : triggers
  Patient "1" --> "many" CalendarEvent : syncs (連携時のみ・読み取り専用)
```

## 補足

- `CalendarEvent` は患者の既存カレンダー（外部連携）に存在する予定で、
  予約日時との重複判定にのみ使う読み取り専用データ。本システムのDBには
  複製・保存しない想定。
- `Notification` の `type` には `予約完了` `前日リマインド` などが入る。
- 待ち時間の計算（UC04）は `TimeSlot` の予約数と、`Doctor` ごとの
  平均診察時間から算出する想定（詳細は [spec.md](../spec.md) 参照）。
