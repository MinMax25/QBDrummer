# QBDrummer

[English](README.md) | **日本語**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](Resources/license.txt)
[![VST3](https://img.shields.io/badge/VST3-MIDI%20Plugin-green)](https://steinberg.net/)
[![Platform](https://img.shields.io/badge/Platform-Windows-blue)](#)

DAW（Studio One、Cubase）で使用する **ドラム用 MIDI プラグイン** です。  
QBDrumMap で作成したドラムマップを使用し、  
ドラム MIDI をリアルタイムに変換します。

<img src="resource/images/screenshot_main.png" />

---

## 🎯 役割

- **QBDrumMap**：ドラムマップの作成・編集（スタンドアロン）
- **QBDrummer**：ドラムマップの適用・変換（VST3 プラグイン）

---

---

## 🧠 概要

QBDrummer は、  
異なるドラム音源間で発生する **ノート配置の違い** を吸収するための  
**MIDI ユーティリティプラグイン**です。

ドラムマップを介して  
「ドラムの意味（Articulation）」を基準に変換を行うため、  
同じ MIDI データを複数のドラム音源で使い回すことができます。

---

---

## 🔗 QBDrumMap について

ドラムマップの作成・編集には  
**QBDrumMap（スタンドアロンツール）**が必要です。

👉  
https://github.com/MinMax25/QBDrumMap

---

---

## 🎹 DAW での使い方

1. ドラムトラックに **QBDrummer（VST3）** を挿す  
2. その後段にドラム音源を挿す  
3. QBDrumMap で作成したドラムマップを読み込む  

Studio One では **Note FX 的な使い方**になります。

---

---

## 📦 ダウンロード・インストール

### 手順

1. このページ右側の **Releases** からダウンロードしてください。  
2. ダウンロードした zip を展開します。  
3. 生成された **VST3 ファイル** を  
   VST3 フォルダに配置してください。

---

### VST3 インストール先

- Windows  
  `C:\Program Files\Common Files\VST3`

### プリセット保存先

QBDrummer のドラムマップ（プリセット）は、以下のフォルダに保存されます。   

%USERPROFILE%\Documents\VST3 Presets\MinMax\QBDrummer\Maps

※ `%USERPROFILE%` はユーザーごとに異なります  

（例：`C:\Users\YourName`）

---

## 🧪 動作確認済み DAW

- Studio One  
- Cubase  

※ 他の VST3 対応 DAW でも動作するはずです  

---

## ⚠️ 注意事項

- QBDrummer は **MIDI 専用 VST3 プラグイン**です  
- Audio の加工は行いません  
- 別途 **QBDrumMap** が必要です  

---

  
---

## ビルド要件

このプロジェクトは Steinberg VST3 SDK を使用した VST3 MIDI プラグインです。

ソースからビルドするには以下が必要です。

- Windows 10 以降
- Visual Studio 2022
- Steinberg VST3 SDK

VST3 SDK はこのリポジトリに**含まれていません**。
Steinberg の公式サイトからダウンロードしてください。

https://developer.steinberg.help/display/VST/VST+3+SDK

SDK のダウンロード後、開発環境に合わせてローカルの
VST3 SDK のパスを参照するようプロジェクトを設定してください。

---

## サードパーティ通知

本製品は Steinberg VST3 SDK を使用しています。
VST は Steinberg Media Technologies GmbH の商標です。

---

## 📄 ライセンス

MIT License

---

## ✍️ 作者

MinMax
