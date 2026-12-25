# MD_Kakeibo

日々の収支と、定期的な口座残高を見返すための、無料・広告なしのアプリです。

**配布版：1.1.3** / Android code 11。[Windows版ZIP](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_Kakeibo-Windows-x64.zip) ・ [全リリース・更新履歴](https://github.com/MD0616/MD_Tools/releases)

## Androidの更新・インストール

**今までのMD版を使っている方は、アプリを削除しないでください。** [従来版の更新用APK](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_Kakeibo-Android-Update.apk)で上書き更新します。同じ旧署名の従来版が対象で、通常の更新にバックアップの書き出し・再取込は必要ありません。

[9アプリまとめて取得](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_Tools-Android-Update.zip) ・ [Obtainiumでまとめて更新する手順](../../guides/INSTALL.md)

これから使う方・今回のGitHub公開版を既に入れた方は、[新規・公開版の更新用APK](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_Kakeibo-Android.apk)を使ってください。従来版用のAPKやObtainium設定とは署名が異なります。

## できること

- 支出・収入・給与明細と更新される入力履歴
- レシート画像の読取と拡大表示
- サブスク、口座残高の履歴、外貨・暗号資産の換算
- 給与の基本給・手当・年末調整・社会保険・持株会などを、明細の項目名と金額で入力
- 給与天引きの給食費を食費へ集計し、手取り額からの二重控除を防止

新しい給与は「記録」の種類を「給与」にして入力します。必要な項目だけ折り畳みを開き、「＋」で項目を追加、「…」で名称・集計先・削除を操作できます。最後に明細の差引支給額を入れると計算結果と照合できます。[給与明細の具体的な入力手順](GUIDE.md#給与明細を入力する)

## 実際の画面

<img src="assets/screenshots/android-salary-light-1.1.3.png" alt="Android 16・ライト配色の給与明細。架空の手当・所得税・年末調整の入力欄" width="300">
<img src="assets/screenshots/android-salary-dark-1.1.3.png" alt="Android 16・ダーク配色の給与明細。架空の年末調整の還付と住民税の入力欄" width="300">

**1.1.3／Android 16エミュレーター**での給与入力画面。左（上）はライト、右（下）はダーク配色です。架空の試験用データを使用しています。年末調整の還付はマイナスで入力し、「…」から符号も変更できます。個人の給与明細や資産は画像へ含めていません。

<img src="assets/screenshots/android-accounts.png" alt="Androidの口座・残高（REVIEWで始まる検証用口座・数量）" width="300">

Androidの口座・残高（REVIEWで始まる検証用口座・数量）。撮影：2026-12-20の検証版。現在の配色・操作名と異なる場合があります。

画面例にある試験用の名前・金額・原稿は、初回起動時には登録されません。

## 最初の使い方

1. ホームの「＋ 収支を記録」から日付・金額・分類を入れます。
2. 過去と同じ店や内容は履歴候補から選びます。候補は現在の記録から整理されます。
3. 「サブスク・定期入力」で定期入力を設定します。
4. 預金や株・暗号資産は「資産」タブ、またはホームの「口座・資産」で口座を作り、確認した日時と通貨・数量を記録します。
5. 換算ボタンで取得したレートを確認し、必要なときだけ適用します。

残高は記録日時の手動入力です。銀行・証券口座へのログインや自動照会はしません。換算値は売買価格・利益・税額の確定値ではありません。

[インストール・更新](../../guides/INSTALL.md) ・ [操作とデータ保存](GUIDE.md) ・ [更新内容](CHANGELOG.md)

## 利用条件・データ

提供者：[MD0616](https://github.com/MD0616)。問い合わせ・不具合報告：[GitHub Issues](https://github.com/MD0616/MD_Tools/issues)。パスワード、個人の原稿、口座番号やバックアップ一式を公開投稿しないでください。

[利用条件](TERMS.md) ・ [プライバシー](PRIVACY.md) ・ [第三者ライセンス](LICENSES.md)
