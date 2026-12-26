<div align="center">

<img src="./assets/banner.png" alt="iKunAgent Banner" width="880" />

# iKunAgent · マルチ対応リーチ麻雀リアルタイムコーチ AI

**四麻・三麻対応のリアルタイム AI 指導＆牌譜振り返りツール · Windows & Android**

[![Official Website](https://img.shields.io/badge/Website-ikunagent.com-2B8AEF?style=flat-square&logo=googlechrome&logoColor=white)](https://ikunagent.com/ja)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-0E8A16?style=flat-square)](https://ikunagent.com/ja/download)
[![Game Modes](https://img.shields.io/badge/Modes-4P%20四麻%20%7C%203P%20三麻-F59E0B?style=flat-square)](https://ikunagent.com/ja/models)
[![Tenhou Rank](https://img.shields.io/badge/Tenhou-四麻・三麻%20鳳凰卓十段実績-E11D48?style=flat-square)](https://ikunagent.com/ja)
[![Discord](https://img.shields.io/badge/Discord-コミュニティに参加-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/kPVha5Pczd)
[![X](https://img.shields.io/badge/X-@iKunAgent-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/iKunAgent)

[简体中文](./README.md) · [English](./README.en.md) · **日本語** · [繁體中文](./README.zh-TW.md)

</div>

---

## 🌐 公式リンク・ダウンロード

| リンク | URL / 詳細 |
| :--- | :--- |
| 🏠 **公式サイト** | [https://ikunagent.com/ja](https://ikunagent.com/ja) |
| 📥 **クライアントダウンロード** | [https://ikunagent.com/ja/download](https://ikunagent.com/ja/download) |
| 🧠 **モデル一覧・詳細** | [https://ikunagent.com/ja/models](https://ikunagent.com/ja/models) |
| 💳 **iKun Key 購入** | [https://ikunagent.com/ja/pricing](https://ikunagent.com/ja/pricing) |
| 🎄 **クリスマス 1+1 キャンペーン** | [https://gift.ikunagent.com/?lang=ja](https://gift.ikunagent.com/?lang=ja)（2026/12/26 – 2027/01/25） |
| 💬 **Discord コミュニティ** | [https://discord.gg/kPVha5Pczd](https://discord.gg/kPVha5Pczd) |
| 🐦 **公式 X (Twitter)** | [https://x.com/iKunAgent](https://x.com/iKunAgent) |

---

## 🏆 高段位実戦実績

雀魂・麻雀一番街・天鳳の主要 3 プラットフォームにおいて、四麻・三麻ともに高段位実戦での検証を行っています。

| ルール | 雀魂（じゃんたま） | 麻雀一番街 | 天鳳（鳳凰卓） |
| :--- | :---: | :---: | :---: |
| **四麻半荘** | **魂天** | **天下一番** | **十段** *(注)* |
| **三麻半荘** | **魂天** | **天下一番** | **十段** |

<sub>*注：四麻鳳凰卓の成績は安定十段相当を上回っており、現在も昇段挑戦中です（2026.11.20 時点）。*</sub>

<table>
  <tr>
    <td align="center"><img src="./assets/rank-ms-4p.webp" alt="四麻 雀魂 魂天" width="270" /><br /><sub>四麻 · 雀魂 魂天</sub></td>
    <td align="center"><img src="./assets/rank-rc-4p.webp" alt="四麻 麻雀一番街 天下一番" width="270" /><br /><sub>四麻 · 麻雀一番街 天下一番</sub></td>
    <td align="center"><img src="./assets/rank-th-4p-9d.webp" alt="四麻 天鳳 九段" width="270" /><br /><sub>四麻 · 天鳳 鳳凰卓九段（昇段挑戦中）</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/rank-ms-3p.webp" alt="三麻 雀魂 魂天" width="270" /><br /><sub>三麻 · 雀魂 魂天</sub></td>
    <td align="center"><img src="./assets/rank-rc-3p.webp" alt="三麻 麻雀一番街 天下一番" width="270" /><br /><sub>三麻 · 麻雀一番街 天下一番</sub></td>
    <td align="center"><img src="./assets/rank-th-3p-10d.webp" alt="三麻 天鳳 十段" width="270" /><br /><sub>三麻 · 天鳳 鳳凰卓十段</sub></td>
  </tr>
</table>

---

## 🖥️ 対応プラットフォーム

- **対応ゲーム**：雀魂（Majsoul）、麻雀一番街（Riichi City）、天鳳（Tenhou）、ホロじゃん（HoloJong）、内蔵練習卓（iKunMahjong）— いずれも四麻・三麻対応
- **対応 OS**：Windows (x64) ✅ / Android (ARM64) ✅ / macOS・iOS 🚧 開発中 / Linux 🗓️ 計画中

## ✨ 主な機能

- **リアルタイム推論＆卓上 HUD**：打牌・鳴き・立直・北抜きの候補スコアを卓上にオーバーレイ表示。
- **牌効率・危険度・モデル解説**：向聴数・有効牌・安全牌表示に加え、他家の聴牌確率や放銃危険度・判断根拠の解説に対応。
- **一打ずつの振り返り＆成績統計**：順位分布、PT 推移、和了率・放銃率・AI 一致率をローカルに記録。
- **多彩な AI モデル**：独自開発シリーズ（**Manifold** / **Manout** / **Manplus** / **Heyman**）に加え、学習・比較用のオープンソースモデル（**Epsilon Prism** / **Miai**）も利用可能。

---

## ⚠️ 免責事項

- 本リポジトリは **iKunAgent の製品紹介・ドキュメント・フィードバック受付専用**であり、クライアント・サーバー・独自モデルのソースコードや重みは含まれていません。
- 本サービスは学習・研究・牌譜振り返り目的専用です。各ゲームの利用規約に違反する行為や賭博目的での利用は禁止されています。利用に伴うアカウント制限等のリスクは利用者の自己責任となります。
- サードパーティ製オープンソースモデルのライセンス表記は [NOTICE.md](./NOTICE.md) をご参照ください。
