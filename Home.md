# JAWS DAYS 2017 ハンズオン alexa skills kit で遊ぼう【基礎編】

![Alexa Voice Service](wiki/images/home/home_01.png)

このハンズオンでは、四角の部分を体験してもらいます。

## Skillの種類
- Custom Skills
    - Skillを作ると言ったら、だいたいこれのこと。全部自分でやる代わりに、自由度は高い。
- Smart Home Skills
    - Philips Hueなどスマート家電の操作を決められた発話で操作できるようにするためのAPI。このSkillから呼ばれるもの（skill adapter）を開発する。
- Flash Briefing Skills
    - Alexa Flash Briefing向けSkill。AlexaにはRSSなどの読み上げ機能が備わっており、`Alexa, what's new` と話しかけると、登録されているRSSを拾って来て読み上げてくれます。

このハンズオンでは、`Custom Skills` を使います。

## ハンズオンで作るSkill

Alexaをメイドにしてみよう！ということで、メイドであるAlexaに話しかけると、答えてくれるSkillの作り方をまなびます。

## まず最初に

Alexa Skills Kitのサンプルソースをダウンロードしてください。

https://github.com/sparkgene/jawsdays-ask-handson-beginners/archive/master.zip



## 最初に確認
- Amazon.comのアカウントは作成済みですか？
- AWSマネージメントコンソールでRoleの作成など行いますので、その権限を持ったアカウントで作業してください。
- PCのマイクとスピーカーを利用します。利用可能な状態ですか？
    - 自作のRaspberry Pi Echoを利用する方は電源を入れておいてください。


---

[S3バケットの作成](s3)
