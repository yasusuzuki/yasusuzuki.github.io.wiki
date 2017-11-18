## Docker ##
 * コンテナ型の仮想化ソフトウェア
   * 他には、ハイパーバイザ型とホスト型がある
   * ホスト型はホストOSが起動されていて、その上で、さらにゲストOSが稼働する
     * 　VMWare Server/WorkStation/Player, VirtualBox
   * ハイパーバイザ型 MicrosoftのHyper-V, LinuxのKernel-based Virtual Machine(KVM), Xen	
     * ハイパーバイザ型にはホストOSは存在せず、１つだけハイパーバイザが稼働していて、その上でゲストOSが稼働する
 * コンテナ型の仮想化は
   * 処理速度が速い
   * 
 * コンテナ型は、開発環境間や開発環境と本番環境間の違いに向いている
 * システムライブラリのバージョンアップをしてだめならすぐ戻せる。使い捨て可能な稼働環境
 * イミュータブル・インフラストラクチャが可能
 * オートスケーリングが可能

 * コンテナにはOSイメージを持つが、/etc/以下を読み込まない

## Docker関連の用語 ##
 * Docker image --- 
 * Docker Container --- Docker imageとプラスアルファで稼働しているプロセスが書き込んだファイルを取って場所 
 * Docker Engine --- Docker Containerを実行する基盤のイメージ。dockerデーモンと同じ
 * Docker CE/EE --- Dockerのインストールタイプ。Commercial EditionとEnterprise Edition
 * Docker Machine --- リモートでDockerイメージをデプロイする場合のソフトウェア？？
 * Docker Compose - 一度に複数のコンテナを利用したサービスを構築できる。Kuberntesなどと競合することになる。
 * DockerHub --- Dockerイメージを補完するリポジトリ
 * Docker Swarm/Docker Compose/Docker Machine
 * Apache Mesos/Kubernetes/Flynn/OpenShift
 * Vagrant  --- VMWareやVirtualBoxの仮想化ソフトの設定ツール
 * Puppet／Chef／Ansible --- Infrastracture as Code のBoot Strapping/Configuration/OrchestrationのうちのConfiguration.環境を自動構築してくれる
   * https://www.slideshare.net/dcubeio/ansible-72056386
 * Dockerの場合は、ホストOSの代わりに、ベースOSと呼ぶ。



## 疑問 ##
 * なぜ今仮想化？
   * ハードウェア能力の向上により、以前ホストの切り売りをしていたように、複数のアプリケーションを起動できるようになった背景
 
 * ライブラリの違いであれば、Javaのアプリケーションサーバを複数インスタンス作成すれば？
 * Docker runとstartの違い
   * イメージからコンテナを開始するのがはrun。コンテナの停止はkill/stop。コンテナ指定して開始はstart。廃棄はrm。
   * docker psは稼働している状態のコンテナだけ表示。docker ps -a は停止状態(Exited)も表示する
   * 停止状態から廃棄するのがrm
   * 停止すると稼働状態で作成されたファイルなどはすべて破棄される。ただしベースOSにマウントされたものは保存される。
   * https://qiita.com/hihihiroro/items/6dda871dc2566801a6da
 * Dockerコンテナ内で、イメージファイル内のファイルを上書きするとどうなるか？
   * A. DockerはCopy On Write方式を採用している。同じ環境を何度も再現するため、稼働中のコンテナが直接イメージファイルを上書きするようなことはしない。読み込み専用のイメージファイル(イメージ層)の代わりに、書き込み可能なエリア（コンテナ層）にコピーしてから上書き。
   * https://www.slideshare.net/zembutsu/docker-images-containers-and-lifecycle
   * コンテナ層はコンテナが作成される(docker run)たびに/var/lib/docker/containers直下の各コンテナが持つUUIDと同じフォルダが作成される
   * 稼働中のコンテナ内のプロセスが、イメージ層に存在するファイルを上書きする際、このコンテナ層にコピーして書き込まれる。
   * 当然、コンテナ内のプロセスが新しく作成するファイルも、このコンテナ層に新規作成される。
   * この状態で、docer commitすると、上書き／新規作成されたファイルの差分が、イメージ差分として
   * http://docs.docker.jp/engine/userguide/storagedriver/imagesandcontainers.html
 * セキュリティは大丈夫か？
 * 本番環境でも耐えれるか？
   * データベースサーバは別コンテナ


##  Dockerのメリット 採用基準  ##

* 個人的なまとめ
  * システムライブラリのロールバックが簡単

