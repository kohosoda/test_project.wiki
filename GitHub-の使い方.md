### 効率的にコードの保管/修正が行えるサービス
・変更履歴をすべて保存しており、好きなバージョンに戻ったり、特定の修正を削除したりすることができる。<br>
・同一のファイルを複数人が同時に修正した場合でも、ファイル内で変更箇所が被らなければ同時に修正を反映できる。<br>
・変更があったファイルを自動検知、そして修正箇所のみを色付きで強調してくれるので、効率的にコードレビューができる。<br>

### GitHub 入門者向けサイト
-【GitHub超初心者入門】この前初めてGitHubを使い始めたエンジニア見習いが書くGitHubの使い方と実践  
https://qiita.com/nnahito/items/565f8755e70c51532459  
-【Git】オレならこう説明する！Git初心者への用語説明  
https://qiita.com/nnahito/items/e546b27f73e7be131d4e

### GitHub を利用してローカル環境で開発する
1. レポジトリの main ブランチから、編集用のブランチ (例. test ブランチ) を作成する。
<img src="https://github.com/kohosoda/test_project/wiki/images/image_branch.png" width="700px">
<br><br>

2. ローカル環境にコードをコピーする。(Git の用語で「クローンする」と言う。)
```
git clone -b <ブランチ名> <レポジトリ>
(例) git clone -b test https://github.com/kohosoda/test_project.git
```
3. ローカル環境でコード修正を行う。
<br><br>

4. ローカル環境内の「ステージングエリア」にコード修正を反映させる。
```
git add <ファイルのパス>
(例1: text.txt を選択) git add text.txt
(例2: カレントディレクトリ配下の全てのファイルを選択) git add .
```

5. ローカル環境内の「ローカルレポジトリ」にコード修正を反映させる。
```
git commit -m <コメント>
(例) git commit -m "変数の宣言方法を修正"
```

6. 「リモートレポジトリ」(例. test ブランチ) にコード修正を反映させる。
```
git push origin <ブランチ名>
(例1: test ブランチを指定)     git push origin test
(例2: クローンしたブランチを指定) git push origin HEAD
```

7. main ブランチに「プルリクエスト」を出す。<br>
<img src="https://github.com/kohosoda/test_project/wiki/images/image_PR.png" width="800px"><br>
プルリクエストでは、<br>
・コードレビューを行う。<br>
・レビューを経てコード修正が承認されたら、main ブランチに反映させる。<br>
※このように、あるブランチ (例.test) を別ブランチ (main) に反映させることを「マージする」と言う。<br>