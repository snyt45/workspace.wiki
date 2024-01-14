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