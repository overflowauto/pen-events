# pen-events

万年筆・文具関連のイベント予定を、Xや公式サイトから集めて JSON にまとめた**試験運用**のデータです。
Pen Atelier のサイトが、再デプロイなしで「開催中・これから開催のイベント」を表示するために使います。サイト側はこのファイルを読み込んで表示するだけで済みます。

## 取得URL

- JSON: https://raw.githubusercontent.com/overflowauto/pen-events/main/events.json
- RSS 2.0: https://raw.githubusercontent.com/overflowauto/pen-events/main/feed.xml

認証は不要で、ブラウザから直接 `fetch` できます(CORS 許可)。
raw のレスポンスは GitHub 側でキャッシュされ、更新が反映されるまで数分(最大5分程度)かかることがあります。

## events.json の形式

```json
{
  "updated_at": "2026-12-14T00:30:00+09:00",
  "events": [
    {
      "id": "bungujoshi-2026",
      "title": "文具女子博2026",
      "start": "2026-12-16",
      "end": "2026-12-20",
      "place": "パシフィコ横浜 展示ホールC・D(神奈川・横浜)",
      "country": "JP",
      "type": "event",
      "url": "https://bungujoshi.com/event/bungujoshi2026/",
      "source_url": "https://x.com/...",
      "note": "短い補足"
    }
  ]
}
```

| フィールド | 内容 |
| --- | --- |
| `updated_at` | データの最終更新日時(ISO 8601、日本時間) |
| `id` | イベントごとに一意なID(英数字とハイフン)。表示のキーに使えます |
| `title` | イベント名 |
| `start` | 開始日(`YYYY-MM-DD`、日本時間の日付) |
| `end` | 終了日(`YYYY-MM-DD`)。1日だけなら start と同じ |
| `place` | 会場・都市。オンラインのときは「オンライン」 |
| `country` | 国コード(JP, KR, TR, IT, DE, GB など) |
| `type` | `event`(展示・即売会など) / `release`(発売・先行販売) / `workshop`(インク工房など) / `clinic`(ペンクリニック) / `sale`(販売イベント) |
| `url` | 公式ページなど、いちばん信頼できるURL |
| `source_url` | 元になったXの投稿URL。なければ `null` |
| `note` | 短い日本語の補足。なければ空文字 |

## サイト側での使い方

- 日付が確認できたものだけを載せています。
- 終了したイベントは定期的に外しますが、取りこぼしても表示に支障がないよう、サイト側でも **`end` が今日以降のものだけ**に絞り、**`start` の昇順**に並べてください。
- 「今日」は日本時間で判定してください。

```js
const URL = "https://raw.githubusercontent.com/overflowauto/pen-events/main/events.json";

const today = new Date().toLocaleDateString("sv-SE", { timeZone: "Asia/Tokyo" }); // YYYY-MM-DD
const res = await fetch(URL);
const data = await res.json();
const upcoming = data.events
  .filter((e) => e.end >= today)
  .sort((a, b) => a.start.localeCompare(b.start));
```

## 更新について

イベントの追加・削除は不定期に行います(試験運用中)。
日程や会場は変更されることがあるため、参加前に必ず `url` の公式情報をご確認ください。
