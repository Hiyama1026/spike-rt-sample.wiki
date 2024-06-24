# 目次
- [Chromeをインストール](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#chrome%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
- [WSL2をインストール(Windows PCの場合)](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#wsl2%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%ABwindows-pc%E3%81%AE%E5%A0%B4%E5%90%88)
- [ドライバのインストール](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
- [シリアル接続の準備](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E6%8E%A5%E7%B6%9A%E3%81%AE%E6%BA%96%E5%82%99)
    - 1．Windows + TeraTermでシリアル接続
    - 2．Ubuntu + minicomでシリアル接続

# 参考
- 事前準備の方法は，spike-rt環境構築方法の紹介動画でも扱っている
    - Youtube：https://www.youtube.com/watch?v=XJ7rltuf3Jc

# Chromeのインストール
- Bluetooth通信に必要
- 下記サイトよりインストールする
    - https://www.google.com/intl/ja_jp/chrome/dr/download/?brand=SLLM&ds_kid=43700078506124258&gad_source=1&gclid=CjwKCAjwps-zBhAiEiwALwsVYROvFkPRjg6X7A2BExAFbgSIR80NBxKDZuxvdGA_GEUTRkZG1771NRoCRWEQAvD_BwE&gclsrc=aw.ds

# WSL2のインストール(Windows PCの場合)
- 下記サイト等を参考にインストール
    - [https://learn.microsoft.com/ja-jp/windows/wsl/install](https://learn.microsoft.com/ja-jp/windows/wsl/install)
- 動作確認済み環境がUbuntu22.04LTSであるため，下記のようにディストリビューションを指定する事を推奨
    - コマンドプロンプトで実行する
    ```
    wsl --install -d Ubuntu-22.04
    ```

# ドライバのインストール
- Ubuntu PCの場合は不要
- Zadigダウンロードサイトからインストーラをダウンロード
    - https://zadig.akeo.ie/
    - Download欄からダウンロード
- zadig-◯.◯.exeを実行
- HubをDFUモードにしてPCに接続する
- インストーラのツールバーのOptionsでList All Devicesにチェックをつける
- デバイス選択欄（プルダウンメニュー）で``LEGO Technic Hub in DFU Mode``を選択
- Driverで``WinUSB``を選択し，Install Driverをクリック
#### 補足
- DFUモードとは
    - ファームウェアの書き込みを可能にするモード
    - SPIKE-RTのプログラムの書き込み時にもHubをDFUモードにする必要がある

# シリアル接続の準備
- spike-rt（Hub）のシリアルを出力するための環境を構築
- WSL向けの方法とUbuntu向けの方法を紹介
    - WSL2で開発を行う方は「[Windows + TeraTermでシリアル接続](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#%E6%96%B9%E6%B3%951windows--teraterm%E3%81%A7%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E6%8E%A5%E7%B6%9A)」を参考にする
    - Ubuntu PC(ネイティブ)上で開発を行う方は「[Ubuntu + minicomでシリアル接続](https://github.com/Hiyama1026/spike-rt-sample/wiki/spike%E2%80%90rt%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99#%E6%96%B9%E6%B3%952ubuntu--minicom%E3%81%A7%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E6%8E%A5%E7%B6%9A)」を参考にする

## 方法1：Windows + TeraTermでシリアル接続
- TeraTermのダウンロードサイト(GitHub)からインストーラ（teraterm-◯.◯.exe）
    - ダウンロードサイト：https://github.com/TeraTermProject/teraterm/releases
    - TeraTermホームページ：https://teratermproject.github.io/
- teraterm-◯.◯.exeを実行
- インストーラに従ってインストール
    - 選択は基本的にYes

## 方法2：Ubuntu + minicomでシリアル接続
- UbuntuがネイティブにインストールされたPC上で開発する場合はこの方法
- ターミナルで下記コマンドを実行
```
sudo apt update
sudo apt install minicom
```

# 補足
- 動作確認済みバージョン
    - 基本的には**最新バージョンを使用して問題ない**
    - もし問題が生じた場合は以下のバージョンを使用する
    - Zadig 2.9
    - Tera Term 5.2