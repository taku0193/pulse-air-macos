<div align="center">

# ♥ Pulse Air for macOS

### Your heartbeat, one glance away.

SwiftUIとCoreBluetoothで作った、シンプルなmacOSメニューバー心拍モニター。

[![Swift](https://img.shields.io/badge/Swift-6-F05138?style=for-the-badge&logo=swift&logoColor=white)](https://www.swift.org/)
[![macOS](https://img.shields.io/badge/macOS-13%2B-111827?style=for-the-badge&logo=apple&logoColor=white)](https://www.apple.com/macos/)
[![Dependencies](https://img.shields.io/badge/dependencies-0-0f766e?style=for-the-badge)](Package.swift)
[![License](https://img.shields.io/badge/license-MIT-e5e7eb?style=for-the-badge)](LICENSE)

</div>

> [!IMPORTANT]
> Pulse Airはフィットネス表示・学習用途のアプリです。医療上の診断や判断には使用できません。

## What it feels like

```text
メニューバー
    ♥ 72
      ↓ click
┌──────────────────────────┐
│  〽 Pulse Air           ● │
│                          │
│          72 BPM          │
│        心拍計            │
│                          │
│    心拍計との接続を解除    │
└──────────────────────────┘
```

## Highlights

- **Living heart** — ハートが「ドクン、ドクン」と動き、受信したBPMに同期
- **Native menu bar** — AppKitの`NSStatusItem`で安定した常駐表示
- **Compact popover** — SwiftUIで現在値、接続状態、接続操作だけを表示
- **Bluetooth live** — CoreBluetoothで標準BLE Heart Rate Serviceへ直接接続
- **Privacy first** — 心拍数を永続保存せず、外部サーバーへ送信しない
- **Zero dependencies** — Apple標準フレームワークだけで動作
- **Tiny app** — ad-hoc署名後も約250KB

## Requirements

- macOS 13 Ventura以降
- Xcode、またはmacOS SDKと一致するXcode Command Line Tools
- Apple Silicon Mac（動作確認環境）
- 標準Bluetooth Heart Rate Service（UUID `0x180D`）を公開する心拍計

## Build & launch

```bash
git clone https://github.com/taku0193/pulse-air-macos.git
cd pulse-air-macos

swift run PulseAirMenuBarSelfTest
./build-app.sh
open "dist/Pulse Air.app"
```

初回起動時にmacOSのBluetooth利用を許可してください。メニューバーのハートをクリックし、**心拍計に接続**を選ぶとスキャンを開始します。

## How it works

```mermaid
flowchart LR
    H[Heart-rate sensor] -->|BLE 0x180D| C[CoreBluetooth]
    C --> P[Heart-rate parser]
    P --> S[NSStatusItem]
    P --> U[SwiftUI popover]

    style S fill:#111827,color:#fff,stroke:#f05138
    style U fill:#111827,color:#fff,stroke:#58e3d1
```

Heart Rate Measurement characteristic（UUID `0x2A37`）の8bit / 16bit値を解析し、`1...300 BPM`の範囲を検証してからUIへ反映します。

メニューバーのハートは1拍の中に大小2つの収縮を持ち、実際のBPMからアニメーション周期を計算します。macOSの「視差効果を減らす」が有効な場合は動きを停止します。

## Project structure

```text
pulse-air-macos/
├── Sources/
│   ├── PulseAirCore/
│   │   └── HeartRateParser.swift
│   ├── PulseAirMenuBar/
│   │   ├── HeartRateMonitor.swift
│   │   └── PulseAirMenuBarApp.swift
│   └── PulseAirMenuBarSelfTest/
│       └── main.swift
├── Resources/
│   └── Info.plist
├── Package.swift
└── build-app.sh
```

## Development

```bash
# 8/16bit解析、短いデータ、範囲外データを検証
swift run PulseAirMenuBarSelfTest

# Releaseビルド
swift build -c release --product PulseAirMenuBar

# .appへ梱包してad-hoc署名
./build-app.sh
```

`build-app.sh`は`dist/Pulse Air.app`を生成します。他のMacへ配布する場合は、Apple Developer IDによる署名とnotarizationが必要です。

## Privacy

- 心拍数や接続履歴をファイルへ保存しません。
- ネットワーク通信を行いません。
- Bluetooth permissionは心拍計との接続だけに使用します。
- 解析対象はBPMと受信時刻だけです。

## Related project

Web BluetoothとGoogle Health APIに対応したブラウザ版：<br>
[taku0193/fitbit-air-heart-rate](https://github.com/taku0193/fitbit-air-heart-rate)

## License

Released under the [MIT License](LICENSE).
