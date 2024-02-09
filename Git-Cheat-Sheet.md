# diff
- インデックスとワークツリーを比較する
  - `git diff`
- コミット間を比較する
  - `git diff [コミット]..[コミット]`
- HEADとインデックスを比較する
  - `git diff --staged`, `git diff --cached`

# difftool
- 差分をvimdiffで表示する
  - `git difftool --tool=vimdiff`
- 差分をvimdiffで表示する（プロンプトなし）
  - `git difftool --tool=vimdiff --no-prompt`

# reset

# branch
- 現在あるブランチを確認
  - `git branch`
- リモートリポジトリのブランチも含めて確認
  - `git branch -a`

# checkout
- ファイルをインデックスの状態に戻す（addしていたらaddしている状態、addしていなければHEADの状態）
  - `git checkout -- [ファイル名]`

# rebase
## fixup
1. 修正したものをaddする
2. `git commit —fixup [マージ先コミット]`でfixupコミットを作成する
3. `git rebase -i —-autosquash HEAD~n`でまとめたいコミットの下にfixupコミットがきていることを確認してエディタを閉じる

## 対象のコミットメッセージを変更する
参考：https://docs.github.com/ja/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/changing-a-commit-message

1. `git rebase -i HEAD~2`
2. 該当コミットの`pick`を`reword`に変更してエディタを閉じる
3. コミットファイルが開くのメッセージを変更してエディタを閉じる
4. `git push -f`する

## edit
https://qiita.com/y_ito/items/549705bef98ca7f7a2fc