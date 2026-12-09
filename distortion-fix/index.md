---
layout: default
lang: ja
section: distortion-fix
title: ShapeKey Distortion Fix
---

<iframe class="guide-video"
  src="https://www.youtube-nocookie.com/embed/VBx3KxtD_Q8?playsinline=1"
  title="ShapeKey Distortion Fix 紹介"
  width="560" height="315"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="encrypted-media; picture-in-picture"
  allowfullscreen></iframe>

[BOOTHの商品ページ](https://lowteq.booth.pm/items/9328455)

## インストール

ShapeKey Distortion Fixは **Lowteq Breasts ShapeKey Transfer** に同梱されています。ダウンロードしたZIPファイルをBlenderにD&Dでインストールします。

## 何ができる？

シェイプキーで歪んだ衣装や装飾の形を、Basisなどの基準キーを元に補正できます。

## 使い方

衣装のメッシュを選び、対象のシェイプキーをアクティブにした状態で**編集モード**に入ります。**Lowteq**タブ内の**ShapeKey Distortion Fix**を開きます。

補正したい範囲の頂点を選択します。

**基準キー**を指定します。空欄のときは **Basis** が使われます。**Fix**を押すと補正されます。**選択外への影響**がONの場合はプレビューが開きます。

プレビューでは **Alt＋ホイール** でつなぎ幅を調整します。**周囲に合わせる**を切り替えて、補正した部分と周りの形のつながりを確認できます。形が整ったら **Enter** で確定、**Esc** で取り消します。

### オプション

* **周囲に合わせる** をONにすると、選択範囲の外にある周囲の形状になじむように、選択した部分が変形します。
* **選択外への影響** をONにすると、選択範囲の外側も、設定したつなぎ幅の範囲で補正されます。
* **接続のみ** をONにすると、選択範囲の外側への補正が、選択した部分とつながっている範囲に限られます。分離したパーツには影響しません。

![接続のみと選択外への影響がON、周囲に合わせるがOFFの設定](images/connector-settings.png)

単体パーツの歪みを補正する場合は、「接続のみ」をON、「周囲に合わせる」はOFFで実行します

<div class="guide-comparison">
  <figure>
    <figcaption>Fix前</figcaption>
    <a href="images/connector-before.jpg"><img src="images/connector-before.jpg" alt="接続金具のFix前" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>Fix後</figcaption>
    <a href="images/connector-after.jpg"><img src="images/connector-after.jpg" alt="接続金具のFix後" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
</div>

![周囲に合わせる、選択外への影響、接続のみがONの設定](images/strap-settings.png)

歪みが気になる区間の頂点を部分的に選択して補正するとき「周囲に合わせる」をONにします

<div class="guide-comparison">
  <figure>
    <figcaption>Fix前</figcaption>
    <a href="images/strap-before.jpg"><img src="images/strap-before.jpg" alt="肩ストラップのFix前" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>Fix後</figcaption>
    <a href="images/strap-after.jpg"><img src="images/strap-after.jpg" alt="肩ストラップのFix後" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
</div>
