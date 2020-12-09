## 使用例

### 現在の時刻でメモを作成する

``` shell
rbnotes add
```

### 昨日、書いたメモの一覧を表示する

``` shell
rbnotes list ye
```

`list` コマンドではいくつかの[キーワード](Keyword-(ja))を利用することができます。

### 今週、書いたメモの一覧を表示し、その内からひとつ選んで内容を表示する

``` shell
rbnotes pick tw | rbnotes show
```

`pick` コマンドは `fzf` のような picker プログラムを利用します。利用したい picker を設定ファイルで指定してください。

``` yaml
:picker: `fzf`
```