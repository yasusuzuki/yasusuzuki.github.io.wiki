## Docker ##
 * Dockerはコンテナ型の仮想化ソフトウェアの一つ
   * 他には、ハイパーバイザ型とホスト型がある
   * ホスト型はホストOSが起動されていて、その上で、さらにゲストOSが稼働する
     * 　VMWare Server/WorkStation/Player, VirtualBox
   * ハイパーバイザ型 MicrosoftのHyper-V, LinuxのKernel-based Virtual Machine(KVM), Xen	
     * ハイパーバイザ型にはホストOSは存在せず、１つだけハイパーバイザが稼働していて、その上でゲストOSが稼働する
 * ハイパーバイザ型やホスト型の仮想化技術は、以下を実現できる
   * アプリの高密度化　－－－　巨大なCPUリソースを別のアプリケーションに使いたいが、アプリケーションが必要とする環境が違ったり、道連れで落ちたりすることを防ぐために、隔離したい
 * コンテナ型の仮想化は、他のと比べて
   * 起動速度が速い　－－－　ゲストOSを起動する必要がないから
   * ディスクの消費量が少ない　　　－－－　コピーオンライト方式による差分管理により実現される
   * メモリの消費量が少ない　　　　－－－　ホストOSのカーネルリソースを共有するので、追加のメモリを消費しない
 * Dockerはさらにこんな機能が追加されている
   * ポータビリティ　－－－　他の仮想環境と違い、実行イメージのファイルをまとめて別の環境に移動するのが簡単
   * 構築手順のコード化　－－－　Dockerfileを利用して、同じ環境を何度も再現できる。
 * Dockerが提供するポータビリティの活用方法
   * 検証環境を使い捨てできる。例：JDK9にアップグレードして、不要になったりした場合に、切り戻しの作業の必要がない。
   * 本番環境とテスト環境、開発環境の差異がなくなる。
       * テスト環境と本番環境に差異があるのよくある。情報統制のため本番環境からファイルシステムをそのままコピーできなかったりするので、どこに差異があるのか探すこと、その差異を埋めるのは、以外と手間
   * アプリケーションとその他環境をまとめて簡単に移植できるので、それが、構築済みの環境(例えばLinux Debian環境とか、PostgresSQL DB環境とか)が世に出回りやすい。
   * イミュータブル・インフラストラクチャが可能
   * オートスケーリングが可能

* 簡易な仮想化だけあってさまざまな制約もある
  * コンテナにはOSイメージを持つが、/etc/以下を読み込まない

* コンテナの作成と本番環境での管理にデメリットがあるかもしれない
  * アプリと環境を一式持ち運べるメリットは大きいが、コンテナに隠ぺいされる内容への操作が懸念
  * コンテナ内への操作というと、開発時にコンテナを作成する際と、本番運用時に障害調査など
    * Docker 1.8 からベースOSからコンテナへのファイルコピーが可能になった docker cpコマンド
  * 開発環境⇒テスト環境⇒本番環境までの移動はとても早い。ただし、最初にコンテナを作成するのが面倒ではないか？
  * 本番環境でのログ調査、プロセスの監視、障害時の緊急修正などは、コンテナに隠ぺいされている分手間がかかる
* コンテナそのものの安定性に懸念がある
  * コンテナで隠ぺいされている分、いくらか追加性能コストがかかる。
  * Linux上で稼働するならそこそこ安定するかもしれないが、なぜならLinxuコンテナはLinux2.4～2.6の間でずいんぶん前に追加された機能
    * LinuxのDockerが、Linuxのlibcontainer(lxc)を経由せず、直接カーネルのコンテナ機能にアクセスしはじめたのは、Docker0.9から
  * ただし、Linux以外では新機能の可能性あり(ホストシステムやz/OSではどうか？)
  * Windows上では、いまままでDocker Toolboxと称して中では、VirtualBoxを使用した仮想マシン上でLinuxを起動していた
  * Windows10からHyper-Vという仮想技術を使用して直接Dockerを起動できるようになったが、最近の話。2016年7月に正式リリース。

