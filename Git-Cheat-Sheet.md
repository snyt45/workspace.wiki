## add
```sh
# 特定の変更をaddする
git add -p

# 全て取り消し
git reset HEAD

# ファイル指定して取り消し
git reset HEAD [ファイルパス]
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
# pick db17330d コミット1
# pick 565d7376 コミット2 <- この行を削除
```