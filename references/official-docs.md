# 根拠資料の一覧

`designing-responsive-muse-ai-space-widgets` が参照する資料です。

AndroidとiOSの資料は、情報の選び方と配置の参考にします。muse.ai のSpaceがどのように撮影されるかは、対象の環境で確かめます。[references/boundaries.md](boundaries.md) の数値は、このSkillで設計の出発点として選んだものです。

## ウィジェットの設計

| 出典 | 資料の種類 | 確認できる範囲 |
| --- | --- | --- |
| [Widget quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/widget-quality)、[Widget sizing](https://developer.android.com/design/ui/mobile/guides/widgets/sizing) | Androidの設計ガイド | 対応する大きさと、配置を変える境界の決め方 |
| [Canonical widget layouts](https://developer.android.com/design/ui/mobile/guides/widgets/layouts) | Androidの配置例 | 内容に合わせたテキスト、リスト、グリッド等の使い分け |
| [Flexible widget layouts](https://developer.android.com/develop/ui/views/appwidgets/layouts)、[Glance](https://developer.android.com/develop/ui/compose/glance/build-ui) | Androidの実装例 | 幅と高さの組み合わせで配置を変える方法。比による分類はこのSkillでの応用です |
| [Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets) | Appleの設計ガイド | サイズごとの情報量、文字と余白の考え方。ptをCSS pxに読み替える根拠には使いません |

## ページの実装

| 出典 | 資料の種類 | 確認できる範囲 |
| --- | --- | --- |
| [Media Queries](https://www.w3.org/TR/mediaqueries-4/#mq-min-max)、[CSS Containment](https://www.w3.org/TR/css-contain-3/#container-lengths) | W3C仕様 | 範囲の端の扱い、コンテナ単位の軸ごとの参照先 |
| [Container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries)、[clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)、[env()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/env) | MDNの解説 | コンテナの指定、上下限、セーフエリア |
| [object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit)、[object-position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-position)、[Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) | MDNの解説 | 画像の切り抜きと表示幅に応じた画像の選択 |
| [loading](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img#loading)、[Browser-level image lazy loading](https://web.dev/articles/browser-level-image-lazy-loading) | MDNとweb.devの解説 | 画像の取得を遅らせる条件。撮影全体の失敗を説明するものではありません |
| [コントラスト](https://www.w3.org/TR/WCAG22/#contrast-minimum)、[色の使用](https://www.w3.org/TR/WCAG22/#use-of-color) | WCAG 2.2 | 通常の文字と背景のコントラスト比、色以外の手掛かり |

## muse.ai で確認した範囲

Android端末での検証結果と適用範囲は [references/appendix.md](appendix.md) にまとめました。対象のSpaceで確かめる手順は [references/verification.md](verification.md) にあります。
