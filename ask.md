# Skillの登録

Amazon Developerのサイトを開きます。  
Amazon.comのアカウントで認証してください。
https://developer.amazon.com/edw/home.html#/

初めて利用する場合は、デベロッパーのアカウントの作成を求められるので、必要な情報を入力してアカウントの作成を行ってください。

Alexa Skills Kitの`Get Started`をクリックします。
![ask](images/ask/ask_01.png)

---

`Add a New Skill` をクリックします。
![ask](images/ask/ask_02.png)

---

Skillの基本情報を登録します。
- Skill Type
  - Custom Interaction Model
- Language
  - English(US)
- Name
  - 何かわかりやすい名称（Skillの一覧に表示されます）
- Invocation Name
  - Skillを起動するときの名前
    - [Skillの命名ルール](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/choosing-the-invocation-name-for-an-alexa-skill#invocation-name-requirements)
    - もしかすると同じ名前でも大丈夫かも（公開しないし）ただし、人の発話で反応する可能性あり。
![ask](images/ask/ask_03.png)
入力したら`Next`をクリック
![ask](images/ask/ask_04.png)

---

`Intent Schema`にダウンロードしたサンプルソースの`model/intentSchema.json`の中身を貼り付けます。
![ask](images/ask/ask_05.png)

`Sample Utterances`にダウンロードしたサンプルソースの`model/SampleUtterances.txt`の中身を貼り付けます。
![ask](images/ask/ask_06.png)

## 解説

### Intent Schema

Skillがどんな機能を持っていて、どんな引数を受け取るかを定義した物（プログラミングでいうと、関数名と引数の定義と考えるとわかりやすいかな）

### Sample Utterances

とある発話に対して呼び出す機能を紐付ける一覧。

### 例

```
Alexa, tell house maid I am home
```
と発話すると、Echoの中では以下のように処理されていきます。

1.   Alexa (ウェイクワード)
    -   呼ばれたから、これ以降の音声を聞き始めるよ
1.   tell
    -   カスタムSkillを実行するんだね
1.   house maid
    -   `house maid` Skillを使うんだね
1.   I am home
    -   登録されているIntentを呼ぼうとしているんだね
    -   `AskIntent I am home` と一致したから、`AskIntent` Intentを呼ぶよ

このようにウェイクワードを検知すると、それ以降に発話された內容を分析して、任意のSkillを操作します。  
https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/supported-phrases-to-begin-a-conversation

---
## 続き

- Lambdaを利用するので、エンドポイントはLambdaを選択します。
- 主なターゲットとなるカスタマーがいる地域を選択します。今回は`North America`を選択して、作成したLambdaファンクションのARNを入力します。
- Account Linkingは今回利用しません
![ask](images/ask/ask_07.png)

`Next`ボタンをクリックすると。テストの画面に切り替わります。  
`Enabled` がOnになっている（Onにすることが出来る）事を確認します。
Onに出来ない場合は、ここまでの設定で何かが抜けていますので、再度確認してください。
![ask](images/ask/ask_08.png)

---

[Home](Home)　　[テスト](test)