* アプリケーションサーバをアプリごとそのままコピーすれば、Dockerは不要ではないか
* Daas環境のように、いくらでも開発環境を制御できる状況では、Dockerは不要ではないか
* テスト環境を、簡単にリサイクルできるような場合、Dockerは不要ではないか
* 本番環境で、スケールアウトする要件がなければDockerは不要ではないか
* アーバンデプロイ（配置反映）とか開発環境の同期化ツール(Chef,Puppet,Ansible)などがあればDockerは不要ではないか
* Dockerはイメージファイルを差分で持つが、バージョンコントロールでいう”ブランチ”みたいなものができると管理が難しいのでは？
  * 逆に差分を持たないように全量で常にもつと、毎回、大きなファイルをダウンロードしないといけない。

* コンテナを使う動機　なぜDocker（コンテナ）が期待されるのか
  * もともとスタティックライブラリはファイルサイズが大きくなるので、ダイナミックライブラリが考案された
  * ダイナミックライブラリでは依存関係の管理がとても大変
  * ChefやAnsibleといった構成管理ツールで、複数の環境のダイナミックライブラリの依存関係を解決できた
  * なので、DockerでできることはChefやAnsibleで可能
  * https://qiita.com/NewGyu/items/d0b0d6074e13acd51f3e



 * Dockerを理解するための8つの軸
   * 1. コンテナー
   * 2. ファイルシステムの差分管理
   * 3. 公開されたイメージのライブラリー
   * 4. アプリケーションのポータビリティ
   * 5. ホストOSの新しいモデル
      * ホストOSに追加ライブラリのインストールの必要がないので、アップグレードで再インストールするだけでよい
   * 6. PaaS
      * DockerとPaasが似ている
   * 7.  クラウドネイティブなサーバー構築
      * クラウド環境では、同じサーバ環境をダイナミックに増やせることが期待されている
      * Dockerのように同じ環境をすぐに作れるのがクラウドにマッチしている
   * 8. クラスター構築
      * 
   * https://thinkit.co.jp/story/2015/07/29/5382　  



 * Docker初心者の方が知っておいた方がよい基礎知識
   * イメージファイルはCentOSなら210MB。メモリは１コンテナあたり３MB程度で動作する。
   * 読み書きできるファイルシステムを、ベースOS上でマウントできるので、
   * OSイメージを、ベースOS上のメモリに展開した内容は、コンテナ間で共有できるので、無駄がない   
   * https://www.osscons.jp/cloud/%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89/?action=common_download_main&upload_id=698


## 基本と仕組み ##

* 
  * https://www.slideshare.net/sakura_pr/20160514-osc2016-gunma

* Dockerのイメージファイルはどこに保存されるか？
  * 正解は/var/lib/docker
  * docker images コマンドで表示されるDockerイメージのIDと同じフォルダ名が/var/lib/dockerに作成される
  * http://deeeet.com/writing/2013/12/16/where-are-docker-images-storede/

* Dockerイメージの理解とコンテナのライフサイクル
  * 
  * https://www.slideshare.net/zembutsu/docker-images-containers-and-lifecycle

* Dockerのコンテナは、ベースOS上のファイルシステムで、どのように表現されるか？
  * イメージ、コンテナ、ストレージ・ドライバの理解
  * http://docs.docker.jp/engine/userguide/storagedriver/imagesandcontainers.html


## 最新動向 ##

* Dockerの最新状況2017
  * Build > Ship > Run
  * 
  * https://www.slideshare.net/zembutsu/5-minuts-docker-2017/54

## デメリット ##

* Dockerの期待と現実～Docker都市伝説はなぜ生まれるのか～
  * 2013Python ConferenceでSolomon Hykesが提唱して開始されたのがDockerプロジェクト
  * この資料では歴史的経緯も多く含まれる、良い資料
  * 当初は、サーバ統合やシステム基盤に左右されないアプリ開発を目的としていた
  * https://www.slideshare.net/zembutsu/docker-expectations-and-reality

* Dockerの本番運用：失敗の歴史
  * 賛否両論を巻き起こす、有名なBlog記事
  * どのLinuxディストリビューションでも安定的にDockerを稼働できていない
  * http://postd.cc/docker-in-production-an-update/

* Dockerの誤解と神話。識者が語るDockerの使いどころとは？
  * アプリケーションがDockerに対応していないと使えない
  * I/Oが遅い
   * https://thinkit.co.jp/article/2127

## 本番実績 ##

* 基本的にGoogleで「docker 本番環境」で検索する

* Docker を本番環境で４ヶ月運用して分かった HARD THINGS
  * http://staycreative.jp/2015/12/docker-production-hard-things/
* 事例から考えるDockerの本番利用に必要なこと
  * https://thinkit.co.jp/article/9701

## 重要なリンク ##

* 公式 Docker Engine ユーザガイド
  * http://docs.docker.jp/engine/toc.html