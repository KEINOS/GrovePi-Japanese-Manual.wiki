## RaspberryPiに接続されているI2Cデバイス（ここではGrovePi+）のアドレスを確認する
    > pi@raspberrypi:~ $ sudo i2cdetect -y 1
    >      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
    > 00:          -- 04 -- -- -- -- -- -- -- -- -- -- -- 
    > 10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
    > 70: -- -- -- -- -- -- -- -- 
    
    上記の場合、0x04。通常このアドレスで認識されます。

## RaspberryPiに接続されているI2Cデバイスから値を取得する
例えばGPIO（汎用入出力、26ピン）に接続したセンサー（I2Cデバイス）のアドレスが"0x23"の場合、Pythonコードは下記のようになります。（光センサー=GY30）

    import smbus
    
    bus  = smbus.SMBus( 1 )
    addr = 0x23
    luxRead = bus.read_i2c_block_data( addr,0x11 )
    print( "Lux: " + str( luxRead[1] * 10 ) )

## RaspberryPiに接続されているUSB機器を調べる
    > pi@raspberrypi:~ $ lsusb

## RaspberryPiにカメラが接続されているか調べる
    > pi@raspberrypi:~ $ vcgencmd get_camera
    > supported=1 detected=1

"supported=0" → RaspberryPiの設定でインターフェースのカメラが無効か有効か。"1"の場合は有効。

"detected=0"  → カメラを検知。"1"の場合は検知。

* 参考リンク： https://www.raspberrypi.org/forums/viewtopic.php?t=46113&p=366890
* 参考リンク： http://www.elinux.org/RPI_vcgencmd_usage

## RaspberryPiにHDMIディスプレイ（HDMIモニター）が接続されているか確認する（モニタ電源のオン・オフ問わず）
    > pi@raspberrypi:~ $ vcgencmd hdmi_status_show
    > hdmi_status_show=1

## RaspberryPiに接続されたディスプレイ（モニター）の電源の状態を取得する
    > pi@raspberrypi:~ $ vcgencmd display_power
    > display_power=1

## RaspberryPiに接続されたディスプレイ（モニター）への信号供給を切ったり入れたりする
    > pi@raspberrypi:~ $ vcgencmd display_power 0
    > display_power=0
    > pi@raspberrypi:~ $ vcgencmd display_power 1
    > display_power=1
    > pi@raspberrypi:~ $ vcgencmd display_power
    > display_power=1

* 参考リンク： https://forum.qt.io/topic/55732/raspberry-pi-hdmi-standby

## RaspberryPiの各種設定を行う
CUIモードで利用している場合に、コマンド・ラインからの設定
    > pi@raspberrypi:~ $ sudo raspi-config


## GPIO（wiringPi）のバージョンを調べる
RaspberryPiのGPIO（汎用入出力用の26本のピン）を制御するためのライブラリ"wiringPi"のバージョンを確認するためのコマンドです。

    > pi@raspberrypi:~ $ gpio -v
    > gpio version: 2.32

## RaspberryPiの電圧（ボルト数）を調べる
    > pi@raspberrypi:~ $ \
    > for id in core sdram_c sdram_i sdram_p ; do \
    >     echo -e "$id:\t$(vcgencmd measure_volts $id)" ; \
    > done
    core:   volt=1.3125V
    sdram_c:        volt=1.2000V
    sdram_i:        volt=1.2000V
    sdram_p:        volt=1.2250V

* 参考リンク： http://www.elinux.org/RPI_vcgencmd_usage

## RaspberryPiのCPU温度を取得する
    > pi@raspberrypi:~ $ vcgencmd measure_temp
    > temp=42.8'C

Pythonでのサンプル・コード

    import os
    
    # Return CPU temperature as a character string
    def getCPUtemperature():
        res   = os.popen( 'vcgencmd measure_temp' ).readline()
        temp1 = res.replace( "temp=" ,"" ).replace( "'C\n","" )
        temp2 = int( float( temp1 ) )
        return( temp2 )
    
    print getCPUtemperature()

## RaspberryPiの現在のCPU速度（CPUの周波数）を確認する
    > pi@raspberrypi:~ $ cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
    600000

    上記は600MHz。CPU使用率が最大になると値は1300000（1.3GHz）になります。

