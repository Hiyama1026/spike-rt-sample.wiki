# 目次
- [spike-rtのビルド](#spike-rtのビルド)
- [サンプルプログラムのビルドと書き込み](#サンプルプログラムのビルドと書き込み)

# 参考
- spike-rt環境構築方法の紹介動画でも扱っている(WSL2環境)
    - Youtube：https://www.youtube.com/watch?v=XJ7rltuf3Jc

# spike-rtのビルド
- WSL2を起動する
    - Ubuntu22.04 LTSを想定
    - Windowsのスタート画面からUbuntuで検索
    - ネイティブのUbuntu PC（Ubuntu22.04 LTS）を使用する場合も以下の方法でビルド可能
- ツールのインストール
    ```
    sudo apt update
    sudo apt install build-essential ruby gcc-arm-none-eabi git
    ```
- Rubyのライブラリのインストール
    ```
    sudo gem install shell
    ```
- spike-rtのクローン
    ```
    cd ~
    git clone -b v0.2.0 https://github.com/spike-rt/spike-rt.git
    ```
- spike-rt-sampleのクローン
    ```
    cd spike-rt
    git clone https://github.com/Hiyama1026/spike-rt-sample.git
    ```
- dfu-utilsのダウンロード
    ```
    cd ~/spike-rt
    curl -OL  https://dfu-util.sourceforge.net/releases/dfu-util-0.11-binaries.tar.xz
    tar Jxfv dfu-util-0.11-binaries.tar.xz
    ```
- spike-rtのビルド
    ```
    cd ~/spike-rt
    ./scripts/build-test.sh
    ```
# サンプルプログラムのビルドと書き込み
- サンプルプログラム(spike-rt-sample)のビルド
    ```
    cd spike-rt-sample/API-sample/button1
    make
    ```
- HubをDFUモードにしてPCに接続
- サンプルの書き込み（WSL2の場合）
    ```
    make deploy-win
    ```
- サンプルの書き込み（Ubuntu PCの場合）
    ```
    make deploy-lin
    ```
## WSL2で書き込みに時間がかかる場合の対処方法
### 概要
- 環境によってはWSL2でバイナリを書き込むとき（``$ make deploy-win``）に時間がかかることがある
    - 書き込み処理が開始されるまでに10秒以上かかる場合は，これに該当している可能性あり
    ![書き込み遅延](https://github.com/Hiyama1026/spike-rt-sample/assets/119314361/acdb2d81-3f45-47ee-ab2c-fbbff46a66e2)
### 手順
- Windows側フォルダにワークスペースを作成
    ```
    mkdir /mnt/c/dfu_ws
    ```
- dfu-util-0.11-binariesをワークスペースにコピー
    ```
    cd ~/spike-rt
    cp -r dfu-util-0.11-binaries /mnt/c/dfu_ws/
    ```
- サンプルのビルドと書き込み
    ```
    cd spike-rt-sample/API-sample/button1/
    make
    make deploy-esc        # 書き込みの遅延をエスケープ
    ```