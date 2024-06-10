# SortReceivedMail：メール仕分け

## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/SortReceivedMail.js">SortReceivedMail.js</a>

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