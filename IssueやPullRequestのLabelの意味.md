# Labelの意味

IssueやPullRequestの内容に応じてLabelを付与しています。  
それぞれの意味は以下のとおりです。

## bug 
+ 不具合に関する`Issue`や`PullRequest`付与されるラベル
+ トリアージ後 bug:Critical, bug:High, bug:Middle, bug:low に分類されます

## discussion
+ 実装方法や方針について意見を募集している`Issue`や`PullRequest`に付与されます。

## document
+ ドキュメント整備に関わる`Issue`や`PullRequest`に付与されます。

## duplicate
+ 重複。既に同様の`Issue`が投稿されていた場合に付与しIssueはクローズされます。

## enhancement
+ 機能強化、改善に関する`Issue`や`PullRequest`に付与されます。

## experimental
+ 正式に採用される前の試験的な実装についての`Issue`や`PullRequest`に付与されます。

## fix-me
+ 追加での修正が必要な`PullRequest`に付与されます。

## question
+ 本体の実装方針や本体の開発に関する質問がされているIssueに付与されます。

## ready-for-merge
+ マージ可能な`PullRequest`に付与されます。
+ ラベル付与後、数日たっても異論がなければマージされます。

## needs review
+ 取り込みまでにレビューが必要な`PullRequest`に付与されます。

## template
+ フロントのデザインテンプレートのTwigやJS、CSSに変更のある`PullRequest`に付与されます。

## wontfix
+ 修正しません。仕様の場合や他の理由により修正が不要となった`Issue`に付与しIssueはクローズされます。

## worksforme
+ 報告いただいた不具合などが再現しなかった`Issue`に付与しIssueはクローズされます。

## affected:xxx
+ プラグイン・テンプレートなどに影響する`PullRequest`に付与されます。