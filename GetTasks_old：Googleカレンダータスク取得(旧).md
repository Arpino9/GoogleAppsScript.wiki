# Googleカレンダータスク取得(旧)

## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/GetTasks_old.js">GetTasks_old.js</a>

## 概要
<p>Google Apps Script(以下「GAS」と表記)で作成した、Googleカレンダーから一定期間内のタスクを取得するスクリプトです。<br>
使用用途としては、Googleタスクで資格試験の問題の解答状況を管理している場合などに、<br>
1年前に正解した問題(タスクが完了になった問題)を解き直すためにSpreadSheetに自動で書き出すことが可能です。<br>
そのため、別途SpreadSheetの準備が必要となります。</p>

<p>タスクの追加にはAddTaskListを使うと便利です。<br>
<a href="https://github.com/Arpino9/GoogleAppsScript/wiki/AddTaskList%EF%BC%9A%E3%82%BF%E3%82%B9%E3%82%AF%E8%BF%BD%E5%8A%A0">https://github.com/Arpino9/AddTaskList</a></p>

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

3-2. 取得する期間、SpreadSheetのシート名、シートIDなどを設定します。
![image](https://github.com/Arpino9/GoogleAppsScript/assets/77906739/5c2e23d1-ceee-476b-be16-d96aeb7cd5f2)

3-3. 取得対象のリストを定義します。以下はパターンマッチングを利用した例で、リスト名は「基本情報_H13春_午前」のように命名できます。
![image](https://user-images.githubusercontent.com/77906739/231603733-e54977c9-589c-49e4-8085-a2b30ab09f21.png)