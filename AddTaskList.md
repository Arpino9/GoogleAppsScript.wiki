# AddTaskList：タスク追加

## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/AddTaskList.js">AddTaskList.js</a>

## 概要
<p>Google Apps Script(以下「GAS」と表記)で作成した、タスクの追加スクリプトです。<br>
タスクを指定した数だけ追加したリストを、Google ToDoリストに追加します。<br>
当スクリプトはGetTasksと併用することで真価を発揮します。<br>
<a href="https://github.com/Arpino9/GetTasks/blob/main/GetTasks">https://github.com/Arpino9/GetTasks/blob/main/GetTasks</a></p>

<p>タイトルの命名は、<s>みんな大好き</s>試験.comを参考にしています。<br>
<a href="https://www.itpassportsiken.com/">ITパスポート試験</a><br>
<a href="https://www.sg-siken.com/">情報セキュリティマネジメント試験</a><br>
<a href="https://www.fe-siken.com/">基本情報技術者試験</a><br>
<a href="https://www.ap-siken.com/">応用情報技術者試験</a><br>
<a href="https://www.ap-siken.com/">情報処理安全確保支援士(セキスペ)</a><br>
<a href="https://www.nw-siken.com/">ネットワークスペシャリスト(ネスペ)</a><br>
<a href="https://www.db-siken.com/">データベーススペシャリスト</a><br>
<a href="https://www.pm-siken.com/">プロジェクトマネージャ試験(プロマネ)</a><br></p>

<p>最初に試験ごとのタスクリストを全て追加するのが少し面倒ですが、<br>
設定した後はタスクアプリから「問x_(設問のキーワード)」のようにタスク名を設定して、正解できたら本日日付を完了日に設定してタスクを完了させるだけです！<br>
忘れかけた頃にGetTasksを使って再度復習すれば、より定着率が上がります。</p>

## 使い方
<p>1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a></p>

2. GASの設定項目から、リスト名とタスク数を設定してください。
![image](https://user-images.githubusercontent.com/77906739/231630141-c1440a4e-e274-4e89-9652-77de7e3cf166.png)

3. 必要に応じて、タスクのタイトルを設定してください(備考欄も設定可能です)。
![image](https://user-images.githubusercontent.com/77906739/231628792-c1e084e9-91f3-49d7-9396-009032482261.png)