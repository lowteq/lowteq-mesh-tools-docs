---
layout: default
lang: ja
section: transfer
title: "Lowteq Breasts ShapeKey Transferの使い方"
---

[BOOTHの商品ページ](https://lowteq.booth.pm/items/9328455)

## インストール

ダウンロードしたzipファイルをBlenderにD&Dでインストール

## 何ができる？

アバターの胸シェイプキーを衣装にきれいに転送することができます。

## 使い方

Lowteqタブ内にLowteq Breasts ShapeKey Transferがあります

オブジェクトモードで**シェイプキーを転送したい衣装のメッシュを選択した状態**でLowteq Breasts Shapekey Transferを開きます
**転送元（素体）**&#x306B;アバター素体を設定

**キー一覧を更新**を押し、一覧を取得。転送したいシェイプキーをチェック✔します（胸の大きさ変更シェイプキーのみ）

![転送元と転送するシェイプキーを指定するパネル](images/transfer-settings.png)

愛莉のBreasts\_Flatのように別のシェイプキーが1.0になっていること前提のシェイプキーを転送したい場合は、**前提ありシェイプキー指定を追加**を押し**出力キー**にBreasts\_Flat、**前提キー**にBreasts\_Smallを設定します

**形状保持グループ**は形を保ちたい（主に硬いもの）があれば指定します。

**形状保持グループを編集**から編集モードに入ります。

![形状保持グループのColor IDを設定するパネル](images/shape-preservation-groups.png)

形を保ちたい一塊を選択してColorIDを**セット**します

オブジェクトモードに戻って**シェイプキーを転送**を押し実行します。

![Blenderの「シェイプキーを転送」ボタン](images/transfer-button.png)

処理には１分ほどかかります。

指定シェイプキーが衣装に転送されていることを確認してください🎉
