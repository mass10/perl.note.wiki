##環境


##CPAN モジュールをインストールする際に、依存関係も(自動で)解決したい

cpan の設定を変更することで自動的にデフォルト設定に従わせることが可能

```
# cpan
```


```
cpan> o conf prerequisites_policy follow
cpan> o commit
cpan> quit
```


