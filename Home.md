Welcome to the tamate wiki!


# tamate の機能

- datasource にある表形式のデータを統一の rows/column objectで取得することができる
- datasource の表の column 定義を統一の schema object で取得することができる
- rows を特定形式で dump できる (dumper)
- 複数 datasource の schema または データの差分を取ることができる (differ)

# データ構造について

tamateではデータを扱う際、次のようにデータへアクセスする

```
Datasource
  DatasourceConfig
  Tables
    Schema
      Columns
      ...
    Rows
      Values
```

## Datasource

* CSV, SQL, Spreadsheetといった特定のデータが保存されている場所を指す
* 1つのDatasourceには1つのDatasourceConfig（接続先情報）とn個のTableを保持する

## Table

* 特定のまとまったデータ群
  * RDMBでいうテーブルをイメージしてもらえばいい
* 1つのTableに対して0もしくは1個のSchemaとn個のRowsを保持する

## Schema

## Rows