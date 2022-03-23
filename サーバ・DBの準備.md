## VPSの準備

グローバルIPアドレスを持ち、それがドメイン名と紐づいたLinuxサーバが必要です。平たく言えばLinuxの入ったVPSを契約すればOKです。

おすすめはさくらのVPSですが、その他の事業者でも構いません。

OSはUbuntuがおすすめです。以下の手順でもUbuntuを前提に説明しています。その他のOS（特にRed Hat系のOS）を選択した場合はコマンドを適宜読み替えてください。

メモリは1GBでは足りないことを確認しています。最低でも2GB、余裕を持つなら4GBは欲しいところです。

ストレージは建てたい部屋数と相談して決めると良いですが、デフォルト設定であれば100GBもあれば十分かと思います。

## MongoDB Atlas の準備
[こちら](https://www.mongodb.com/atlas) のページの「Try Free」というリンクからアクセスして、ユーザ登録およびDBの作成を行ってください（このページでは詳しい契約の方法等は解説しません）

設定にあたり、作成したDBについての接続情報が必要です。これらの情報はデータベース管理画面のトップから、「Connect」→「Connect your application」で出てくる文字列について、以下の部分を抜き出してメモしておいてください。

`mongodb+srv://(ユーザ名):<password>@[[この部分]]/myFirstDatabase?retryWrites=true&w=majority`

これとは別にユーザ名とパスワードが設定に必要です。


***

次: [実行のための環境構築](https://github.com/h-mikisato/udonite-container/wiki/%E5%AE%9F%E8%A1%8C%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)