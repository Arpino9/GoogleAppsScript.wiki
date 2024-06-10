# DeleteUnnecessaryGmails：Gmail自動削除(不要な新着メール)

## 対象ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/DeleteUnnecessaryGmails.js">DeleteUnnecessaryGmails.js</a>

## 概要
<p>Google Apps Script(以下「GAS」と表記)で作成した、Gmailのメール自動削除のスクリプトです。<br>
GASはスクリプトの実行時間が6分を超過すると、自動的に処理が強制停止されてエラーメールが配信される仕組みになってますが、邪魔なので本スクリプトを作成しました。<br>
基本的に先頭のリストに削除対象のメールアドレスを入れると、自動で削除してくれます(デフォルトは1日前までが削除対象範囲)<br>
ただし、重要マーク(■▶)とお気に入りマーク(★)がついたメールは削除対象から外しています。</p>

## 使い方
1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a>

2. deleteAddress変数にアドレスを登録します。<br>
![image](https://github.com/Arpino9/GoogleAppsScript/assets/77906739/e7573362-1c1e-445d-b3aa-3650ea28cba4)