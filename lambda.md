# Lambdaファンクションを作成します。

AWSのマネージメントコンソールを開いて、`バージニア(us-east-1)`リージョンを選択します。

**注意**
2017/3/11現在、Alexaで利用するSkillをLambdaで作成する場合は、以下のリージョンでしか利用できません。
- US East (N. Virginia)[us-east-1]
- EU (Ireland)[eu-west-1]

---

`Create a Lmabda Function`をクリックします。
![lambda](images/lambda/lambda_01.png)

---

ブループリントで空のファンクションを選びます
![lambda](images/lambda/lambda_02.png)

---

トリガーを指定するので、四角をクリック
![lambda](images/lambda/lambda_03.png)

---

リストの中から`Alexa Skills Kit`を選択
![lambda](images/lambda/lambda_04.png)

---

`Next`をクリック
![lambda](images/lambda/lambda_05.png)

---

Lambdaファンクションの設定をします
![lambda](images/lambda/lambda_06.png)

- Name
  - 何か適当な名前
- Description
  - 何か適当な説明
- Runtime
  - Python 2.7

サンプルで書かれているソースは消して、ダウンロードしたサンプルソースに含まれている `src/lambda_function.py` の中身を貼り付ける。

![lambda](images/lambda/lambda_07.png)

`Environment variables` には、 `AUDIO_BUCKET` というキー名で、S3に作成したバケット名を指定します。

![lambda](images/lambda/lambda_08.png)

`Lambda function handler and role`では、Roleを新しく作成するので、`Create a custom role`を選択します
![lambda](images/lambda/lambda_09.png)

新しく開いた画面で`Role Name`にわかりやすい名前を入力し、`Next`をクリックして元の画面に戻ります。
![lambda](images/lambda/lambda_10.png)

元の画面で、`Existing role`に先ほど作成したroleが表示されています。
![lambda](images/lambda/lambda_11.png)

すべて入力が終わりましたので、`Next`をクリックし、Review画面で內容に問題がなければ、`Create function`をクリックして、作成します。

![lambda](images/lambda/lambda_13.png)

ココに表示されているLambdaのARNをあとで使います。

---

[Home](Home)　　[Alexa Skills Kitの登録](ask)
