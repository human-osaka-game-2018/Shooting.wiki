# 運用ルール
## まずはIssue作成
1. 作業を始める前にissueを作成する
2. 作業内容に応じたlabelを貼る
3. 担当者が決まっているものはその人をassignする
4. どのmilestoneに向けての作業なのかを設定する
## Pull Requests(PR)
1. 作業ブランチを作る
2. コードに変更を加える
3. 作業ブランチにpushする
4. 作業が終わったらmasterへのPRを出す
5. 他のメンバーからのレビューを受けて、masterにmergeしてもらう
## Work In Progress(WIP)の利用
1. 作業ブランチを作る
2. PRを出すために空commitを行ないpush。
3. その場でPRを作成する。
* タイトルの先頭には必ず`[WIP]`を付けておく。
* そのbranchでやることをDescriptionにチェックリストで書く。
* 他のメンバーはDescriptionを見て、方針が正しいかどうかレビューする。
4. 方針に問題無さそうなら作業を進める。ガンガンcommitしてガンガンpushしていく。この間も他のメンバーは自由にレビューする。
5. 作業が完了したらコミットログを整理してpush。ここまでに`git rebase -i`等を用いて初回の空コミットも纏めておく。
6. 3.で作成したPRのタイトルから[WIP]を外し、正式にレビュー依頼を出す。
7. 依頼されたメンバーは最終レビューを行ない、問題無ければmasterにmerge！

参考：
[ハップハザードGitLab運用ルール](https://gitlab.com/masters2018/haphazard/wikis/GitLab%E9%81%8B%E7%94%A8%E3%83%AB%E3%83%BC%E3%83%AB)