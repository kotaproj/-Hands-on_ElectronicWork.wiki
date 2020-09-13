
- [はじめに](#anchor_hajimeni)
- [参照サイト](#anchor_refsite)
- [ESP32-DevKitC ESP-WROOM-32開発ボード](#anchor_espdevboard)
  - [ESP32って何？](#anchor_espdevboard_espnani)
  - [特徴](#anchor_espdevboard_tokutyou)
- [開発環境の構築](#anchor_env)
  - [ドライバのインストール](#anchor_env_driver)
  - [MicroPythonファームの書き込み](#anchor_env_firm)
  - [VSCode上にMicroPython開発環境を構築](#anchor_env_vscode)
- [Lチカをする](#anchor_lchika)
- [電流、電圧、抵抗の話](#anchor_densikairo)
- [用語](#anchor_yougo)
- [いろいろ動かしてみる](#anchor_iroiro)
  - [スイッチの検出-1](#anchor_iroiro_sw1)
  - [スイッチの検出-2(割り込みを使う)](#anchor_iroiro_sw2)
  - [有機ELディスプレイ - SSD1306を制御する](#anchor_iroiro_oled)
  - [タイマー関連](#anchor_iroiro_timer)
    - [タイマー ONESHOT, 定期処理](#anchor_iroiro_timer_general)
    - [タイマーを停止する](#anchor_iroiro_timer_deinit)
  - [Wi-Fi関連](#anchor_iroiro_wifi)
    - [アクセスポイントへの接続](#anchor_iroiro_wifi_ap)
    - [HTTP通信](#anchor_iroiro_wifi_http)
    - [Discordへのリクエスト](#anchor_iroiro_wifi_ifttt)
- [発展](#anchor_advance)
  - [組み込みにおけるPythonの話](#anchor_advance_embeded)
- [参考コード例](#anchor_sample)
  - [ストリーム関連(テキストIO)](#anchor_iroiro_streamio)
    - [テキストファイルの書きこみ](#anchor_iroiro_streamio_write)
    - [テキストファイルの読み込み](#anchor_iroiro_streamio_read)
    - [テキストファイルのjsonと組み合わせ](#anchor_iroiro_streamio_json)
  - [並行処理](#anchor_sample_thread)
  - [ソケット通信](#anchor_sample_socket)
  - [bluetooth](#anchor_sample_ble)
    - [温度センサーのサンプルコードの動作方法](#anchor_sample_ble_sample)
    - [温度センサーのサンプルコードの確認方法](#anchor_sample_ble_confirm)


---
---

<a id="anchor_hajimeni"></a>

# はじめに

- 本ページは、電子工作の初心者向けのハンズオン資料である。
- ESP32-DevKitC ESP-WROOM-32開発ボードを使用し実施する。
- 言語は、MicroPythonを使用する。

---

<a id="anchor_refsite"></a>

# 参照サイト

- [MicroPython公式ドキュメント](https://micropython-docs-ja.readthedocs.io/ja/latest/index.html)
- [MicroPython公式ドキュメント - ESP32用クイックリファレンス](https://micropython-docs-ja.readthedocs.io/ja/latest/esp32/quickref.html)
- [ラピスセミコンダクタ マイコン豆知識](https://www.lapis-semi.com/jp/common/miconlp/)

---

<a id="anchor_espdevboard"></a>

# ESP32-DevKitC ESP-WROOM-32開発ボード

本ハンズオンは、ESP32が搭載された開発ボードで行う。

<a id="anchor_espdevboard_espnani"></a>

## ESP32って何？

- ESP32とは上海にあるEspressif Systems という会社のマイコンです。
- 240MHzのデュアルコア CPU に WiFi と BLE を備えています。
- ESP32 と ESP-WROOM-32 の関係
  - WiFiのコントローラ搭載のため、日本で使用するには技適が必要
  - その技適を取得したモジュールがESP-WROOM-32

<a id="anchor_espdevboard_tokutyou"></a>

## 特徴

- 長所
  - Arduinoと同じコードで開発できる
  - Arduinoと比べるとメモリが多い (RAM が 520kB，Flash が 4MB(ESP-WROOM-32))
  - CPUの性能が高い (240MHz・デュアルコア)
  - ほぼすべてのピンでSPI，I2C，PWMなどが使える (ピンの再割り当てが可能)
  - 内部に不揮発性ファイルシステムが用意されている (EEPROMより圧倒的に使いやすい)
  - Wi-Fi通信とBluetooth Low Energy (BLE) 通信ができる
  - サンプルコードが豊富
- 短所
  - スリープしないと電流を結構消費する(CPUが30~50mA)

---

<a id="anchor_env"></a>

# 開発環境の構築

<a id="anchor_env_driver"></a>

## ドライバのインストール

下記のサイトより、ドライバをインストールする。

[CP210x USB - UART ブリッジ VCP ドライバ](https://jp.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

正しくインストールでき、PCにESP32が認識できれば
- Windows - COMポート
- Mac - dev/tty.SLAB_USBtoUART

として認識する。

参考 : [Macにドライバインストール時のトラブル](https://github.com/kotaproj/supportWebhooksBd/issues/2)

<a id="anchor_env_firm"></a>

## MicroPythonファームの書き込み

[備忘録 - ESP32-VSCode-microPythonでの開発環境の構築](https://qiita.com/kotaproj/items/b53006aef9d04053a5ee)
を参照のこと

<a id="anchor_env_vscode"></a>

## VSCode上にMicroPython開発環境を構築

[備忘録 - ESP32-VSCode-microPythonでの開発環境の構築](https://qiita.com/kotaproj/items/b53006aef9d04053a5ee)
を参照のこと

---

<a id="anchor_lchika"></a>

# Lチカをする

以下の回路として、Lチカのコードを記載します。

回路図:
![007.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/559938/bc7affe8-3d14-51dc-ba56-567160bbc859.png)


```python:led.py
from machine import Pin

led = Pin(27, Pin.OUT)        

# LEDを点灯
led.value(1)

# LEDを消灯
led.value(0)
```
---

<a id="anchor_densikairo"></a>

# 電流、電圧、抵抗の話

下記のサイトをベースに説明する

- [DEVICE PLUS - Arduino入門 第3回 電流、電圧？抵抗器？オームの法則って？](https://deviceplus.jp/hobby/entry_003/)
- [電流回路をイメージする](http://www.max.hi-ho.ne.jp/lylle/denryu5.html)

---

<a id="anchor_yougo"></a>

# 用語

- GPIO
  - GPIOは、集積回路やコンピュータボード上の一般的なピン
  - その動作（入力ピンであるか出力ピンであるかを含む）は、実行時にユーザによって制御可能
  - GPIOは"General-purpose input/output"の略で、「汎用入出力」を意味する
  - ESP32の場合、GPIOを出力設定にし、
    - HIGH(1)を指定すると3.3Vが出力される
    - LOW(0)指定時は、0Vとなる
- I2C
  - I2C（Inter-Integrated Circuit）はフィリップス社（現NXP社）が提唱する通信インターフェース
  - クロックに同期させてデータの通信を行う同期式シリアル通信のひとつ
  - I2CはSPIと並んで，E2PROMやセンサとのデータ通信によく使われる
  - I2Cでは，クロック（SCL），データ入出力（SDA）の2本の信号線を用いて通信
  - [I2Cってなに？](https://www.lapis-semi.com/jp/common/miconlp/tips/2-17-i2c%E3%81%A8%E3%81%AF/)
- SPI
  - SPI（Serial Peripheral Interface）はクロックに同期させてデータの通信を行う
同期式シリアル通信のひとつ
  - [SPIってなに？](https://www.lapis-semi.com/jp/common/miconlp/tips/2-18-spi%e3%81%a8%e3%81%af/)

---
---

<a id="anchor_iroiro"></a>

# いろいろ動かしてみる

---
---

<a id="anchor_iroiro_sw1"></a>

## スイッチの検出-1

ベースに回路の説明。

- GPIOの入力を使って、スイッチの押下を検出する
  - プルアップ抵抗の概念が必要なので、下記のサイトをベースに解説する
    - (プルアップ抵抗の解説)[https://qiita.com/kasei-san/items/2b95b60597ce6b153d61]
  - プルアップ抵抗をつけて回路を組む
  - 回路図は手書きで書く予定
  - 補足
    - ※プルアップ抵抗ができないピンが存在する
    - https://qiita.com/no_clock/items/a3bc8a9816534cf8c930
  - コードポイント
    - GPIOのPINモジュールをインポートする
      - from machine import Pin
    - GPIOの入力ピンの設定
      - btn = Pin(15, Pin.IN, Pin.PULL_UP)
      - btn = Pin(32, Pin.IN)
    - 状態を取得する
      - btn.value() - 0 or 1
- サンプルコード
```python
from machine import Pin

# GPIO INPUT
# btn = Pin(15, Pin.IN)

# GPIO INPUT - プルアップ
btn = Pin(15, Pin.IN, Pin.PULL_UP)

# GPIO INPUT - プルダウン
# btn = Pin(15, Pin.IN, Pin.PULL_DOWN)

# 状態の取得
btn.value()
# -> 0 or 1
```

---

<a id="anchor_iroiro_sw2"></a>

## スイッチの検出-2(割り込みを使う)

- GPIOの入力割り込みを使って、スイッチの押下を検出する
  - ポイント
    - ハードの接続を確認する
      - スイッチ1 : 15 (外部プルアップ抵抗あり)
      - スイッチ2 : 25 (外部プルアップ抵抗あり)
      - スイッチ3 : 14 (外部プルアップ抵抗あり)
      - スイッチ4 : 32 (外部プルアップ抵抗なし)
      - スイッチ5 : 34 (外部プルアップ抵抗なし)
    - GPIOのPINモジュールをインポートする
      - from machine import Pin
    - コールバック関数を準備する
      - 割り込みを検出した際にコールされる関数
      - サンプルコード - def irq_callbak()を参照
    - GPIOの入力ピンの設定
      - btn = Pin(15, Pin.IN, Pin.PULL_UP)
      - btn = Pin(32, Pin.IN)
    - 割り込みの設定を行う
      - btn.irq(trigger=Pin.IRQ_RISING, handler=irq_callback)
- サンプルコード
```python
from machine import Pin

irq_count = 0

# 割り込み発生時にコールされる
# 引数のpinにて、設定したピンの状態取得可能
def irq_callback(p):
    global irq_count
    irq_count += 1

# pin27をinput設定
btn = Pin(15, Pin.IN, Pin.PULL_UP)

# pin27に対し、立ち上がりに検出時irq_callback()がコールされる
btn.irq(trigger=Pin.IRQ_RISING, handler=irq_callback)
```

---

<a id="anchor_iroiro_oled"></a>

## 有機ELディスプレイ - SSD1306を制御する

I2Cに関する説明
ライブラリを使うパターン


- 文字列を表示させる
  - ポイント
    - SSD1306は電子工作では、よく使われるデバイス
    - adafruitにてライブラリが公開されている
      - https://github.com/adafruit/micropython-adafruit-ssd1306
    - ssd1306.pyを配置する
    - ハードの接続を確認する
      - SCL : 22
      - SDA : 21
    - 必要なモジュールをインポートする
      - import machine
      - import ssd1306
    - 必要なモジュールの初期化
      - i2c = machine.I2C(scl=machine.Pin(PIN_SCL), sda=machine.Pin(PIN_SDA))
      - oled = ssd1306.SSD1306_I2C(128, 64, i2c)
    - 描画処理
      - oled.fill(0)
      - oled.text('hello', 0, 0)
      - oled.text('world', 0, 10)
      - oled.show()
- サンプルコード
```python
import machine
import ssd1306

PIN_SCL = 22
PIN_SDA = 21

i2c = machine.I2C(scl=machine.Pin(PIN_SCL), sda=machine.Pin(PIN_SDA))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

oled.fill(0)
oled.text('hello', 0, 0)
oled.text('world', 0, 10)
oled.show()
```


---


<a id="anchor_iroiro_timer"></a>

## タイマー関連

- ESP32には、タイマーモジュールが搭載されています

---

<a id="anchor_iroiro_timer_general"></a>

### タイマー ONESHOT, 定期処理

- サンプルコード
```python
import machine
import time

TIMER_ID = 0


def tmr_callbak(t):
    print("call tmr_callbak")

tmr = machine.Timer(TIMER_ID)


# 3秒後(3000msec)、1回だけtmr_callbak()がコールされる
tmr.init(period=3000, mode=machine.Timer.ONE_SHOT, callback=tmr_callbak)

# このスリープの間にコールされる
time.sleep(5)
# ->"call tmr_callbak"


# 3秒毎(3000msec)に、tmr_callbak()がコールされる
tmr.init(period=3000, mode=machine.Timer.PERIODIC, callback=tmr_callbak)

# このスリープの間にコールされる
time.sleep(10)
# ->"call tmr_callbak"
# ->"call tmr_callbak"
# ->"call tmr_callbak"
```


<a id="anchor_iroiro_timer_deinit"></a>

### タイマーを停止する

```python
tmr.deinit()
```

---




<a id="anchor_iroiro_wifi"></a>

## Wi-Fi関連

- ESP32には、Wi-Fiモジュールが搭載されている

---

<a id="anchor_iroiro_wifi_ap"></a>

### アクセスポイントへの接続

- SSIDおよびPASSは、各自の環境に合わせ変更が必要

- サンプルコード
```python
import network
import time

# 接続するアクセスポイント情報
SSID = "XXXXXXXXXXXXX"
PASS = "XXXXXXXXXXXXX"

def do_connect():

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print('connecting to network...')
        wlan.connect(SSID, PASS)
        while not wlan.isconnected():
            time.sleep(1)
    print('network config:', wlan.ifconfig())

    return


do_connect()
```
- 実行結果

```python
>>> import sample_wifi000
I (18060) wifi: wifi driver task: 3ffd2bcc, prio:23, stack:3584, core=0
略
I (36952) wifi: STA_START
connecting to network...
I (37072) wifi: new:<1,0>, old:<1,0>, ap:<255,255>, sta:<1,0>, prof:1
略

I (37962) network: CONNECTED
I (38742) tcpip_adapter: sta ip: 192.168.11.26, mask: 255.255.255.0, gw: 192.168.11.1
I (38742) network: GOT_IP
network config: ('192.168.11.26', '255.255.255.0', '192.168.11.1', '192.168.11.1')
>>>
```


---

<a id="anchor_iroiro_wifi_http"></a>

### HTTP通信

- urequestモジュールを使用する。
- ※WiFiに接続している前提で記載します。
  - サンプルコード - HTTP GETメソッド
```python
import urequests as requests

url = "https://www.example.com/"

response = requests.get(url)
print(response.text)
response.close()
```
  - 実行結果 - HTTP GETメソッド

```python
>>> import sample_wifi000
略

>>> import sample_urequests000
<!doctype html>
<html>
略
</html>
```
- POSTを指定すると、POSTメソッドで送信されます


---

<a id="anchor_iroiro_wifi_ifttt"></a>

### Discordへのリクエスト

[ESP32 - MicroPythonを使い、Discord-Webhooksへのリクエスト](https://qiita.com/kotaproj/items/3b974425dfa2579afdbc)

---
---

<a id="anchor_advance"></a>

# 発展

<a id="anchor_advance_embeded"></a>

## 組み込みにおけるPythonの話

- MicroPython
  - [公式](https://micropython.org/)
```
MicroPythonは各モジュールにPythonの機能のサブセットを実装しています。
拡張性を容易にするために、標準の Python モジュールの MicroPython 版には通常、 
u ("micro")接頭辞が付いています。
特定の MicroPython の亜種またはポートには、(リソースの制約またはその他の制限のために)
この一般的なドキュメンテーションに記載されている機能/関数がサポートされていないことがあります。
```
  - [クイックリファレンス](https://micropython-docs-ja.readthedocs.io/ja/latest/esp32/quickref.html)
  - [ESP32用MicroPythonポーティング](https://github.com/micropython/micropython/tree/master/ports/esp32)
    - ！！！ハード仕様とポーティングは完全一致でないため、注意！！！
      - [メモ]ADCを例に説明
- CircuitPython 
```
CircuitPython[5]はMicroPythonから派生した、
教育および初心者向けのオープンソースのプログラミング言語である。
CircuitPythonは、Adafruit Industriesが開発を支援しており、
Python 3プログラミング言語のC言語によるソフトウェア実装である。
[3] 数種類の現行のマイクロコントローラに移植されている。
```

<a id="anchor_sample"></a>

# 参考コード例

---

<a id="anchor_iroiro_streamio"></a>

## ストリーム関連(テキストIO)

esp32ファイル内にデータを残すということをいう

- streamIOを使って、ファイルの読み書きを行う。

<a id="anchor_iroiro_streamio_write"></a>

### テキストファイルの書きこみ

```python
import uio as io

SETTINGS_TXT = "settings.txt"
mojiretu = "0123456789abcdef"

f = io.open(SETTINGS_TXT, "w")
f.write(mojiretu)
# ->16
f.close()

```


<a id="anchor_iroiro_streamio_read"></a>

### テキストファイルの読み込み

```python
import uio as io

SETTINGS_TXT = "settings.txt"

f = io.open(SETTINGS_TXT, "r")
yomidasi = f.read()
f.close()

print(yomidasi)
# ->"0123456789abcdef"

```

<a id="anchor_iroiro_streamio_json"></a>

### テキストファイルのjsonと組み合わせ

```python
import uio as io
import ujson as json

SETTINGS_TXT = "settings.txt"
wt_dict = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3",
}

f = io.open(SETTINGS_TXT, "w")
f.write(json.dumps(wt_dict))
f.close()

f = io.open(SETTINGS_TXT, "r")
rd_dict = json.loads( f.read() )
f.close()
print(rd_dict)
# ->{'key2': 'value2', 'key3': 'value3', 'key1': 'value1'}

```


<a id="anchor_sample_thread"></a>

## 並行処理

- MicroPythonには、threadingはありません。
  - 低水準APIの_threadを使用します。
- 以下が簡単な例です
```
import _thread
import time

def dummy_func():
    count = 0
    while True:
        print("call dummy_func", count)
        count += 1
        time.sleep(1)


_thread.start_new_thread(dummy_func, ())

# ->call dummy_func 0
# ->call dummy_func 1
# ->call dummy_func 2
# ->call dummy_func 3
```
---

<a id="anchor_sample_socket"></a>

## ソケット通信

- Queueが存在しないので、socket通信を使用しています。
- サンプルコード
```
import _thread
from usocket import socket, AF_INET, SOCK_DGRAM
import time

HOST = ""
ADDR = '127.0.0.1'
PORT = 50001
RCV_BUF_SIZE = 1024

def rcv_func():
    s = socket(AF_INET, SOCK_DGRAM)
    s.bind((HOST, PORT))

    while True:
        msg, address = s.recvfrom(RCV_BUF_SIZE)
        print("rcv_func : ", msg, address)

    s.close()


def snd_func():
    s = socket(AF_INET, SOCK_DGRAM)

    for i in range(3):
        send_data = "send " + str(i)
        s.sendto(send_data.encode(), (ADDR, PORT))
        time.sleep(1)

    s.close()

_thread.start_new_thread(rcv_func, ())
time.sleep(1)
_thread.start_new_thread(snd_func, ())
```
- 実行結果
```
>>> import thread_socket
I (7310) modsocket: Initializing
>>> rcv_func :  b'send 0' ('127.0.0.1', 61289)
rcv_func :  b'send 1' ('127.0.0.1', 61289)
rcv_func :  b'send 2' ('127.0.0.1', 61289)
```



---
---

<a id="anchor_sample_ble"></a>

## bluetooth

<a id="anchor_sample_ble_sample"></a>

### 温度センサーのサンプルコードの動作方法

- 温度センサーのサンプルは、ESP32がセンサーとなりbluetooth接続にて、温度を返します
  - ※どこでもスイッチには、温度センサーが搭載されていないため、ランダムな値を返します
- サンプルコードは、[MicroPython-bluetooth](https://github.com/micropython/micropython/tree/master/examples/bluetooth)を参照してください。
  - 下記のファイルを作業フォルダに配置します
    - ble_advertising.py 
    - ble_temperature.py 
    - ble_temperature_central.py 
    - ble_uart_peripheral.py 
    - ble_uart_repl.py 
  - ESP32上に上記のファイルをUploadします
  - 以下を入力し実行します

```
>>> exec(open('ble_temperature.py').read())
I (7010) BTDM_INIT: BT controller compile version [a482cda]
I (14661) system_api: Base MAC address is not set, read default base MAC address from BLK0 of EFUSE
I (14791) phy: phy_version: 4102, 2fa7a43, Jul 15 2019, 13:06:06, 0, 0
```

上記にて、bluetoothセンサーデバイスとしての準備ができました


<a id="anchor_sample_ble_confirm"></a>

### 温度センサーのサンプルコードの確認方法

- 確認は、iOSアプリケーションの[BLE Scanner](https://apps.apple.com/jp/app/ble-scanner-4-0/id1221763603)を使用します
  - 本アプリをインストール後、起動します
- bluetoothが正しく動作していれば、"ESP32"という名前で見えます
  - ![ble001](https://user-images.githubusercontent.com/59393206/81467270-a5fb5500-9212-11ea-970f-1893c4ef35c9.PNG)
  - "Connect"をタップします
- ESP32の状態を確認できます
  - ![ble002](https://user-images.githubusercontent.com/59393206/81467271-a85daf00-9212-11ea-8dc0-5770ac0cd27d.PNG)
  - "mpy-temp"がデバイス名として認識しています
    - "mpy-temp"は、"ble_temperature.py"にて、初期化時に指定している名称です
  - Serveiceをタップします
- サービスの詳細が表示されます
  - ![ble003](https://user-images.githubusercontent.com/59393206/81467274-ab589f80-9212-11ea-922b-42449b5c7c17.PNG)
  - Updatingをタップします
- 定期的に温度値（実際はランダムな値）が表示されます
  - ![ble004](https://user-images.githubusercontent.com/59393206/81467276-adbaf980-9212-11ea-9053-d64b2bc747c1.PNG)

