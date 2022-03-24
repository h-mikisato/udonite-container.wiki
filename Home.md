# Udonite Container

非P2P型ユドナリウム [Udonite](https://github.com/Mafty-Hs/Udonite) の実行環境をOCIコンテナで実行する環境を構築するための
コンテナ定義およびブートストラップスクリプト群です。

設置のために必要な各種設定やビルド等の作業を極力簡略化し、設置難易度を下げる目的で作成しています。

## 必要なもの
- SSHでログイン可能な、グローバルIPアドレスおよびそれに紐づくドメイン名を持つLinuxサーバ
  - いわゆるVPSであれば条件を満たします。FTPでファイルを設置する形式のレンタルサーバに設置することはできません。
- MongoDB Atlas
  - 無料プランのもので実用に不都合はありません。
- 最低限のLinuxサーバ操作の知識
  - シェルコマンドの実行まわりおよび、サーバ上のファイルを編集する知識を要します。

## 設置手順
- [サーバ・DBの準備](https://github.com/h-mikisato/udonite-container/wiki/%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BBDB%E3%81%AE%E6%BA%96%E5%82%99)
- [実行のための環境構築](https://github.com/h-mikisato/udonite-container/wiki/%E5%AE%9F%E8%A1%8C%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)
- [設定ファイルの作成・編集](https://github.com/h-mikisato/udonite-container/wiki/%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E7%B7%A8%E9%9B%86)
- [実行](https://github.com/h-mikisato/udonite-container/wiki/%E5%AE%9F%E8%A1%8C)
- [運用設定](https://github.com/h-mikisato/udonite-container/wiki/%E9%81%8B%E7%94%A8%E8%A8%AD%E5%AE%9A)
- 更新手順