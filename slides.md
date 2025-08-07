---
marp: true
paginate: true
theme: kdx
style: |
  section.lead h1 {
    text-align: center;
    font-size: 3em;
  }
  section.lead p {
    text-align: center;
    font-size: 1em;
  }
  section.small-title1 h1 {
    font-size: 2em !important;
  }
  section.small-title2 h1 {
    font-size: 1.8em !important;
  }
  section.small-title3 h1 {
    font-size: 1.2em !important;
  }
  section.small-title4 h1 {
    font-size: 1.1em !important;
  }
  section.small-text li {
    font-size: 0.8em !important;
  }
  .image-container {
    text-align: center;
  }
---

<!--
_class: lead
_paginate: false
-->

# SRE NEXT 2025 Recap

クラウド構築運用部
結城清太郎

---

# 概要

- 公式
  - https://sre-next.dev/2025/
- 会場
  - TOC有明
    - 普通の会場という感じ
- 日時
  - 7月11日・12日（金・土）
  - 通院で遅くなり11日の午後から参加
- その他
  - まるさんには遭遇した

---

# レポート・ブログ

- https://blog.sre-next.dev/entry/2025/07/16/110000
- https://zenn.dev/r4ynode/articles/srenext2025-documents

---

# 写真

<div class="image-container">
<img src="entrance.jpg" height="500" />
</div>

---

# 写真

<div class="image-container">
<img src="bento.jpg" height="500" />
</div>

---

# 写真

<div class="image-container">
<img src="meshi.jpg" height="500" />
</div>

---

# 写真

<div class="image-container">
<img src="party.jpg" height="500" />
</div>

---

# 写真

<div class="image-container">
<img src="keshiki.jpg" height="500" />
</div>

---

# 写真

<div class="image-container">
<img src="cards.jpg" height="500" />
</div>

---

<!--
_class: lead
_paginate: false
-->

# セッション紹介

---

# クラウド開発の舞台裏とSRE文化の醸成

- 発表者: 長野雅広, さくらインターネット株式会社
- [セッション](https://sre-next.dev/2025/schedule/#slot090)
- [動画](https://www.youtube.com/watch?v=tu--Xx04R9E)
- [資料](https://speakerdeck.com/kazeburo/sre-next-2025-lunch-session)

---

# クラウド開発の舞台裏とSRE文化の醸成

- さくらのクラウドはデジタル庁からガバメントクラウドの条件付き認定を受けた
- デジタル庁が定める技術要件を全て満たす
  - 要件は17項目、約300件の技術要件からなり、これらを「全て」満たす必要がある
- チームのスケーラビリティ向上への取り組み
  - 認定を受けた時点の開発チームの人数は約10人強
  - ガバメントクラウドの技術要件を基に、チームを4〜6チームに分割
  - オーナー、テックリード、支援者といった役割を明確化
  - PdM、EM、テクノロジー室の導入

---

# クラウド開発の舞台裏とSRE文化の醸成

- API・IAM
- コンテナ・サーバーレス
  - さくらのAppRun
  - KubernetesとKnativeを採用
- モニタリング・オブザーバビリティ
  - ログ基盤をApache IcebergとTrinoで構築
- IaaS基盤の信頼性
  - 古いPerlやシェルスクリプトで構成されていたクラウド基盤をGo言語に置き換え

---


<!--
_class: small-title2
-->

# 複雑なシステムにおけるUser Journey SLOの導入

- 発表者: 土屋健司, 株式会社メルカリ
- [セッション](https://sre-next.dev/2025/schedule/#slot092)
- [動画](https://www.youtube.com/watch?v=6a5-8croaTA)
- [資料](https://speakerdeck.com/yakenji/sre-next-fu-za-nasisutemuniokeruuser-journey-slonodao-ru)

---

<!--
_class: small-title2
-->

# 複雑なシステムにおけるUser Journey SLOの導入

- User Journey SLO = お客さま目線のSLO
- 1 User Journey, 1 single SLO
- クリティカルな障害 = お客さまに提供したいコア機能が提供できなくなるような障害
- 障害注入でクリティカルナAPIを探索

---

<!--
_class: small-title3
-->

# 〜『世界中の家族のこころのインフラ』を目指して”次の10年”へ〜 SREが導いたグローバルサービスの信頼性向上戦略とその舞台裏

- 発表者: 杉本浩平, 株式会社MIXI
- [セッション](https://sre-next.dev/2025/schedule/#slot083)
- [動画](https://www.youtube.com/watch?v=w9DsBHDG4XI)
- [資料](https://speakerdeck.com/kohbis/towards-the-next-decade-enhancing-global-service-reliability-through-sre)

---

<!--
_class: small-title3
-->

# 〜『世界中の家族のこころのインフラ』を目指して”次の10年”へ〜 SREが導いたグローバルサービスの信頼性向上戦略とその舞台裏

- 「みてね」を海外展開してからレイテンシーが問題になった
- 改善策
  - S3の署名付きURLをクライアントサイドにキャッシュ
  - S3 Transfer Accelerationの導入
  - キャッシュポリシーを無効化したCloudFrontをフロントに導入
- マルチリージョンの導入
  - セカンダリリージョンはリードレプリカ
  - Amazon Aurora Global Databaseを使ってクロスリージョンレプリケーション
  - Route 53のLatency-based routingを導入
  - Amazon CloudFront Origin Shieldを導入

---

<!--
_class: small-title3
-->

# ARR150億円、エンジニア140名、27チーム、17プロダクトから始めるSLO

- 発表者: 佐藤沢彦, SmartHR SRE
- [セッション](https://sre-next.dev/2025/schedule/#slot083)
- [動画](https://www.youtube.com/watch?v=lB0LXKNgcMc)
- [資料](https://speakerdeck.com/satos/sre-next-arr150yi-yuan-ensinia140ming-27timu-17hurotakutokarashi-meruslo)

---

<!--
_class: small-title3
-->

# ARR150億円、エンジニア140名、27チーム、17プロダクトから始めるSLO

- 導入の最大の課題は、1名しかいないSREに対して組織規模(140名)が大きすぎたこと
  - SREはSLOのイネイブリングのみを行う
- SLOを徹底的にシンプルにする
  - エラーバジェットを管理しない
  - バーンレーンアラートを設定しない
  - リリースのコントロールをしない
- SLOを違反している or していない
  - 1スプリントに1回SLO違反 → SLOを緩める or 次スプリントで対応
- 大規模障害が発生し、ようやく活用されることに

---

<!--
_class: small-title3
-->

# オンコール入門〜ページャーが鳴る前に、あなたが備えられること〜

- 発表者: 高橋祐輝, 株式会社MIXI
- [セッション](https://sre-next.dev/2025/schedule/#slot067)
- [動画](https://www.youtube.com/watch?v=m4LdSuh3hTo)
- [資料](https://speakerdeck.com/yktakaha4/before-the-pager-rings)

---

<!--
_class: small-title3
-->

# オンコール入門〜ページャーが鳴る前に、あなたが備えられること〜

- オンコールのオンボーディングの話
- 漠然とした不安
  - 日々の業務だけではシステム理解を深めるのが難しい
  - ページャーが鳴ったらどうすればいいか分からない
  - 課題を感じているのが自分だけではないかという懸念
- 対策
  - システムへのメンタルモデル強化
    - 通信の流れ図を作成する
  - データ・ログ参照チートシートを作成
  - アラート定義とRunbook読み込み

---

<!--
_class: lead
_paginate: false
-->

# ご清聴ありがとうございました。