## Docker関連の用語 ##
 * Docker イメージ --- Dockerコンテナの元。ルートファイルシステム対する変更を集めたもの。Dockerイメージを編集することはできず、代わりにそのDockerイメージに対する差分Dockerイメージを追加することで編集を実現します。
 * Docker コンテナ --- Dockerイメージをもとに、指定したプロセスを隔離された状態で起動するために必要なファイルとメモリ領域をコンテナと呼びます。コンテナ内で稼働しているプロセスが出力したファイルはコンテナが保持します。
 * Docker エンジン --- Dockerコンテナを実行する基盤のイメージ。dockerデーモンと同じ
 * ベースOS --- Dockerコンテナを稼働させるOS。他の仮想化技術ではホストOSと呼ぶ。
 * Docker CE/EE --- Dockerのインストールタイプ。Commercial EditionとEnterprise Edition
   * Docker Toolbox --- 
   * Docker for Win --- WindowsのHyper-Vという仮想化技術をつかってDockerを実現しているDockerのバージョン。 
 * Docker Machine --- リモートでDockerイメージをデプロイする場合のソフトウェア？？
 * Docker Compose - 一度に複数のコンテナを利用したサービスを構築できる。Kuberntesなどと競合することになる。
 * DockerHub --- Dockerイメージを補完するリポジトリ
 * Docker Swarm/Docker Compose/Docker Machine
 * Apache Mesos/Kubernetes/Flynn/OpenShift
 * Vagrant  --- VMWareやVirtualBoxの仮想化ソフトの設定ツール
 * Puppet／Chef／Ansible --- Infrastracture as Code のBoot Strapping/Configuration/OrchestrationのうちのConfiguration.環境を自動構築してくれる
   * https://www.slideshare.net/dcubeio/ansible-72056386




## 疑問 ##
* なぜ今仮想化？
  * ハードウェア能力の向上により、以前ホストの切り売りをしていたように、複数のアプリケーションを起動できるようになった背景
* ライブラリの違いであれば、Javaのアプリケーションサーバを複数インスタンス作成すれば？
* イメージの差分管理：イメージの途中レイヤーの差し替えはどうするのか？
  * 例えば、CentOS v7、JDK v8、PHP 5、アプリケーションA v1というイメージレイヤーがあるとき、JDKをv9に差し替えたいときどうすればいいのか？もう一度Dockerfileを修正して一からイメージを作成すればよいのか？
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

* １コンテナ１プロセスというが、それだとコンテナ同士のI/Oが増加し、性能が落ちないか？
  * 一番気になるのがアプリとDBサーバの通信

* コンテナはDockerfileで自動生成できるが、お試しでいろいろ実現したいのにいきなり手順書を書くのは手間ではないか？
  * ベースOS側から直接ファイルのコピーはできる。docker cpコマンド。ただし、docker commitしてイメージを作成することになるので、思想に反する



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
  * https://www.slideshare.net/zembutsu/docker-images-containers-and-lifecycle

* Dockerのコンテナは、ベースOS上のファイルシステムで、どのように表現されるか？
  * イメージ、コンテナ、ストレージ・ドライバの理解
  * http://docs.docker.jp/engine/userguide/storagedriver/imagesandcontainers.html

* Dockerイメージ管理の内部構造
  * docker start/stop/restart save/export/loadの説明
  * https://www.slideshare.net/enakai/docker-43975886


* Dockerのディスクについて ～ファイルシステム・マウント方法など～
  * Device MapperとLVM
  * Dockerのデータボリュームを使用したデータの永続化方法は２種類：
    * 1. データボリュームの作成：イメージ層やコンテナ層とは別の層を作る(Dockerがデータボリュームを管理)
    * 2. データボリュームのマウント：Docker外のシステムとは関係ないホストにマウントする(Dockerが管理しないのでコンテナごとに隔離できない。ただし、性能はこちらがよさそう。)
    * 1．と2．の派生形で、データコンテナを作成する方法(アプリが稼働するコンテナ以外にもう一つコンテナを作成し、その別のコンテナが2の方式をとる)
  * https://www.slideshare.net/HommasSlide/docker-52965982

* Docker調査20150704 本間さん
  * Dockerを起動したり落としたり、したときの/var/lib/dockerの変化を調べてくれています。
  * https://www.slideshare.net/HommasSlide/docker20150704?next_slideshow=1

* Dockerを支える技術　中井悦司さん ☆☆☆
  * 資料の内容は以下。Dockerのコンテナを起動させる部分は、Linuxのカーネルに搭載されている機能。その機能を説明している。
    * Linuxコンテナ／Device MapperとThin Provisioning／Network Namespace／systemdとcgroups
  * Linuxコンテナでは、Linuxカーネルが以下の要素をコンテナ内と外で分離する
  * ファイルシステムの分離／ホストネームの分離／IPCの分離／ユーザ（UID／GID）の分離／プロセステーブルの分離／ネットワーク設定の分離／リソース配分の制御
  * 参考資料には、さらに細かい資料が搭載されている。余裕があればぜひ見たい。
  * https://www.slideshare.net/enakai/docker-34668707

