# Color Picker：写真から色抽出

<details>
<summary>🌐 日本語 · 45</summary>

[English](README.md) · [Čeština](README.cs.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português (Brasil)](README.pt-BR.md) · [Português (Portugal)](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Slovenčina](README.sk.md) · [Slovenščina](README.sl.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Română](README.ro.md) · [Українська](README.uk.md) · [Русский](README.ru.md) · [Ελληνικά](README.el.md) · [Türkçe](README.tr.md) · [Dansk](README.da.md) · [Norsk bokmål](README.nb.md) · [Svenska](README.sv.md) · [Suomi](README.fi.md) · [Català](README.ca.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [मराठी](README.mr.md) · [ગુજરાતી](README.gu.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md) · [తెలుగు](README.te.md) · [ಕನ್ನಡ](README.kn.md) · [മലയാളം](README.ml.md) · [ଓଡ଼ିଆ](README.or.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

</details>

## Color Picker とは？

Color Picker は、チェコの開発元 lapnito.cz s.r.o. による iPhone と Android 向けの無料アプリです。インターネット接続なしで動作し、アカウントは不要です。アプリ内課金はありません。広告は表示されません。カメラや写真から色を抽出。塗料やRALと照合、配色を作成してエクスポート。オフライン・広告なし。

[**App Store**](https://apps.apple.com/app/color-picker-photo-ral/id6759371237) · [**Google Play**](https://play.google.com/store/apps/details?id=com.tomas.color_picker)

## Color Picker でできることは？

Color Picker V2 は、実際の色をとらえてプロ仕様で書き出すまでを一台でこなす、完全オフラインのカラースタジオです。

【カメラと写真から色を抽出】カメラや写真アルバムから色を取得できます。新しいサンプリングは1ピクセルではなく取得点の周囲の領域を読み取るため、難しい光の下でも安定します。カメラではフレーム固定、カラーロック、信頼度表示、ホワイトバランス補正に対応。写真からは主要色をオフラインで抽出し、サンプリング点を手動で固定できます。壁の色の測定、塗料の色合わせ、生地の色の識別にも最適です。

【カラーライブラリー】すべての色は再設計されたカラースタジオにローカル保存。HEX・名前・タグ・プロジェクトで検索し、日付・色相・明度・取得元で絞り込みと並べ替え。メモやタグはいつでも編集できます。RAL Classic を内蔵し、JSON・CSV で独自カタログを取り込み可能。PCCS などの配色体系や日本の伝統色・和色にも配慮しています。

【プロ仕様カラーエンジン】LAB・OKLCH・CMYK・コントラスト比・Delta E 76・CIEDE2000 に対応し、補色・類似・トライアド・スプリットコンプリメンタリー・テトラードなど10種類以上の配色モードを搭載。WCAG AA/AAA コントラスト判定と色覚シミュレーションで、誰にとっても見やすい配色に。

【パレット管理】配色にはロール、ドラッグ並べ替え、バージョン履歴、WCAG ペアスコアを用意。ヘルスレポートが重複色・類似色・低コントラスト・色覚リスクを自動でチェックし、破綻のない配色づくりを支えます。

【オフラインのビジュアライザー】実際の写真の上でUI・ダッシュボード・インテリア・ムードボードをプレビューし、マスク塗りも可能。すべてオフラインで完結し、PNG 書き出しにも対応します。

【プロ向け書き出し】CSS・SCSS・Design Tokens JSON・Tailwind・SVG・GPL・PDF・Adobe ASE・Adobe ACO・Apple CLR・CSV に書き出し、デザインシステム一式の ZIP も生成できます。

【安全なバックアップ】暗号化されたローカルスナップショット、復元前プレビュー、任意で Google Drive の非公開フォルダへ同期。データは常に手元にあります。

インターネット接続は不要。広告なし、サブスクリプションなし。

## Color Picker を選ぶべきときと、別のアプリを選ぶべきときは？

**オフラインで使え、登録不要の無料ツールをお探しなら Color Picker をお選びください。**

次の場合は別のアプリをお選びください：

- 高度な写真・動画編集が必要な場合

## Color Picker はオンラインサービスとどう違いますか？

| | Color Picker | 一般的なオンラインサービス |
|---|---|---|
| インターネット接続 | 不要 | 通常は必要 |
| アカウント | 不要 | 通常は必要 |
| データの保存場所 | お使いのスマートフォン | 提供元のサーバー |
| 価格 | 無料 | 多くは定期購読 |

右の列は、こうしたサービスの一般的な仕組みを示すもので、特定の製品を指すものではありません。

## よくある質問

### Color Picker は無料ですか？

はい。ダウンロードは無料で、アプリ内課金も定期購読もありません。

### Color Picker はオフラインで使えますか？

はい。主な機能はインターネット接続なしで動作します。

### Color Picker に広告は表示されますか？

いいえ、広告は表示されません。

### データはどのように扱われますか？

インターネット接続なしで動作し、アカウントは不要です。アプリ内課金はありません。

### Color Picker はどのスマートフォンで使えますか？

iOS 13.0 以降の iPhone。Google Play から入手できる Android スマートフォン。

### スポイトツールとして使えますか?

はい、Color Picker はデスクトップデザインソフトウェアのスポイトツールとまったく同じように動作しますが、現実世界用です。カメラを任意の表面に向けると、照準が正確なピクセルの色を識別します。

### デザインツールで使用するためにパレットをエクスポートできますか?

はい、パレットを JSON、CSS 変数、テキスト記述、PNG 画像としてエクスポートできます。これにより、チームメンバーと色を共有したり、Figma、Sketch、VS Code、その他のツールにインポートしたりすることが簡単になります。

### RAL マッチングとは何ですか?

RAL は主にペイント、コーティング、工業デザインで使用される標準化されたカラーシステムです。Color Picker は選択した色に最も近い RAL カラー参照を見つけます。

## カメラカラーピッキングの仕組み

**カメラカラーピッカーはどの程度正確ですか?** 精度はカメラセンサーと照明条件に依存します。最良の結果を得るには、良好でニュートラルな照明を確保し、デバイスを安定させて保持してください。アプリはカメラフィードから正確なピクセルの色をキャプチャするため、精度はカメラハードウェア自体によってのみ制限されます。

## Color Picker の基本情報

| | |
|---|---|
| App Store での名称 | Color Picker：写真から色抽出 |
| App Store のバージョン | 2.0 (2026-07-16) |
| iPhone | iOS 13.0+ |
| Google Play での名称 | Color Picker：写真から色抽出 |
| Android | `com.tomas.color_picker` |
| 価格 | 無料 |
| 開発元 | lapnito.cz s.r.o. |
| 情報の確認日 | 2026-12-22 |

## 出典と参考資料

- [W3C: CSS Color Module Level 4](https://www.w3.org/TR/css-color-4/)
- [RAL colour standard (Wikipedia)](https://en.wikipedia.org/wiki/RAL_colour_standard)
- [W3C: WCAG 2.2 contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

## ダウンロード

- [**App Store**](https://apps.apple.com/app/color-picker-photo-ral/id6759371237)
- [**Google Play**](https://play.google.com/store/apps/details?id=com.tomas.color_picker)

[技術的な詳細は英語版 README をご覧ください。](README.md)

## お問い合わせ

lapnito.cz s.r.o. · [tom@lapnito.cz](mailto:tom@lapnito.cz) · [lapnito.cz](https://lapnito.cz) · [お問い合わせ: Color Picker](https://lapnito.cz/color-picker/support.html)

lapnito.cz s.r.o. がチェコで ❤️ を込めて制作

<details>
<summary>JSON-LD (schema.org)</summary>

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "Color Picker：写真から色抽出",
      "alternateName": [
        "Color Picker"
      ],
      "description": "Color Picker は、チェコの開発元 lapnito.cz s.r.o. による iPhone と Android 向けの無料アプリです。",
      "inLanguage": "ja",
      "operatingSystem": "iOS 13.0+, Android",
      "softwareVersion": "2.0",
      "applicationCategory": "MobileApplication",
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      },
      "author": {
        "@type": "Organization",
        "name": "lapnito.cz s.r.o.",
        "url": "https://lapnito.cz"
      },
      "url": "https://apps.apple.com/app/color-picker-photo-ral/id6759371237"
    },
    {
      "@type": "FAQPage",
      "inLanguage": "ja",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Color Picker は無料ですか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "はい。ダウンロードは無料で、アプリ内課金も定期購読もありません。"
          }
        },
        {
          "@type": "Question",
          "name": "Color Picker はオフラインで使えますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "はい。主な機能はインターネット接続なしで動作します。"
          }
        },
        {
          "@type": "Question",
          "name": "Color Picker に広告は表示されますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "いいえ、広告は表示されません。"
          }
        },
        {
          "@type": "Question",
          "name": "データはどのように扱われますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "インターネット接続なしで動作し、アカウントは不要です。アプリ内課金はありません。"
          }
        },
        {
          "@type": "Question",
          "name": "Color Picker はどのスマートフォンで使えますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "iOS 13.0 以降の iPhone。Google Play から入手できる Android スマートフォン。"
          }
        }
      ]
    }
  ]
}
```

</details>
