---
layout: single
title: "StarPinWCS"
---

[English](en/) \| [GitHub リポジトリ](https://github.com/ysmr3104/manual-image-solver)

**StarPinWCS**（2.0.1 までの名前は Manual Image Solver）は手動プレートソルブツールです。画像上の星をユーザーが手動で同定し、TAN（gnomonic）投影の WCS（World Coordinate System）を算出して画像に適用します。

## 概要

astrometry.net や PixInsight の ImageSolver による自動プレートソルブが失敗する画像に対し、手動で星を同定して WCS を取得するためのツールです。


![メインダイアログ - 星登録済み]({{ site.baseurl }}/assets/images/manual-image-solver/05_stars_registered.jpg)

## 主な機能

- **組み込みカタログブラウザ**: ナビゲーション星（50 明るい星）、メシエ天体（M1〜M110）、88 星座の構成星リスト — 画像クリック後にカタログからダブルクリックで素早くペアリング
- **日本語星座名表示**: カテゴリドロップダウンに日本語の星座名を併記
- **ギリシャ文字凡例**: バイエル符号のギリシャ文字対応表を星テーブル上部に表示
- **直感的な操作**: クリックで星選択、ドラッグでパン（モード切替不要）
- **ストレッチ切替**: None / Linked / Unlinked の 3 モードをワンクリックで切替
- **19 段階ズーム**: マウスホイール（マウス位置中心）、Fit / 1:1 ボタン、+/- ボタン
- **表示回転**: 縦構図画像向けに 90°/180°/270° の表示回転（座標は正しく処理される）
- **ソート可能な星テーブル**: RA と DEC を別列に分離、ヘッダクリックでソート — 誤同定の発見が容易に
- **天の極対応**: CRVAL 推定に 3D 単位ベクトル平均を使用し、天の極を含む画像に正しく対応
- **候補星サジェスト**: Solve 後、カタログ星の予測位置をオレンジ色のマーカーで画像上に表示 — マーカー付近をクリックするとカタログリストで自動ハイライト
- **セッション復元**: 前回の星ペアデータを自動保存し、次回起動時に復元可能
- **Export / Import**: 星ペアデータを JSON ファイルに書き出し・読み込み
- **Sesame 検索**: 天体名から CDS Sesame データベースで RA/DEC を自動取得
- **セントロイド計算**: クリック位置から輝度重心法で星の中心に自動スナップ

## インストール

### リポジトリからインストール（推奨）

1. PixInsight のメニューから **Resources > Updates > Manage Repositories** を開く
2. **Add** をクリックし、以下の URL を入力:
   ```
   https://ysmrastro.github.io/pixinsight-scripts/
   ```
3. **OK** で閉じ、**Resources > Updates > Check for Updates** を実行
4. PixInsight を再起動

### 手動インストール

1. このリポジトリを clone またはダウンロード
2. PixInsight で **Script > Feature Scripts...** を開く
3. **Add** → `manual-image-solver/javascript/` ディレクトリを選択
4. **Done** で閉じる → **Script > ysmrastro > StarPinWCS** がメニューに追加される

## 旧 ManualImageSolver をお使いの方へ

PixInsight の ImageSolver と紛らわしいため、3.0.0 で **StarPinWCS** に改名しました。メニューは **Script > ysmrastro > StarPinWCS** です。更新リポジトリは旧 ManualImageSolver を配信しなくなりました。StarPinWCS 3.1.1 以降を更新で入れると、入っている ManualImageSolver（と、配信を終えた SplitImageSolver）は、更新のときに自動で消えます。更新以外で入れた場合は、PixInsight のインストール先の `src/scripts/ManualImageSolver` フォルダ（macOS では通常 `/Applications/PixInsight/src/scripts/ManualImageSolver`）を削除し、再起動してください。保存してあった作業は引き継がれます。

## 通信

外部プログラムは起動しません。**Search** は PixInsight 自身の通信機能で、天体名を CDS Sesame に問い合わせます。通信は HTTPS のみで、送るのは入力した天体名だけです。パッケージに同梱の `README.txt` に、通信先と書き込むファイルをすべて書いてあります。

## 使い方

### 1. スクリプトを起動する

PixInsight で対象画像を開き、**Script > ysmrastro > StarPinWCS** を実行します。

ダイアログが開き、ストレッチ済みの画像プレビューと右側のカタログブラウザパネルが表示されます。

![メインダイアログ - 初期状態]({{ site.baseurl }}/assets/images/manual-image-solver/01_gui_initial.jpg)

前回のセッションデータが残っている場合は、復元するかどうかの確認ダイアログが表示されます。

<img src="{{ site.baseurl }}/assets/images/manual-image-solver/07_restore_dialog.jpg" alt="セッション復元ダイアログ" width="480">

### 2. 星を登録する

画像上の星を**クリック**すると、セントロイド計算で星の中心に自動スナップします。ステータスバーにカタログからの選択を促すメッセージが表示されます。

**カタログから選択**: **Category** ドロップダウンで星座やカテゴリを選び、リスト内の天体を**ダブルクリック**するとペアリングされます。

<img src="{{ site.baseurl }}/assets/images/manual-image-solver/03_catalog_selection.jpg" alt="カタログ選択ワークフロー" width="640">

Category ドロップダウンには日本語の星座名が併記されているので、星座の特定が容易です。

<img src="{{ site.baseurl }}/assets/images/manual-image-solver/02_catalog_dropdown.jpg" alt="日本語星座名付きドロップダウン" width="420">

**手動入力**: **Manual...** ボタンをクリックすると座標入力ダイアログが開きます。**天体名**を入力して **Search** をクリックすると CDS Sesame データベースから RA/DEC が自動入力されます。RA/DEC を直接入力することもできます。

<img src="{{ site.baseurl }}/assets/images/manual-image-solver/04_star_dialog.jpg" alt="星座標入力ダイアログ" width="640">

#### 座標入力フォーマット

| 項目 | フォーマット例 |
|---|---|
| RA（HMS） | `05 14 32.27` / `05:14:32.27` |
| RA（度数） | `78.634` |
| DEC（DMS） | `+07 24 25.4` / `-08:12:05.9` |
| DEC（度数） | `7.407` / `-8.202` |

### 3. Solve を実行する

4 星以上を登録したら **Solve** ボタンをクリックします。WCS フィッティングが実行され、各星の残差が表示されます。Solve 後はカタログ星の予測位置がオレンジ色のマーカーで画像上に表示され、追加の星ペアリングが容易になります。

### 4. WCS を適用する

**Apply to Image** をクリックすると、WCS がアクティブ画像に直接適用されます。

Process Console にはフィット結果の詳細（各星の残差、画像四隅の座標、FOV、回転角度など）が表示されます。

![Process Console 出力]({{ site.baseurl }}/assets/images/manual-image-solver/06_process_console.jpg)

### 操作ヒント

- **星選択**: 画像上をクリック（セントロイドで自動スナップ）
- **カタログペアリング**: 星クリック後、カタログの天体をダブルクリックでペアリング
- **手動入力**: カタログにない天体（NGC 天体など）は **Manual...** ボタンから Sesame 検索で入力
- **パン**: 左ボタンドラッグ、または中ボタンドラッグ
- **ズーム**: マウスホイール（マウスカーソル位置を中心にズーム）
- **ズームボタン**: Fit（ウィンドウにフィット）、1:1（等倍）、+（拡大）、-（縮小）
- **回転**: ↺ / ↻ ボタンで表示回転（縦構図画像に便利）
- **ストレッチ切替**: ツールバーの STF: None / Linked / Unlinked ボタン
- **星の編集**: テーブル行をダブルクリック、または選択して **Edit...**
- **星の削除**: 選択して **Remove**
- **Export / Import**: 星ペアデータを JSON ファイルに保存・読み込み

## ライセンス

[MIT License](https://github.com/ysmr3104/manual-image-solver/blob/main/LICENSE)

## 支援について

スクリプトは無料で公開しています。開発の継続を応援いただける方は [GitHub Sponsors](https://github.com/sponsors/ysmr3104) からご支援いただけます。
