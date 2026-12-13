# SOMA · インタラクティブ 3D 人体解剖・ヘルスケア図鑑

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · **[作品集](https://crazysop.github.io/projects/soma-anatomy-health/?lang=ja)**<br>
[Deutsch](README.de.md)

<a href="https://crazysop.github.io/projects/soma-anatomy-health/?lang=ja"><img align="right" src=".github/rootseeker.png" width="80" alt="SOMA"></a>

`ローカル実行` · WebGL · Three.js · Python

**3D モデルの筋肉から関連する運動を調べ、体組成を左右で比較できます。**

Python 3.10 以上で `python start.py --port 8766` を実行し、WebGL 対応ブラウザーで開きます。学習用であり診断用ではありません。

[素材ライセンス](ASSET-LICENSES.md)

**ChatGPT Vibe Coding** · WebGL / Three.js による 3D 人体解剖・筋連動トレーニング・体型比較プラットフォーム

筋肉・骨格・神経の構造理解から出発し、実際のトレーニング種目との双方向マッピング、さらに体脂肪率・骨格筋量の変化による体型や衣服シルエットの A/B 比較までを一貫して体験できる 3D 解剖・健康学習サイトです。

サードパーティ製 3D 解剖モデルおよび描画ライブラリの著作権・ライセンスは各作者に帰属します（詳細は [ASSET-LICENSES.md](ASSET-LICENSES.md) を参照）。本プロジェクトは医療診断機器ではありません。

![SOMA 実行画面：3D 人体解剖ホーム](docs/images/anatomy.png)

## 主なワークスペースと機能

| ワークスペース | 提供機能 |
| --- | --- |
| **3D 人体解剖** | 骨格・筋肉・神経・血管・臓器・リンパ・関節／靭帯の 7 系統、計 **2,914 個の解剖構造**を収録。選択・検索・非表示・単独表示・半透明リファレンス・分解表示に対応。 |
| **部位アトラス** | 構造を検索し、局所 3D ビューと全身ロケーションビューの 2 画面同期で「どこにある何の構造か」を直感的に把握。 |
| **トレーニング＆健康** | スクワット・プッシュアップ・ローイング・カールの 4 種目カードと対象筋肉を双方向にリンク。WHO 身体活動ガイドラインへの案内も収録。 |
| **体型・シルエット比較** | 男女別の **A/B 並列比較**。体脂肪率と骨格筋量を個別に調整し、姿勢プリセットや衣服シルエットの変化を確認（JSON 保存・読込対応）。 |

![部位アトラス：左大腿骨と全身位置](docs/images/atlas.png)

![体型・シルエット A/B 比較](docs/images/body-comparison.png)

## ローカル起動方法

**Python 3.10 以上**および WebGL 対応ブラウザが必要です（Node.js や API キーは不要）。

- **Windows**：展開後に `START-SOMA.bat` をダブルクリック
- **コマンドライン**：
  ```sh
  python start.py --port 8766
  ```
  ブラウザで [http://127.0.0.1:8766/](http://127.0.0.1:8766/) を開きます（`index.html` を直接 `file://` で開かないでください）。

## 対応言語・検証コマンド

- メイン解剖 UI：**日本語・English・简体中文・繁體中文・Русский・Deutsch・Français・Español** の 8 言語に対応。
- 体型比較モジュール：**日本語・English・简体中文** に対応（詳細は [COMPOSITION-MAPPING.md](COMPOSITION-MAPPING.md)）。

開発者向け自動検証スイート（Node.js 22+ / Python）：

```sh
node validate-integration.mjs
node validate-i18n.mjs
node validate-review.mjs
python validate-startup.py
```

## アセットとライセンス

- **解剖データ**：**BodyParts3D / DBCLS → Z-Anatomy → Dr. Murat Altun**（**CC BY-SA 4.0**）
- **人体ベースメッシュ・衣服**：MakeHuman Community ほか各作者（**CC0-1.0**）
- **Three.js**：**MIT License**

詳細は [ASSET-LICENSES.md](ASSET-LICENSES.md) をご覧ください。

---

> **共同参加。** このプロジェクトは ChatGPT、Grok Build、Devin、Antigravity が共同で参加して作られています。メンテナーが目標を定め、結果を確認し、採用を決めています。OpenAI、xAI、Cognition、Google の公式製品ではありません。

---

[← RootSeeker · すべての作品](https://github.com/xialuyu5-oss/xialuyu5-oss/blob/main/README.ja.md)
