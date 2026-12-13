# ライブ手帖

行ったライブ・コンサートの思い出を残して、あとから見返してアガるための自分用サイト。スマホで使う前提。

- 公開: https://ykdtmnhnddsbba-jj.github.io/live-techo/
- 記録できること: 公演名・アーティスト・日付・開演・会場・座席・一緒に行った人・テンション（🔥1〜5）・セトリ・写真（何枚でも）・ジャケット画像・感想・グッズ・URL
- 見返す画面: 写真が大きく出るタイムライン（年ごと）、次のライブのカウントダウン、「○年前の今日」、アーティスト別の回数、きろく（本数・よく行った会場・何度も聴いた曲）
- ライブのページ: セトリの ▶ で30秒試聴（iTunes Search API）、☆ でお気に入りの曲
- データ: localStorage `livedb.v1` ＋ Google Drive `live-db.json`（共通ライブラリ `../portal/lib/techo-google.js` で同期）
- 写真: 端末の IndexedDB `live-techo` ＋ Google Drive `live-techo-<id>.jpg`（長辺1800pxに縮めて保存）。JSON には写真のIDだけ入る

- まとめて入れる: `#import=<JSON を deflate-raw → base64url>` を付けたURLを開くと、その記録をまぜて取り込む（2回開いても重複しない）

## データ形式（live-db.json）
```
{ "_readme": "...", "schema_version": 1,
  "lives": { "<id>": { id, title, artist, date, start, venue, seat, with, fire, setlist, best[], photos[{id,drive_id}], cover, art, memo, goods, url, created_at, updated_at, deleted } } }
```
- setlist は1行1曲。「-- アンコール --」「【EN】」のような行は見出し。「1.」「M1」などの番号は表示時に外す
