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
      "prefecture": "神奈川県",
      "region": "関東",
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
| `prefecture` | 会場のある都道府県名(「東京都」「大阪府」「北海道」「神奈川県」など)。`country` が JP 以外のとき、オンライン開催、会場のない発売情報、都道府県を確認できないときは `null` |
| `region` | `prefecture` から決まる地方区分。次の8つのいずれか。`prefecture` が `null` のときは `null` |
| `type` | `event`(展示・即売会など) / `release`(発売・先行販売) / `workshop`(インク工房など) / `clinic`(ペンクリニック) / `sale`(販売イベント) |
| `url` | 公式ページなど、いちばん信頼できるURL |
| `source_url` | 元になったXの投稿URL。なければ `null` |
| `note` | 短い日本語の補足。なければ空文字 |

### `region` の地方区分(8区分)

| `region` | 含まれる都道府県 |
| --- | --- |
| `北海道` | 北海道 |
| `東北` | 青森県、岩手県、宮城県、秋田県、山形県、福島県 |
| `関東` | 茨城県、栃木県、群馬県、埼玉県、千葉県、東京都、神奈川県 |
| `中部` | 新潟県、富山県、石川県、福井県、山梨県、長野県、岐阜県、静岡県、愛知県 |
| `関西` | 三重県、滋賀県、京都府、大阪府、兵庫県、奈良県、和歌山県 |
| `中国` | 鳥取県、島根県、岡山県、広島県、山口県 |
| `四国` | 徳島県、香川県、愛媛県、高知県 |
| `九州・沖縄` | 福岡県、佐賀県、長崎県、熊本県、大分県、宮崎県、鹿児島県、沖縄県 |

日本国外のイベントや、都道府県が分からないイベントでは、`prefecture` と `region` はどちらも `null` です。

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
