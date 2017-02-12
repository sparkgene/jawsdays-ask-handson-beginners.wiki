# Skillをテストしてみよう

Developer Consoleで、Skill `Test` メニューをクリックします
![test](images/test/test_01.png)

`Enter Utterance`の所に、Sample Utteranceに書かれているのを貼り付けて、Ask〜のボタンをクリックします。
![test](images/test/test_02.png)

Amazon AlexaからSkillに送られる情報が左側に表示され、Skillの戻りが右側に表示されます。
右下のListenをクリックすると、Alexaの声で戻りのtextを読み上げてくれます。
![test](images/test/test_03.png)

## ヒント
### その１
Lambdaのテストをする場合、この画面の左側のJSONをコピーしてLambdaのテストデータとして登録してあげると、毎回Alexa側から呼ぶ必要はなくなります。
![test](images/test/test_04.png)

### その２

`Voice Simulator` にテキスト or SSMLを入力して`Listen`ボタンをクリックすると、読み上げてくれます。
Skillが返すテキストが思い通りに読み上げられるかの確認で使えます。
![test](images/test/test_05.png)

---

[Home](Home)　　[echosimで動作確認](alexa)