* "Docker is NOT Container." ~ Dockerとコンテナ技術、PaaSの関係を理解する 中井悦司さん
  * 開発環境とテスト環境の「環境の差異による問題」を防げる
  * Dockerfileにより、環境をバージョン管理できる
  * https://www.slideshare.net/enakai/docker-is-not-container-dockerpaas?next_slideshow=1

* Docker入門-基礎編 いまから始めるDocker管理【2nd Edition】 前佛さん
  * https://www.slideshare.net/zembutsu/introduction-to-docker-management-and-operations-2nd?next_slideshow=1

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
  * サーバリソースの効率的な運用だけを求めるのであれば、Dockerは向かない
  * 開発環境と本番環境との差異をなくしたい、リリースサイクルを短くしたい、とかスケールアウトしたいとかもなければ、見合わない。
  * 開発環境のためのDockerならばお手軽。ただし、本番運用のためだとすると敷居は高い。
  * 都市伝説#21：コンテナ内のデータを外に持ち出すのが大変
  * 都市伝説#26：Dockerfileのビルドに時間がかかる
  * 都市伝説#42：Docker環境は監視できない
  * 都市伝説#44：セキュリティに問題がある
  * https://www.slideshare.net/zembutsu/docker-expectations-and-reality

* 高負荷時にDockerのI/Oはタイムアウトを連発するため、そのままでは、本番環境には向かないが、チューニングで改善はできる
  * ベアメタル環境とDockerコンテナ環境の性能比較
  * https://thinkit.co.jp/story/2015/03/27/5775
  * 改善テスト
  * https://thinkit.co.jp/story/2015/05/26/6037

* Dockerの本番運用：失敗の歴史
  * 賛否両論を巻き起こす、有名なBlog記事
  * どのLinuxディストリビューションでも安定的にDockerを稼働できていない
  * http://postd.cc/docker-in-production-an-update/

* Dockerの誤解と神話。識者が語るDockerの使いどころとは？
  * アプリケーションがDockerに対応していないと使えない
  * I/Oが遅い
   * https://thinkit.co.jp/article/2127

* Dockerが抱えるネットワークの課題
  * Dockerの課題
    * 1. ライブマイグレーションができない　<- VMWareやHyper-Vでは対応できている
    * 2. Windows非対応 <- Windows10で対応
    * 3. ネットワークの設定が煩雑になりやすい　←これがメインのトピック
  * Dockerは１アプリ１コンテナが標準（でないと、隔離する意味がない）
  * Dockerコンテナ内のプロセスが外部と通信するにはNATが必要
  * そのため、アプリ間のネットワーク設定が煩雑になりやすい。以下のようなブリッジが対応してくれる
    * Docker Bridge
    * Open vSwitch 
  * https://www.slideshare.net/tanksuzuki/docker-50795626


## 本番実績 ##

* 基本的にGoogleで「docker 本番環境」で検索する

* Docker を本番環境で４ヶ月運用して分かった HARD THINGS
  * http://staycreative.jp/2015/12/docker-production-hard-things/
* 事例から考えるDockerの本番利用に必要なこと
  * https://thinkit.co.jp/article/9701

* 本番でDockerを利用しているのはDocker採用者の58%
  * https://www.slideshare.net/zembutsu/docker-expectations-and-reality


## Docker関連 ##

* rkt --- Dockerの代替。DockerはRoot権限で実行するDockerdによりアプリを稼働させるので根本的にセキュリティ懸念があった。rktはその課題を解決したアーキテクチャを取っている。
* オーケストレーションツール Mesos／Kubernetes／Swarm
  * Apache Mesos --- Dockerなどをクラスタ化して、空いたリソースを見つけてそのプロセスにリクエストを渡す、ロードバランサー的なもの
  * Google Kubernetes --- Dockerなどをクラスタ化して、自動でスケールアウトしてくれる
  * Docker Swarm ---
  * KubernetesよりSwarmのほうが性能はよい
  * https://www.creationline.com/lab/13762

* rancher

* nomad


## 重要なリンク ##

* 公式 Docker Engine ユーザガイド
  * http://docs.docker.jp/engine/toc.html