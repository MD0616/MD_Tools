# MD_Password — 第三者ライセンス

プレビュー0.2.1。依存関係の確認日：2026-12-26。0.2.1で依存ライブラリの追加はありません。無料で商用利用・配布できる構成を使用し、必要な許諾文・通知を配布物へ同梱します。アプリ独自のソースコードや利用者のデータを公開するライセンスではありません。

## 使用する部品

直接参照するNuGetは[Microsoft.Maui.Controls 10.0.130](https://www.nuget.org/packages/Microsoft.Maui.Controls/10.0.130)です。.NET Runtime 10.0.16、.NET MAUI、Microsoft.Extensions、AndroidX、Kotlin等には、それぞれ使用版のMIT・Apache 2.0・BSD等の条件が適用されます。著作権表示・許諾文・必要なNOTICE等を保持します。

Excel・CSV取り込みは.NET標準APIで実装し、追加のExcel製品ライブラリは使用していません。追加の有料ライブラリ、広告SDK、解析SDKは導入していません。テンプレートのフォントは配布対象に指定していません。

## Windows版

[Windows App SDK 1.8.260529003](https://www.nuget.org/packages/Microsoft.WindowsAppSDK/1.8.260529003)、Windows SDK、[Win2D 1.4.0](https://www.nuget.org/packages/Microsoft.Graphics.Win2D/1.4.0)等のMicrosoft配布バイナリには、原文の再配布条件も適用されます。Windows向け完成アプリの一部として使用し、著作権表示の保持、対象OS、推奨・保証との誤認防止等の条件に従います。

Win2D 1.4.0は、この使用版のNuGetが指定するMicrosoft Win2D EULAを採用しています。別の版やリポジトリのMIT表示で、使用版バイナリの条件を置き換えていません。

## 許諾文の原文

アプリの「取込・バックアップ・設定」→「利用条件・プライバシー・ライセンス」から「第三者ライセンス原文」を閲覧できます。Windowsでは「Win2Dの配布条件」も表示できます。Windows ZIPの`legal`フォルダーにも原文を同梱します。各プラットフォームの配布物に含まれる原文を優先してください。

- Android：[第三者部品の通知](legal/third_party_notices.txt) ・ [.NET Runtimeの通知](legal/dotnet_runtime_android.txt)
- Windows：[第三者部品の通知](legal/windows_third_party_notices.txt) ・ [.NET Runtimeの通知](legal/dotnet_runtime_windows.txt) ・ [Win2D EULA](legal/win2d-license.txt)
- アプリ同梱説明：[利用条件](legal/terms.txt) ・ [プライバシー](legal/privacy.txt) ・ [商用配布と第三者ソフトウェア](legal/commercial.txt)

上記の説明は条件の概略です。原文の権利を縮小・変更せず、Samsung等の商標や取り込み元データに新たな再配布権を与えるものでもありません。

[利用条件](TERMS.md) ・ [プライバシー](PRIVACY.md)
