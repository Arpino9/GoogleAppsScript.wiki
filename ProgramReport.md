# ProgramReport：番組登録

## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/GameReport.js">ProgramReport.js</a>

## 該当Spreadsheet
<a href="https://docs.google.com/spreadsheets/d/1onnU1_NvHmVqglz8rt--seopN2QX3M7Yc_4EmB-G5JA/edit?usp=sharing">ゲーム＆CDリスト</a>

## 概要
<p>指定された番組情報をGoogleカレンダーに追加します。<br>
本と同様、過去に見た番組の記録がカレンダーにあってもいいかな？ということで作りました。<br>
オンデマンドサービスの視聴履歴にも利用できます。<br>
実行すると、Spreadsheetの「登録(番組)」シートから番組情報がスケジュール登録され、登録されたものが「取得(番組)」に反映されます。</p>

## 使い方
<p>1. GASの設定項目から、カレンダー設定、スプレッドシート設定(こちらはスプレッドシートIDのみでOK)を行ってください。<br>
※スプレッドシートID：https://docs.google.com/spreadsheets/d/スプレッドシートID/edit#gid=シートID</p>

![image](https://github.com/Arpino9/GoogleAppsScript/assets/77906739/3b448b8e-368e-4150-97c1-e082999bcc89)

<p>2. スプレッドシートをマイドライブに保存して、番組情報を登録してください。</p>

![image](https://github.com/Arpino9/GoogleAppsScript/assets/77906739/74aa5ba2-d6f3-4ca0-be45-fb6e3c6c30a6)