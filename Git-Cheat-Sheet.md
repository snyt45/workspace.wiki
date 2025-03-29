## add
```sh
# 特定の変更をaddする
git add -p

# addを全て取り消し（ファイルは作業ツリーに残る）
git reset HEAD

# addをファイル指定して取り消し（ファイルは作業ツリーに残る）
git reset HEAD [ファイルパス]

# 指定したファイル/ディレクトリの変更内容自体取り消し（ファイルは作業ツリーからなくなる）
git checkout -- <ファイル名>
git checkout -- <ディレクトリ名>

# 全てのファイルの変更内容自体取り消し（ファイルは作業ツリーからなくなる）
git checkout -- .
```

## diff

```sh
# addしたファイルの差分
git diff --cached
git diff --staged
```

## fixup

```sh
git add [ファイル名]
git commit --fixup [対象のコミットハッシュ]
# 例：git rebase -i --autosquash HEAD~3
git rebase -i --autosquash [引数]
```

## show

```sh
# 特定のコミットの変更内容を確認する
git show [コミットハッシュ]
```

## rebase
### 過去のコミットを修正する

```sh
git rebase -i HEAD~3
# 該当のコミットを e にして、wq
# 該当のコミット後の状態になるので、リセットしてコミットし直す
git reset --soft HEAD^
git commit
git rebase --continue
```

### 過去のコミットを削除する

```sh
git rebase -i HEAD~3
# 該当のコミットの行を削除して、wq
```

## 未追跡ファイル削除

```sh
# 未追跡ファイルの削除（削除時に確認）
git clean -n
git clean -n [削除するファイル名]

# 未追跡ファイルの削除
git clean -f [削除するファイル名]
```

## 過去のコミット削除
```sh
# 例：git rebase -i HEAD~2
git rebase -i <引数>
# エディタが立ち上がるので削除したいコミットの行を削除し保存する
# 例：
# pick db17330d コミット2
# pick 565d7376 コミット1 <- この行を削除
```