# Alexa Appとechosimを使う

Skillの動作がある程度確認できました。ここからは実際の利用者に近い形での動作確認をしていきます。

## Alexa Appの登録

http://alexa.amazon.com/spa/index.html
こちらのリンクをPC開くと、Alexa Appを利用することが出来ます。
Amazon.comのアカウントでログインしてください。
![alexa](images/alexa/alexa_01.png)

---
Amazon Echoのセットアップウィザードが始まりますが、
![alexa](images/alexa/alexa_02.png)
ここは無視して、http://alexa.amazon.com/spa/index.html#cards を開きます
URLを直接入力しても何度もセットアップウィザードが実行されてしまう場合は、 下の `echosimを使う` に進んでください。

![alexa](images/alexa/alexa_03.png)

---
`Settings` のメニューをクリックします。現状、Echoデバイスが何も登録されていないはずです。
![alexa](images/alexa/alexa_04.png)

---

### Skillを確認する

メニューの `Skills`をクリックします。

![alexa](images/alexa/alexa_10.png)

---

利用できるSkillが表示されますが、右上の`your skills`をクリックして、自分のEchoに登録されているSkillの一覧を表示します。

![alexa](images/alexa/alexa_11.png)

---

開発版のSkillはココに表示されています。
インストールしたSkillもココに表示されます。

![alexa](images/alexa/alexa_12.png)

クリックして詳細を開くとinvocation nameなどが確認できます。

![alexa](images/alexa/alexa_13.png)

---

## echosimを使う

次に、Alexa Voice Serviceを利用して作られた、Alexaのシミュレータを開きます。   
https://echosim.io/

![alexa](images/alexa/alexa_05.png)

`Login with Amazon` をクリックします。  

---

Amazonアカウントでechosimを利用するので、Amazon.comのアカウントでログインします。

![alexa](images/alexa/alexa_06.png)

---

`Okay` をクリックします。
![alexa](images/alexa/alexa_07.png)

---

echosim が使える状態になりました。

![alexa](images/alexa/alexa_08.png)

---

試しにAlexa Appに戻ってリロードしてみると、echosimがデバイスとして追加されているのがわかります。
（先程、何度もウィザードが実行されていた人は、今度は表示できるはずです）

![alexa](images/alexa/alexa_09.png)

---

## echosimでskillを使ってみましょう

マイクのアイコンをクリックしている間に発話されている內容を聞き取ってくれます。
![alexa](images/alexa/alexa_14.png)

Invocation nameを `house maid` で登録していた場合、クリックしながら、以下の発話を一つづつ試してみてください。  
echosimを利用している人は、`Alexa`は発話しないでください。

- Alexa, Open house maid
  - 「ご主人様、こんにちわ。私にお手伝いできることがあれば言ってくださいね。」と喋ります
- Alexa, Tell house maid I am home
  - 「おかえりなさいませ、ご主人様。お食事にしますか、お風呂にしますか？」と質問してきます
- i am hungry
  - 「お食事ですね。すぐ用意しますので、くつろいでおまちになって。」と返事が帰ってきます

**コツ**

echosimの場合、喋り終わると同時にクリックしていたのを離すと、語尾が切れやすくなるので、喋り終えてから1秒ぐらい待ってから離すと、最後までを聞き取りやすくなります。

## Alexa AppでCardを確認しましょう

http://alexa.amazon.com/spa/index.html#cards

Alexa Appのカードが表示されている画面に戻ると、さきほどechosimで試した発話が、表示されているはずです。

![alexa](images/alexa/alexa_15.png)

---

Alexaがどう聞き取ったかも表示されています。
この文章をクリックすると、自分の発話が聞こえます。
![alexa](images/alexa/alexa_16.png)

---

[Home](Home) [付録](appendix)
