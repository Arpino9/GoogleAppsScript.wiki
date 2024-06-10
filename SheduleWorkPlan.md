# SheduleWorkPlan：勤怠登録

## 該当ソース
<a href="https://github.com/Arpino9/GoogleAppsScript/blob/main/SheduleWorkPlan.js">SheduleWorkPlan.js</a>

## 概要
<p>Googleカレンダーに勤怠状況を登録できます。<br>
このスクリプトを導入することで、勤務開始時間、勤務終了時間、休憩(昼食)時間などが設定できます。<br>
(ただし、年度ごとに設定する必要があるため注意です)<br>
</p>

## 使い方
<p>1. 以下を参考に、GASのスクリプトを設定してください。<br>
<a href="https://www.astina.co/media/1137/">https://www.astina.co/media/1137/</a></p>

2. 以下を参考に、フォームを作成します。<br>
<a href="https://docs.google.com/forms/d/e/1FAIpQLSc4ZHm7uQJUbO_bTMQTWYzx0AecnVITvNplw_k94QCU_uum9A/viewform?usp=sharing">仕事登録用</a>

右下の「このフォームを編集」ボタンを押下すると、編集画面に遷移します。<br>
編集画面(下図)から「コピーを作成」を選択し、マイドライブに保存してください。<br>
![image](https://user-images.githubusercontent.com/77906739/233757373-267b1d93-6335-43e6-a4b6-c695903fbb96.png)

3. 以下のSpreadSheetをマイドライブにコピーしてください。<br>
ここで定義するSpreadSheetは、フォームからの登録を受け付けた登録内容を一時的に保管するために用います。<br>
<a href="https://docs.google.com/spreadsheets/d/13-jcxou0yR-iPLg2h5rdNQWbclOkXRMElN6qtUd-1Jg/edit?usp=sharing">仕事登録用</a>