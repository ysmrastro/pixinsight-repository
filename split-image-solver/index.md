---
layout: single
title: "Split Image Solver（配信終了）"
---

[English](en/)

**Split Image Solver は配信を終了しました。** 最後の版は 2.0.2（PixInsight 1.9.4 以降）と 1.2.0（1.9.3 以前）です。更新リポジトリからは入手できません。

## インストール済みの場合

StarPinWCS 3.1.1 以降を更新で入れると、入っている SplitImageSolver は、更新のときに自動で消えます。更新以外で入れた場合は、PixInsight のインストール先にある `src/scripts/SplitImageSolver` フォルダを削除し、PixInsight を再起動してください。macOS の標準的な場所は次のとおりです。

```
/Applications/PixInsight/src/scripts/SplitImageSolver
```

再起動すると **Script > Astrometry > SplitImageSolver** のメニューが消えます。

## 代わりに使えるもの

- 通常の画角の画像: PixInsight 標準の **ImageSolver**
- 位置の手がかりがない画像: PixInsight 1.9.6 以降の **BlindSolver**
- 自動ソルブが失敗する画像: [StarPinWCS](../manual-image-solver/)
