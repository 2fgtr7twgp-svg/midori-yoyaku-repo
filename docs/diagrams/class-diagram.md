# クラス図（データモデル）

「みどりの予約」プロトタイプの最新データモデル。GitHub上でこのファイルを
開くと、下記はMermaid図として描画される。

```mermaid
classDiagram
  class Patient {
    +patientId
    +name
    +birthDate
    +phone
  }
  class Reservation {
    +id
    +dept
    +hospital
    +date
    +time
    +slot
    +hasCheckedIn
    +prepItems[]
  }
  class Hospital {
    +name
    +depts[]
    +distance
    +wait
    +amTime
    +pmTime
    +parking
    +cashOnly
  }
  class Department {
    +name
  }
  class KakaritsukeSetting {
    +dept
    +hospitalName
  }
  class Notification {
    +title
    +body
    +time
    +unread
  }
  class CalendarEvent {
    +date
    +title
  }

  Patient "1" --> "many" Reservation : makes
  Reservation "many" --> "1" Hospital : booked at
  Reservation "many" --> "1" Department : for
  Hospital "many" --> "many" Department : offers
  Patient "1" --> "many" KakaritsukeSetting : sets (1 per dept)
  KakaritsukeSetting "many" --> "1" Hospital : points to
  Patient "1" --> "many" Notification : receives
  Reservation "1" --> "many" Notification : triggers
  Patient "1" --> "many" CalendarEvent : syncs (連携時のみ・読み取り専用)
```

## 補足

- `Reservation` は患者ごとに**複数件を配列で保持**する（同時に複数の
  診療科・病院への予約が存在できる）。これにより「予約一覧」機能と、
  「同日・時間帯の重複チェック」の両方が成立する。
- `Hospital.depts[]` により、1つの病院が複数の診療科を提供できる
  （総合病院）一方、専門クリニックは1〜2診療科に限定できる。
- `prepItems[]` は予約確定時点のスナップショットであり、後から
  ルールが変わっても過去の予約内容には影響しない。
- `KakaritsukeSetting` は診療科ごとに1件（未設定も可）。病院比較画面の
  並び順（かかりつけ優先）に使われる。
- `CalendarEvent` は患者の既存カレンダー（外部連携）に存在する予定で、
  予約日時との重複判定にのみ使う読み取り専用データ。本システムのDBには
  複製・保存しない想定。
- 待ち時間の計算（UC04）は、`Reservation` の予約件数と平均診察時間から
  算出する想定（詳細は [spec.md](../spec.md) 参照）。
