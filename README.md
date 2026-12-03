# 打ちどころスロット 公開用ファイル

## 入っているもの
| ファイル | 中身 |
|---|---|
| index.html | トップページ（3機種へのリンク） |
| sogeki.html / kuraitsuki.html / tokugawa.html | ゲーム本体（効果音も埋め込み済み） |
| about.html | 運営者情報・お問い合わせ・免責 |
| privacy.html | プライバシーポリシー（AdSense審査に必要） |
| ads.txt | AdSense用（IDを入れる） |

## 公開手順（GitHub Pages・無料）
1. GitHubにアカウントを作る。
2. 新しいリポジトリを **「ユーザー名.github.io」** という名前で作る（Public）。
   ※ この名前にすると ads.txt がサイトの一番上に置かれ、AdSenseが読めます。
3. リポジトリの「Add file → Upload files」で、このフォルダの中身を全部ドラッグして Commit。
4. Settings → Pages → Branch を「main / (root)」にして Save。
5. 数分後に https://ユーザー名.github.io/ で表示されます。

## 公開前に1か所だけ書き換え
- about.html の「（ここにメールアドレスを入れてください）」を連絡先に変える。

## AdSense（広告）を入れる手順
1. https://adsense.google.com/ でサイトURL（https://ユーザー名.github.io）を登録して申請。
2. 発行された「ca-pub-数字16桁」を確認。
3. 全HTMLファイルと ads.txt の **XXXXXXXXXXXXXXXX** を、その16桁に置き換える（GitHub上で各ファイルを開いて鉛筆アイコンで編集できます）。
4. AdSense管理画面で「自動広告」をオンにすると、広告の位置はGoogleが自動で決めます。
5. 審査結果は数日〜数週間。通るまで広告は出ません。
