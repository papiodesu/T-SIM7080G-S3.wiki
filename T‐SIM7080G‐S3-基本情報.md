## 購入
公式サイトより購入。住所は日本語で入力して結果的に問題はなかった。注文確認メールに住所は英語で記載してとのコメントがついていたので、英語で入力したほうが良いかも。注文メールに返信し、英語の住所と技適マークの商品を送ってくださいと記載した。

* 11月26日に注文
* 12月15日に到着
* ３週間ほどかかった感じ

17TRACKの追跡→佐川の追跡
```
15 Dec, 2025 18:29 Delivery completed
15 Dec, 2025 17:22 Absence
15 Dec, 2025 15:42 Under delivery
15 Dec, 2025 13:22 In storage
7 Dec, 2025 18:36 Collection
7 Dec, 2025 18:00 Delivered to local carrier
7 Dec, 2025 15:00 OSAKA, OSAKA, JP, Clearance processing completed - Import
7 Dec, 2025 13:55 In clearance processing - Import
2 Dec, 2025 23:44 JP, International flight has arrived
2 Dec, 2025 20:27 International flight has departed
28 Nov, 2025 20:35 CN, Arrived at the origin international airport
28 Nov, 2025 17:05 Mainland China, CN, Shipment is in transit to next facility
28 Nov, 2025 09:03 Mainland China, CN, Departed from sort facility
28 Nov, 2025 06:55 Mainland China, CN, Arrived at origin facility
```
大阪の「りんくう営業所」に１週間以上止まっていた。年末で荷物が多かったからかも。

## 内容物
<img height="500" alt="IMG_1540" src="https://github.com/user-attachments/assets/232c98b9-59fd-4e88-b3c2-74cbd9193937" />

* 本体
* モバイル通信アンテナ
* GPSアンテナ
・IOピン２個

## SIM
ロケットモバイルの「神プラン（Dプラン）」を購入。

## 開発環境

* ホストPC（Ubuntu 25.04）
* VSCode+PlatformIO

Pythonのvenvをインストール（PlatformIOがPythonのインストールを認識できないため）
```
sudo apt install python3-venv
```

USBデバイスの設定
* https://docs.platformio.org/en/latest/core/installation/udev-rules.html
```
# udevルールをダウンロード・インストール
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules

# udevをリロード
sudo udevadm control --reload-rules
sudo udevadm trigger

# 自分のユーザーをdialoutグループに追加
sudo usermod -a -G dialout $USER
sudo usermod -a -G plugdev $USER
```
再ログイン。

私の環境では「ttyACM0」に接続される。PlatformIOの「Devices」をクリックすると接続を確認できる。
```
/dev/ttyACM0
------------
Hardware ID: USB VID:PID=303A:1001 SER=30:ED:A0:A5:F8:20 LOCATION=1-4:1.0
Description: USB JTAG/serial debug unit
```

T‐SIM7080G‐S3のリポジトリをclone
```
git clone https://github.com/Xinyuan-LilyGO/LilyGo-T-SIM7080G.git
```
VSCodeでリポジトリのディレクトリを開くと、PlatformIO関連のファイルがダウンロードされる。

## 動作確認
platformio.iniを開いて「src_dir = examples/ATDebug」のみ有効になっていることを確認。
```
[platformio]
; src_dir = examples/AllFunction
src_dir = examples/ATDebug
; src_dir = examples/BIGIOT_Gnss_Upload
```

「T‐SIM7080G‐S3」を接続して右上の「チェック」アイコンから「Upload」を選択するとビルドとアプロードが実行される。
```
...
Writing at 0x0004cf3c... (81 %)
Writing at 0x00052467... (90 %)
Writing at 0x00057f83... (100 %)
Wrote 302992 bytes (169103 compressed) at 0x00010000 in 1.6 seconds (effective 1524.8 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...
===============================
```

ATコマンドが通るか確認。右上の「プラグ」アイコンを選択するとシリアルモニタが表示される。
```
--- Terminal on /dev/ttyACM0 | 115200 8-N-1
--- Available filters and text transformations: colorize, debug, default, direct, esp32_exception_decoder, hexlify, log2file, nocontrol, printable, send_on_enter, time
--- More details at https://bit.ly/pio-monitor-filters
--- Quit: Ctrl+C | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H
at
OK
```

## 接続テスト

## できること

### コネクタ・ボタン

### ESP32

### IO

### SIM7080

### GPS

### カメラ

### 電源管理
