Welcome to the tamate wiki!

# 構想メモ
* DB管理を楽にする
 * DBとSpreadSheetで管理されているマスターデータの差異をなくす、もしくは解消を楽に
* SpreadSheetで管理されているマスターデータ管理
 * 具体的なアイディアはない
 * データの関係性を管理したい（relation機能、blueprint機能の提供）
 * 履歴が見れれば便利という意見を見かけるが本当か？
* 原則MySQL対応を優先するが、他環境でも対応できるように拡張

# マイルストーン
* スプレッドシートとDatabaseからSQLファイルもしくはカスタムフォーマット形式でデータを出力する
* 出力されたファイルから差分データの出力
* CUIベースのプラグインとして作成→アプリケーションに昇華

# tamate の機能

- datasource にある表形式のデータを統一の rows/column objectで取得することができる
- datasource の表の column 定義を統一の schema object で取得することができる
- rows を特定形式で dump できる (dumper)
- 複数 datasource の schema または データの差分を取ることができる (differ)