## RaspberryPi3のCPUやCPUをオーバークロックする

    /boot/config.txt で"arm_freq"や"gpu_freq"の値を変える

    arm_freq=1400    CPUを1.4GHzで動かす
    gpu_freq=450     GPUを450MHzで動かす

* 参考リンク： [https://www.youtube.com/watch?v=3B3AnuOmRcQ](https://www.youtube.com/watch?v=3B3AnuOmRcQ)
* RasPi3はオーバークロックは動作保証外です。

## RaspberryPi3のCPUが必要な電圧を変える

    /boot/config.txt で"over_voltage"の値を変える

    over_voltage=0    1.2VでCPUを動かす（デフォルト値）
    over_voltage=1    1.225VでCPUを動かす（+0.025）
    over_voltage=2    1.25VでCPUを動かす（+0.025）
    over_voltage=3    1.275VでCPUを動かす（+0.025）
    over_voltage=4    1.3VでCPUを動かす（+0.025）

## RaspberryPi3のBlurtoothアダプタ情報を調べる（Macアドレスやステータスなど）
    > pi@raspberrypi:~ $ hciconfig

## 日本語フォントのインストール（ローケルを日本に設定しても四角い文字化けが発生する場合）
    > pi@raspberrypi:~ $ sudo apt-get update
    > pi@raspberrypi:~ $ sudo apt-get install fonts-takao ibus-mozc

## システム情報の表示（ファームウェア/カーネルのバージョン確認）
    > pi@raspberrypi:~ $ uname -a
    > Linux raspberrypi 4.4.13-v7+ #894 SMP Mon Jun 13 13:13:27 BST 2016 armv7l GNU/Linux

## ファームウェアのアップデート
    > pi@raspberrypi:~ $ sudo rbi-update

RaspberryPiのファームウェアを特定のバージョンにアップグレード/ダウングレードしたい場合は、下記参考リンクを参照。
* 参考リンク：https://github.com/Hexxeh/rpi-update


## Raspberry Piのハードウェア・バージョン確認（リビジョンを表示する）

    > cat /proc/cpuinfo | grep 'Revision' | awk '{print $3}' | sed 's/^1000//'
    > a22082

表示されたリビジョン・コードを元に[対応表](http://elinux.org/RPi_HardwareHistory#Board_Revision_History)を見て確認できます。上記"a22082"の場合は、"Raspberry Pi 3 Model B, PCB Revision 1.2, Memory 1024 MB"であることがわかります。

* 対応表リンク： http://elinux.org/RPi_HardwareHistory#Board_Revision_History

## Raspbian OSのバージョン確認
1. 簡易（メジャーバージョンのみ。8など）

    > pi@raspberrypi:~ $ cat /etc/issue

    > Raspbian GNU/Linux 8 \n \l

2. 通常（メジャー&amp;マイナーバージョンのみ。8.0など）

    > pi@raspberrypi:~ $ cat /etc/debian_version

    > 8.0

3. 詳細（JessieなどのOSのコードネーム含む）
    > pi@raspberrypi:~ $ sudo apt-get install lsb-release

    > pi@raspberrypi:~ $ lsb_release -a

    > No LSB modules are available.

    > Distributor ID:   Raspbian

    > Description:      Raspbian GNU/Linux 8.0 (jessie)

    > Release:          8.0

    > Codename:         jessie

<small>※lsbインストール済みの場合、１行目は不要</small>

## RaspbianOSやパッケージの更新（アップデート）

    > pi@raspberrypi:~ $ sudo apt-get update
    > pi@raspberrypi:~ $ sudo apt-get upgrade

updateによる更新で依存関係のなくなったものを削除しながらのupgradeを行いたい場合はdist-upgradeを利用する。
    > pi@raspberrypi:~ $ sudo apt-get update
    > pi@raspberrypi:~ $ sudo apt-get dist-upgrade

* 参考URL: http://askubuntu.com/questions/222348/what-does-sudo-apt-get-update-do

## Pythonのバージョン確認

    > pi@raspberrypi:~ $ python -V
    > Python 2.7.9

    > pi@raspberrypi:~ $ python3 -V
    > Python 3.4.2

## スピーカーのテスト音の発信（サイン波音を鳴らす）

    > speaker-test -t sine -f 800

