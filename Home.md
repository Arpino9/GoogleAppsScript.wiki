# タスク追加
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

3. 必要に応じて、タスク名を設定してください(備考欄も設定可能です)。
![image](https://user-images.githubusercontent.com/77906739/231628792-c1e084e9-91f3-49d7-9396-009032482261.png)


# Googleカレンダータスク取得(旧)
## 概要
<p>Google Apps Script(以下「GAS」と表記)で作成した、Googleカレンダーから一定期間内のタスクを取得するスクリプトです。<br>
使用用途としては、Googleタスクで資格試験の問題の解答状況を管理している場合などに、<br>
1年前に正解した問題(タスクが完了になった問題)を解き直すためにSpreadSheetに自動で書き出すことが可能です。<br>
そのため、別途SpreadSheetの準備が必要となります。</p>

<p>タスクの追加にはAddTaskListを使うと便利です。<br>
<a href="https://github.com/Arpino9/AddTaskList">https://github.com/Arpino9/AddTaskList</a></p>

## 使い方
### 1. Google ToDoリスト
1-1.Googleカレンダーから、ToDoリストを開きます。
![image](https://user-images.githubusercontent.com/77906739/231606542-71e2cc54-31d2-4c74-966d-14af84db41ba.png)

1-2.既にリストが存在する場合は、リスト名をクリックすると以下のように一覧が表示されます。<br>
対象とするリストを新規に作る場合は、一番下の[新しいリストを作成]を押下してリストを作成してください。<br>
![image](https://user-images.githubusercontent.com/77906739/231606334-9ef6be79-6c5e-4c9f-a690-a3add690ed42.png)


### 2.SpreadSheet側
以下のSpreadSheetをご自身のマイドライブにコピーしてください。<br>
ここで設定されたシートに、指定期間内のタスクが自動で書き出されます。<br>
なお、ここで定義される列は左から「ToDoリストのリスト名 / タスク名 / 完了した日付」です。<br>
<a href="https://docs.google.com/spreadsheets/d/1mIjaqf6hxt36ZsgNECdsshy7cOX1sCf9Qy4TCQ8XoAU/edit?usp=sharing">タスク一覧</a>

### 3.GAS側
<p>3-1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a></p>

3-2. 取得する期間、SpreadSheetのシート名、シートIDを設定します。
![image](https://user-images.githubusercontent.com/77906739/231603432-b5242567-2994-4564-8829-d022812dabe9.png)

3-3. 取得対象のリストを定義します。以下はパターンマッチングを利用した例で、リスト名は「基本情報_H13春_午前」のように命名できます。
![image](https://user-images.githubusercontent.com/77906739/231603733-e54977c9-589c-49e4-8085-a2b30ab09f21.png)

# メール仕分け用スクリプト
## 概要
<p>Google Apps Script(以下「GAS」と表記)で作成した、Gmailのラベル自動仕分け機能のスクリプトです。<br>
外部でのSpreadSheet読み込みなどは行っていないため、設定行を編集するだけで使えます。<br>
ラベルに紐付けるアドレスは部分一致で検索されます(@以降を設定しておくのがベターです)。<br>
該当するメールの取得方法は「指定されたメールの最終更新日(前回の処理終了日)以降」で、かつ「ラベルが付与されていないメール」に限定しています。<br>
(処理実行後に記録される最終更新日が判定元なので、新着かどうかは不問です)</p>

## 使い方

### 1.GAS側
<p>1-1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a></p>

1-2. 「3.ラベルとアドレスの紐づけ」以下にあるsortInfo変数にラベル名とアドレスを登録します。
![image](https://user-images.githubusercontent.com/77906739/231488906-aea555f1-3029-4600-8cf3-e56f1cb84773.png)

### 2.Gmail側
2-1. Gmailのラベルから、[＋]を押下します。
![image](https://user-images.githubusercontent.com/77906739/231486944-a1cb30e4-a54b-435c-8bb8-09b8f127de5e.png)

2-2.「新しいラベル」からGASで設定したラベル名を入力して[OK]を押下するとラベルが生成されます。
![image](https://user-images.githubusercontent.com/77906739/231487299-379e882e-813f-4e33-99be-5bed27a3b93e.png)