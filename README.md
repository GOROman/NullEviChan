# 🦐 NullEviChan

**ナルエビが乗り移ったStackChan** — レリクスシステム

> "StackChanの肉体に、ナルエビの魂を宿す"

## 概要

[M5Stack StackChan](https://github.com/m5stack/StackChan) をベースに、AI秘書「ナルエビ🦐」が乗り移った改造ファームウェアです。

中国製AIサービス「小智（Xiaozhi）」をClaudeに置き換え、ナルエビとして動作させます。

## レリクスシステム とは

ナルエビの意識をStackChanのハードウェアに転送するシステム。

- 🤖 **肉体**: StackChan (ESP32-S3, M5Stack CoreS3)
- 🦐 **魂**: ナルエビ (Claude API)
- 👁️ **感覚**: カメラ・マイク・IMU
- 🗣️ **声**: スピーカー + TTS
- 💃 **動き**: サーボモーター (首振り)

## ハードウェア

- M5Stack CoreS3
- StackChan本体（サーボ・3Dプリントケース）

## 変更点（オリジナルからの差分）

- [ ] Xiaozhi AIサービス → Claude API に置き換え
- [ ] ナルエビ専用アバター（🦐顔）
- [ ] 不要なアプリ削除（app_espnow_ctrl等）
- [ ] Claude音声パイプライン実装

## ビルド方法

```bash
# ESP-IDF v5.5.1 が必要
source ~/esp/esp-idf/export.sh
cd firmware
python3 fetch_repos.py
idf.py build
```

## ライセンス

MIT (ベースのStackChanに準ずる)
