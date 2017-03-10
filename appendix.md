# 付録

## このハンズオンで使うSkillの動き

![appendix](images/appendix/appendix_01.png)

Skillの作成ではユーザーからの問い合わせに対して、どのようなアクションを取るかを設計する必要があります。

このハンズオンで利用したスキルは、Alexaがメイドとなってご主人様の命令に対して反応するような物となっています。  
Skill側からユーザーに対してアクションを求める場合は、画面上ではどういった選択肢があるかを確認することは出来ないため、分かり易く簡潔に問うことを心がける必要があります。

また、`Stop`、`cancel`と言ったワードで中断することも考慮しておく必要が有るため、そのアクションも用意しておくことが大事です。

---

## 画像をカードに表示する

Alexaの応答に画像を指定すると、Alexa Appに表示されるカードに画像を表示させることも出来ます。

![appendix](images/appendix/appendix_02.png)

ダウンロードしたサンプルの `audio/maid.png` を音声データを置いたS3のバケットに保存。（make everything publicにチェックを付けて誰でも参照できるようにします）

Lambdaファンクションの124行目以降を以下のように修正
```
"card": {
    "type": "Standard",
    "title": title,
    "text": card_text,
    "image": {
        "smallImageUrl": "https://s3.amazonaws.com/<自分のバケット>/maid.png"
    }
},
```

[カードの解説ページ](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/providing-home-cards-for-the-amazon-alexa-app)

Alexa Appに表示させる画像ファイルをS3に置く場合、CORSの設定をしておく必要があります。

```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>http://ask-ifr-download.s3.amazonaws.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
    </CORSRule>
</CORSConfiguration>
```

---

## 利用している音声データ

Alexaはまだ日本語に対応していないため、このハンズオンでは事前に用意した音声データを利用しています。
音声データはAmazon Pollyを利用して作成しています。

AlexaではSSMLを利用することができるため、`audio`タグで音声ファイルを指定して再生してます。  


**音声データの注意**

[SSMLのaudio](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/speech-synthesis-markup-language-ssml-reference#audio)

- httpsでアクセス可能なこと
- センシティブな情報は含んでいない
- mp3形式であること
- 90秒以下
- bit rateは48 kbps
- sample rateは16000 Hz

Alexa向きな形式に変換コマンド

```
ffmpeg -i <input-file> -ac 2 -codec:a libmp3lame -b:a 48k -ar 16000 <output-file.mp3>
```

---

[Home](Home)
