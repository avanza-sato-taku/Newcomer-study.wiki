## 課題内容
このプロジェクトが参照できるようにするため、会社のメールアカウントを使ってgithubにアカウントを作成する  
作成したアカウントは2段階認証を設定してセキュリティレベルを上げる  
Winauthを使用して2段階目の認証の設定を行う  
  
併せて、質疑用に用意したslackにアクセスできるよう、設定をする  
メールアドレスを佐藤に送付し、招待を受けておく事  

※[対象チケット](https://github.com/avanza1-2/newCommerStudy/issues/11)
## 作業内容
### githubアカウントの構築
参考サイトを見ながらgithubにアカウントを作成しました  
※[参考サイト](https://techacademy.jp/magazine/6235)  
  
### githubの2段階認証の設定  
1. キーワード「winauth 使い方」にて検索を実施しました  
検索で見つけた参考サイトを参考にWinAuth-3.5.1を端末にインストールしました  
手順に従って設定を実施しました「Authenticator」を選択し6桁のワンタイムパスワードを取得しました  
※[参考サイト](http://dev.classmethod.jp/cloud/aws/winauth/)  
  
2. キーワード「github 二段階認証」にて検索を実施  
検索で見つけた参考サイトを参考にGithub設定画面で「Set up using an app」を選択し、  
1で取得した6桁のパスワードを入力しました  
※[参考サイト](http://qiita.com/katsukii/items/9773e9cfea7d929fcf9c)  
_※ワンタイムパスワードは時間で変化するため最新のものを使用すよう気をつける必要があります_  
3. Githubアカウント画面で右上アイコンから「Settings」を選択しました  
「Security」でTwo-factor authenticationのstatusがonであることを確認しました  
(報告で使用した画像を添付)
![](https://cloud.githubusercontent.com/assets/29188699/26768685/9708c452-49e4-11e7-833e-c0df6c3cef8e.png)

### slackへのアクセス  
1. キーワード検索「slack」にて検索を実施  
手順に従ってアカウントを作成しました  
2. メールアドレスを佐藤さんに送付し、招待を受けログインを実施しました  
![18944](https://user-images.githubusercontent.com/27912966/27375321-c1984d2e-56a9-11e7-9b87-c11d45b44dca.jpg)