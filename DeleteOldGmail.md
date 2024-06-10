# DeleteOldGmail：Gmail自動削除(一定期間より前のメール)
## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/DeleteOldGmail.js">DeleteOldGmail.js</a>

## 概要
<p>その名の通り、一定期間が過ぎた古いメールを削除するスクリプトです。<br>
デフォルトでは、スター・重要マーク付きのメールは削除対象から外すようにしています。<br>
お好みで調整してください。ちなみに最大500件が削除可能です。削除件数が500件以上ある場合は複数回実行してください。</p>

## 使い方
<p>1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a></p>

2.older_than以降に削除対象の条件を設定します。以下では5年前のスターなしメールを削除しています。
![image](https://user-images.githubusercontent.com/77906739/231612443-a0c1c580-776f-41cb-9254-7929e19cc97e.png)