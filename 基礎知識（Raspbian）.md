## RaspberryPi3に接続されているUSB機器を調べる
    > $ lsusb

## RaspberryPi3のBlurtoothアダプタ情報を調べる（Macアドレスやステータスなど）
    > $ hciconfig

## Raspbian OSのバージョン確認
1. 簡易（メジャーバージョンのみ。8など）

    > $ cat /etc/issue

2. 通常（メジャー・マイナーバージョンのみ。8.0など）

    > $ cat /etc/debian_version

3. 詳細（Jessieなどのコードネーム含む）

    > $ sudo apt-get install lsb-release 　<small>※lsbインストール済みの場合、この行は不要</small>

    > $ lsb_release -a

## Pythonのバージョン確認

    > $ python -V

    > $ python3 -V



