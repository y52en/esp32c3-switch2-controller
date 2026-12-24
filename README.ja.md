# ESP32-C3 Switch 2 Controller

[English](README.md)

ESP32-C3をNintendo Switch 2向けのBluetooth LEコントローラーとして使うための実験的なファームウェアです。USB Serial/JTAG経由でEasyCon形式の入力を受け取り、振動・診断情報も同じインターフェースで返します。

ブラウザからのリモート操作には [switch2-remote-controller](https://github.com/y52en/switch2-remote-controller) を、自作ホストには [シリアル通信仕様](docs/serial-protocol.md) を参照してください。ファームウェア単体ではNode.jsやクラウドサービスは不要です。

Nintendoと無関係の非公式プロジェクトです。非標準の5ms BLE接続間隔を使うため、動作は実験的です。

## 対応基板

- USB Serial/JTAGと4MBフラッシュ搭載の汎用ESP32-C3：headless（標準）
- GC9A01丸型LCD搭載の2424S012C：lcd-2424s012c

headless版はLCD用GPIO・SPIを初期化しません。LCD版の基板内配線は RST=1, DC=2, BL=3, SCK=6, MOSI=7, CS=10 です。

## ビルド・書き込み

[uv](https://docs.astral.sh/uv/) をインストールし、リポジトリ直下で実行します。

```sh
uv sync --frozen
uv run --frozen python scripts/firmware.py build --profile headless
uv run --frozen python scripts/firmware.py upload --profile headless --port COM3
```

LCD版は `headless` を `lcd-2424s012c` に変更してください。COM3は実際のデバイスのポートに置き換えてください。

ビルドツールはPlatformIOとパッチ済みESP-IDFを `.cache` に隔離し、バージョン・ハッシュの検証および書き込み前のチップ確認をします。5ms BLE間隔対応のため、グローバルPlatformIOではなく必ずこのラッパーを利用してください。

## ペアリング

1. ファームウェアを書き込み、USBデータケーブルで接続します。
2. EasyCon対応ホストを起動します。
3. Switch 2のペアリング画面で L + R を入力し、コントローラーを登録します。
4. リモート操作前にボタンとスティックの動作を確認します。

入力を定期的に送信してください。1.2秒入力が途絶えるとキューを破棄しニュートラルに戻ります。終了時にもニュートラルを送信してください。

## 検証・ライセンス

CIで両プロファイルをビルドします。実機でのペアリング・入力・振動・watchdog確認は別途必要です。

[リリース一覧](https://github.com/y52en/esp32c3-switch2-controller/releases)。独自コードはMIT Licenseです。上流の帰属表記は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)、[LICENSE.upstream](LICENSE.upstream) と同梱ライブラリのライセンスを参照してください。
