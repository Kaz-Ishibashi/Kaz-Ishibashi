# 石橋 和大 ｜ Kazuhiro Ishibashi

名古屋工業大学の大学院で、声や話し方の特徴から認知症やパーキンソン病の兆候を捉えられるかを研究しています。

普段は Python で音声データを分析しています。研究を進める中で、何度も同じ作業を繰り返していることに気づくと、小さなツールを作ることがあります。

## 研究の合間に作ったもの

### [RecoverAUFromOpenFace](https://github.com/Kaz-Ishibashi/RecoverAUFromOpenFace)　`C++` `Python`

OpenFace で動画を解析した後に、顔の各部位の動き（Action Unit）の出力を忘れたときに使うツールです。保存済みの画像特徴量と顔の特徴点の座標から、動画全体を解析し直さずに動きを推定します。

### [translate_azure](https://github.com/Kaz-Ishibashi/translate_azure)　`Python` `PowerShell`

英語の論文を読むとき、翻訳サービスに文章を少しずつ貼り付ける手間を減らしたくて作りました。コマンドを一つ実行すると、Azure AI Translator で英文ファイルを日本語に翻訳し、結果をファイルに保存してクリップボードにもコピーします。
