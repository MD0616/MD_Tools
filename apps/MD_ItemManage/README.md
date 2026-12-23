# MD_ItemManage

買った物・使っている物・手放した物を整理するための、無料・広告なしのアプリです。

**配布版：1.2.4** / Android code 8。[Windows版ZIP](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_ItemManage-Windows-x64.zip) ・ [全リリース・更新履歴](https://github.com/MD0616/MD_Tools/releases)

## Androidの更新・インストール

**今までのMD版を使っている方は、アプリを削除しないでください。** [従来版の更新用APK](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_ItemManage-Android-Update.apk)で上書き更新します。同じ旧署名の従来版が対象で、通常の更新にバックアップの書き出し・再取込は必要ありません。

[9アプリまとめて取得](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_Tools-Android-Update.zip) ・ [Obtainiumでまとめて更新する手順](../../guides/INSTALL.md)

これから使う方・今回のGitHub公開版を既に入れた方は、[新規・公開版の更新用APK](https://github.com/MD0616/MD_Tools/releases/latest/download/MD_ItemManage-Android.apk)を使ってください。従来版用のAPKやObtainium設定とは署名が異なります。

## できること

- 数量・セット購入、複数カテゴリ、写真
- カテゴリに応じた履歴入力と紐づけ
- 購入額・売却額の集計、処分・紛失の整理
- 品名や分類などを長押しして選択・コピー（Android）。品の画面は写真または「詳細」で開きます。

Androidで品名全体をコピーするには、文字を長押し → 必要に応じて「すべて選択」 → 「コピー」と操作します。英語表示では `Select all` → `Copy` です。[詳しい操作手順](GUIDE.md#品名などを選択してコピーする)

## 実際の画面

<img src="assets/screenshots/android-selection-light-1.2.4.png" alt="Android 16・ライト配色の持ちもの一覧で品名全体を選択し、Copyメニューを表示した画面" width="300">
<img src="assets/screenshots/android-selection-dark-1.2.4.png" alt="Android 16・ダーク配色のホームで品名を選択し、CopyとSelect allメニューを表示した画面" width="300">

**1.2.4／Android 16エミュレーター**での実操作画面。左（上）はライト配色の一覧で品名全体を選択、右（下）はダーク配色のホームをスクロールした後の長押しです。架空の試験データを使用しています。選択メニューの言語・項目は端末によって異なります。

<img src="assets/screenshots/android-home.png" alt="Androidのホーム・購入集計（空の記録）" width="300">

Androidのホーム・購入集計（空の記録）。撮影：2026-12-17の検証版。現在の配色・操作名と異なる場合があります。

画面例にある試験用の名前・金額・原稿は、初回起動時には登録されません。

## 最初の使い方

1. 「＋購入を記録」から商品名・数量・支払額を入力します。既に持っている品は金額なしでも登録できます。
2. カテゴリを選び、必要な中分類・小分類やメーカー等を追加します。
3. 写真や関連する品を紐づけます。セット購入は内訳と数量・金額の扱いを確認します。
4. 「購入集計」で分類ごとの購入・売却・差引を見返します。
5. 手放した品は売却・処分・紛失の状態で記録します。誤登録の削除とは分けて使います。

複数カテゴリの品は各分類へ計上されるため、カテゴリ別合計を足すと全体総額を超える場合があります。

[インストール・更新](../../guides/INSTALL.md) ・ [操作とデータ保存](GUIDE.md) ・ [更新内容](CHANGELOG.md)

## 利用条件・データ

提供者：[MD0616](https://github.com/MD0616)。問い合わせ・不具合報告：[GitHub Issues](https://github.com/MD0616/MD_Tools/issues)。パスワード、個人の原稿、口座番号やバックアップ一式を公開投稿しないでください。

[利用条件](TERMS.md) ・ [プライバシー](PRIVACY.md) ・ [第三者ライセンス](LICENSES.md)
