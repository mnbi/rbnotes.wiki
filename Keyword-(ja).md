## キーワード

`list`、`pick` および `show` コマンドでは引数として以下のキーワードが利用できます
(`show` コマンドは 0.4.17 以降で利用可能)。

| keyword | meaning | version |
|:---- |:---- |:---- |
| today | 今日、作成したメモ | |
| to | `today` の省略形 | |
| yesterday | 昨日、作成したメモ | |
| ye | `yesterday` の省略形 | |
| this_week | 今週、作成したメモ | |
| tw | `this_week` の省略形 | |
| last_week | 先週、作成したメモ | |
| lw | `last_week` の省略形 | |
| this_month | 今月、作成したメモ | 0.4.12 以降 |
| tm | `this_month` の省略形 | |
| last_month | 先月、作成したメモ | 0.4.12 以降 |
| lm | `last_month` の省略形 | |
| all | 全てのメモ | 0.4.16 以降 |
| recent | 最近作成したメモ | 0.4.20 以降 |
| re | `recent` の省略形 | |

使用例: (今日、書いたメモの一覧を表示する)

``` shell
rbnotes list to
```

`list` コマンドは複数の引数を受け付けるので、キーワードも複数指定することができます。
例えば、以下のようにして、昨日と先週に書いたメモの一覧を表示できます。

``` shell
rbnotes list ye lw
```

通常の時刻印(タイムスタンプ)のパターンと混在させることもできます。

``` shell
rbnotes list tw 202011
```