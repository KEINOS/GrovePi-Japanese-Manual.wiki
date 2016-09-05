## RaspberryPi3に接続されているUSB機器を調べる
    > $ lsusb

## RaspberryPiにカメラが接続されているか調べる
    > $ vcgencmd get_camera
    > supported=1 detected=1

"supported=0" → RaspberryPiの設定でインターフェースのカメラが無効か有効か。"1"の場合は有効。

"detected=0"  → カメラを検知。"1"の場合は検知。

* 参考リンク： https://www.raspberrypi.org/forums/viewtopic.php?t=46113&p=366890
* 参考リンク： http://www.elinux.org/RPI_vcgencmd_usage

## RaspberryPiにHDMIモニタが接続されているか確認する（モニタ電源のオン・オフ問わず）
    > $ vcgencmd hdmi_status_show
    > hdmi_status_show=1

## RaspberryPiに接続されたモニタの電源（省エネモード／スタンバイモード）を入れたり消したりする
    > $ vcgencmd display_power 0
    > $ vcgencmd display_power 1
    > $ vcgencmd display_power
    > display_power=1

* 参考リンク： https://forum.qt.io/topic/55732/raspberry-pi-hdmi-standby

## RaspberryPi3のBlurtoothアダプタ情報を調べる（Macアドレスやステータスなど）
    > $ hciconfig

## 日本語フォントのインストール（ローケルを日本に設定しても四角い文字化けが発生する場合）
    > $ sudo apt-get update
    > $ sudo apt-get install fonts-takao ibus-mozc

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



