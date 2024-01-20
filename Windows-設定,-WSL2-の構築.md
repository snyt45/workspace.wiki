## Windowsの設定

### 壁紙

- 設定（`Win + I`）を開く > 個人用設定 > テーマ > ダークテーマ

### セキュリティソフト
- マカフィーリブセーフはWindowsのアプリからアンインストールする

## ソフトウェアインストール（手動）

- Google日本語入力 ※winget経由だとデフォルト設定ができない
  - https://www.google.co.jp/ime/
- KensingtonWorks
  - https://www.kensington.com/ja-jp/p/%E8%A3%BD%E5%93%81/%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB/%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%83%9C%E3%83%BC%E3%83%AB/slimblade-pro%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%83%9C%E3%83%BC%E3%83%AB3/
- Heptabase
  - https://heptabase.com/
- Ankerwork
  - https://us.ankerwork.com/pages/download-software
- TaskChute Cloud
  - https://taskchute.cloud/users/appdownload
- Immersed
  - https://immersed.com/

## ソフトウェアの設定

### Google日本語入力

- 右下のIMEアイコンを右クリック > プロパティ > 一般
  - スペースの入力
    - 半角

### SlimBlade Pro

- KensingtonWorksで設定する
  - ボタン
    - 左上
      - バック
    - 右上
      - フォワード
  - ポインター
    - デフォルトの速度
      - 加速を有効にする、デフォルトの速度+2

### PowerToys
- FancyZones
  - 各ディスプレイごとに`Win + Shift + @`で設定

### Dropbox
- ファイルの同期方法を選択する > ファイルを`ローカル`に設定する
- PCをバックアップしないで続ける

### Google Chrome
- 規定のアプリに設定
- 各アカウントでサインイン
- 設定 > プライバシーとセキュリティ > 広告プライバシー > 広告のトピック > OFF

### Zoom
- 設定 > ビデオ
  - ミーティングに参加する際、ビデオをオフにする
- 設定 > オーディオ
  - ミーティングの参加時にマイクをミュートに設定
- 設定 > 背景とエフェクト
  - ぼかしに設定

### Snipaste
- 環境設定 > コントロール > グローバルショートカット
  - 「カスタム切り取り」のショートカットを削除
  - 「切り取り」のショートカットを`Shift + F1`に設定

### Slack
- 各アカウントでサインイン

### Visual Studio Code
- 「Get Started with VS Code」 > 「Sync to and from other devices」を選択すると出てくる「Enable Setting Sync」 > 「Sign in & Turn on」 > 「Sign in with GitHub」 > Continue > Visual Studio Codeを開く > Open
  - 設定が同期できたらRestart

## WSL2構築

WSL を更新する。

```
wsl --update
```

Ubuntu をインストールする。

```
wsl --install -d Ubuntu-22.04
```

## WSL2構築後に行う設定

### Docker Desktop
- 設定 > Resources > WSL INTEGRATION > Ubuntuをオン > Apply & Restart
- WSLで`docker -v`が使えることを確認

### フォントのインストール
[GitHub > yuru7/HackGen > Release](https://github.com/yuru7/HackGen/releases/latest) より、`HackGen_NF_vx.x.x.zip` をダウンロードの上、展開し `HackGenConsoleNF-Regular.ttf` をインストールする。

### Windows Terminal

- Windows Terminalの設定を行う。
  - 設定 > 操作(カーソル)
    - 「選択範囲をクリップボードに自動でコピーする」をONにする
  - 設定 > 操作(キーボード)
    - 貼り付けの`Ctrl + V`を削除する ※Vimのキーバインドと被るため
  - プロファイル：規定値
    - 外観
      - テキスト
        - フォントフェイス
          - HackGen Console NF
        - フォントサイズ
          - 11
  - プロファイル： Ubuntu-22.04
    - 全般
      - 名前
        - 「snyt45」に設定
      - 開始ディレクトリ
        - `\\wsl.localhost\Ubuntu-22.04\home\snyt45`に設定
        - 設定が上手くいかない場合は、[こちら](https://creepfablic.site/2022/06/28/wsl2-default-login-user-change/)をもとにデフォルトユーザーを設定する
      - タブタイトル名
        - 「snyt45」に設定
      - 外観
        - カーソルの形を「バー」に設定
    - 詳細設定
      - ベル通知スタイル
        - 音によるチャイム オフ
      - タイトルの変更を表示しない オン
        - タブタイトルを反映させるための設定
  - スタートアップ
    - 既定のプロファイル
      - Windows PowerShell から 「snyt45」にする
  - カラーテーマ設定
    - gruvbox
      - https://windowsterminalthemes.dev/?theme=Gruvbox%20Dark
    - 手順
      1. Gruvbox Darkを選択して「Get theme」してコピー
      2. Windows Terminal > 設定 > JSONファイルを開く > shemesに追加する
        - ![](https://firebasestorage.googleapis.com/v0/b/firescript-577a2.appspot.com/o/imgs%2Fapp%2Fyuta_sano%2FSjYZvSjZLB.png?alt=media&token=107c48b8-f3e6-402c-9281-869a81882e6d)
      3. プロファイル > 規定値 > 外観 > 配色を「Gruvbox Dark」に変更する

## WSL2の調子が悪いときにインストールしなおす
- `wsl --unregister Ubuntu-22.04`
- Windows Terminalのプロファイルから該当のプロファイルを削除する
- `wsl --install -d Ubuntu-22.04`
  - 該当のプロファイルが出てこない場合
    - 設定 > 該当のプロファイル > ドロップダウンからプロファイルを非表示にする を OFF にする
- 「WSL2構築後に行う設定」の手順を実施する

## WSL2で apt-get update するときに一時接続エラーになる
- /etc/wsl.conf の [network] の設定を削除 -> wsl --shutdown


