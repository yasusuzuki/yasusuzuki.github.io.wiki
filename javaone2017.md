

## JavaOne 2017 出張報告 鈴木靖征 ##
 * 10月1日(日)から10月5日(木)まで、サンフランシスコで年に一度開催されるJavaOneに参加してきました
 * JavaSE9、JavaEE8のリリースが主なテーマでした。
 * また、JavaEEの開発が、Eclipse財団に移管されたことも大きくとりあげられていました。
    * コミュニティによる開発から、少人数のコミッターによる開発に切り替えることでスピードアップを図るとのこと。スポンサー企業は引き続き変わらないですが、開発の体制などが大きく変わることになり、未来革新のJava基盤のバージョンアップの方針などには影響を与えるのではないかと注目しています。
 * クラウドやマイクロサービスなどは昨年と同じように、頻繁に議論されるキーワードでした。
 * 未来革新プロジェクトの動的制御のことをJavaEEの幹部レベルの方に説明し、いくつか助言をいただいてきました
   * 同行していたOracle日本法人の方にも興味を持ってもらえたこともあり、来年はJavaOneのセッションに登壇することを口頭ながらも約束してきました。
   * ちなみに、500個あるセッションの中で、今回、日系の会社・グループが登壇してプレゼンをするのは２グループ程度でした。
   * 来年はJavaOneで、未来革新プロジェクトの技術を世界に知らしめることになるので、残りの１年気を引き締めていこうと思います。

 * 以下は、私が参加したセッションのメモです。最後のほうはまだ、文章がまとまっていないですが、最終版ではまとめあげる予定です。
------------------------------------------------------------------------------------------------------------------
## CVC Ed Burns ##

#### 概要 ####
 * インタビュー：Ed Burns, Oracle
 * JSFの仕様策定のリーダーであるEd Burnsとの個別インタビューのセッションです。
 * 未来革新プロジェクトの画面開発について個別に相談に応じてくれました

#### 内容 ####
 * JavaEE7の標準技術で実装しておけば、JavaEE8に移行したりするのがたやすいです
 * JSON-BはJavaEE7の仕様策定までに間に合わなかったですが、JavaEE8には間に合いました
 * JavaEE7ベースで開発する人々は、だいたいたJacksonライブラリを使用していて、わざわざそのためだけにJavaEE8にアップグレードする必要はないかと思います
 * Q: JSFでUIコンポーネントを部品化する方法はいくつかありますがどういう基準で採用するのがよいですか？
 * 複合コンポーネント、JavaコードでFaceletsタグを生成する方法、カスタムタグ、タグファイル、タグハンドラーなど
    * A: 基本は複合コンポーネントが良いと思います。JSF2で導入された新しい技術です
 * Q: 複合コンポーネントは性能に対して懸念があるというインターネットの情報があるのですか？
    * A: 複合コンポーネント自体はそれほど性能に問題があるとは思えません。あるとしたら、ELに気を付けてください。
    * ELは動的にいろいろなものを解決するのでかなり重い処理となっており、また、事前にコンパイルするような仕様にもなっていないからです。
 * Q: JSFを使用するうえで、JavaScriptとうまく動作しないケースなどありますか？
    * A: サーバ側での処理に偏っている２つめのアプローチは、たぶんJavaScriptとの相性は悪いでしょう
    * 複合コンポーネントはFaceletsで処理する分、JavaScriptとの相性はよいと思います
    * PrimeFaceなど、JavaScriptが統合されているライブラリを用いるほうがより不自然なく動作するかと思います
    * 未来革新プロジェクトで、独自フレームワークを開発するのであれば、PrimeFaceよりもさらに自在な制御ができます
    * PrimeFaceなどは特定のjQueryのバージョンに依存してしまうので、他のライブラリを使用したときに干渉する可能性があるため独自フレームワークは悪くないです
    * そもそも、JavaScriptに頼らないJavaScript側にロジックを寄せる方式もあり、そちらをおすすめします。
    * 私は、以前OracleのJETというJavaScriptライブラリと、JAXRS＋Ajaxという組み合わせで開発した経験があるのですが、
    * HTTPの本来の想定と異なる使い方をするためかなり苦戦しました。画面の多いシステムならば、JSFの複合コンポーネントで
    * 部品化して、JavaScriptに頼らずに開発するほうが、大量の画面を効率よく開発できるはずです。
 * Q: (逆にEd Burnsからの質問があり)継続的インテグレーションでのお薦めは？
    * A: Seleniumは悪くないのですが、Dockerはわりとトラブルメーカーであまりお勧めしません。
    * 戦略的にDockerを開発プロセスに食い込ませる意思があれば、それはよいのですが
    * とってつけて、Dockerを開発プロセスに追加するのはよくないです。
    * 特に注意してほしいのは、ビルドが複雑にならないようにすることです。コードの変更から画面の確認までの時間
    * が長いと、開発効率に大きく影響を与えますので。
    * "Continuous Delivery"という本が良いのでそちらをおすすめします。
    * グラデーションテストというものを採用してみてはどうｄ

	
------------------------------------------------------------------------------------------------------------------
## Contemporary Java Web Applications with JSF 2.3 [CON2023] ##

#### 概要 ####
 * 講演者：　Ed Burns, Oracle
 * JavaEE8の標準のUI技術であるJSFのバージョン2.3について変更点を説明してくれました。

#### 内容 ####
 * 主要な変更点として以下の６つをあげてくれました。
 * １．Servlet 4のサーバープッシュ対応
   * JavaEE 8でServletのバージョンが４にアップグレードされました
   * Servlet 4は、HTTP2で追加されたサーバープッシュに対応しました
   * JSF側もそれにあわせてサーバープッシュに対応しました
   * クライアントからリクエストされていなくても、サーバ側が必要だと思われるファイルを先んじて転送するような仕組み
   * 先んじてサーバから転送できるのは、ファイル単位のみ(*.cssや*.jsなどが対象となる想定)
   * request.newPushBuilder().path("css/main.css");
 * ２．WebSocket push
   * HTML5で追加されたWebSocketに対応しました。
   * HTTP2のサーバープッシュと異なり、クライアント側からも自由に送信できるところが異なる
   * HTTP2のサーバープッシュと異なり、クライアント側のHTMLの一部を書き換えるような動作も可能
   * HTTP2のサーバープッシュは応答性能向上が目的。WebSocketは、非同期化。
 * ３．Ajaxメソッドの呼び出し機能の強化：
   * Ajaxでサーバ側のメソッドを呼び出す機能は前からありました
   * JSF2.3では、Ajaxでサーバ側のメソッドを呼び出すJavaScriptを生成する機能が追加されました
 * ４．相関チェック機能の追加：　
   * JSF2.3から相関チェック機能が追加されました
   * 感覚的にわかりにくい使い方になるので、CDI側の相関チェック機能を使ったほうがよいかと思いました
   * JSFは、Backing Beanにフォームの入力値が設定される前にチェックが実施される前提で設計されていて
   * 相関チェックの場合、チェックしたい値以外がまだBacking Beanに設定されていないことになり、チェックができません。
   * JSFの前提を回避するために、いったんBacking Beanのコピーを作成してそこで相関チェックを実施し、
   * 晴れてチェックが通過したときに、改めてBacking Beanにフォームの入力値を設定するという作りにしたようです。
 * ５．CDIとの統合の強化：
    * JSFの内部情報のうち、Backing Beanにインジェクションできるものが増えました。
    * Backing BeanはPOJOをうたっていますが、実際は、JSFの内部情報にアクセスせずにすべてを実現するのは難しいです
    * どうしても断ち切れない依存関係の結びつきを少しでも弱くしてテストしやすい状態にするために
 * ６．UIコンポーネントの検索表現の追加：
    * Validationでエラーになったら、どこどこのHTML要素にメッセージを表示するという処理をJSFで実施することがあります
    * Validationの引き金になったHTML要素と、その結果、更新して再描画してほしいHTML要素を結びつける記法が
    * Component search expressionsです。
    * 今まで、@this, @form, @all, @noneしかありませんでしたが、
    * @child(n),@parent,@id(n),@previous, @next,などその他にもいくつか追加されました。
    * Backing Beanで制御しないと表現できなかったものが、xhtmlだけで簡潔できる可能性が広がりました。
 
 * Arjan Tijms' Weblog
    * http://arjan-tijms.omnifaces.org/p/jsf-23.html

 * Youtube
   * https://www.youtube.com/watch?v=yshXLB_HdhU

## Powerful Lessons from Top Java EE Experts [CON7624] ##
 * JavaEEの仕様策定の主要人物による、JavaEEの今後というテーマでパネルディスカッションが行われました。
   * 内容はほとんどJavaEEのEclipse財団への移管についてでした。
 * JavaEEの技術におけるライセンスをEclipse財団へ移すことになりました。
   * これは、もっと速いペースでJavaEEを推し進めていくことを目的としているようです。
   * 実際、JavaEE8の仕様策定が一年も遅延していたり、リリースしたもののJavaEE8に追加される機能がかなり削減されていたり
   * また、JCPの中で、Oracle社の社員がリーダーを務めていたMVCという仕様が、2017年5月に、個人活動をしているIvarさんという方にリーダーを譲ったり
   * JavaEEのサブセットである、MicroProfileという仕様策定を、通常のJCP内ではなく、Eclipse財団で実施したり
   * など、今までのJavaEEの仕様策定の進め方には、少なからず問題があったと言え、これを改善するのが今回の移管の意味のようです。
   * 今までのJavaEEの仕様策定は、コミュニティによる意思決定に従っていましたが、少なからず要所にOracle社員がいました。
   * Eclipse財団に移行すると、このメンバーがいっせいに離れるかもしれず、オーナーや名前だけが変わるだけではないことが想定されます。
   * 例えば、JSFの仕様策定のリーダーであるEd Burns(Oracle社員)も近々リーダーを譲る予定があるとのことです。
 * JavaEEからEE4Jへ
   * JavaEEの技術はEclipse財団へします。それを引き継ぐEclipse財団の親プロジェクトがEE4Jです。
   * 技術は移管しますが、Javaで始まる単語はすべてOracleによって商標登録されているので、Eclipse財団ではJavaEEという名前にはなれません。
   * そのためEE4Jという名前にしたようです。JavaEEをまったく別物にブランディングするための改名ではないです、と強調していました。
   * EE4Jでも、CloudとMicroserviceという点をより強調していました。
   * JavaEEは移管しますが、JavaSEは引き続きOracleが主導して開発していきます。
 * JavaEEの中身の技術の今後の革新
   * 今後EE4Jをどうするかについてですが、詳細なことは決まっていないですが、Springと競合していた領域は引き続き対象とするようです。
   * MicroProfileというJavaEEのサブセットと、同じプロジェクトに同居できることになったので、相乗効果が期待できそうです。

 * Eclipse財団での開発ルールは以下。策定プロセスは今までのJCPと変わることになります。
   * https://www.eclipse.org/projects/dev_process/

------------------------------------------------------------------------------------------------------------------
## Java Keynote [KEY7692] ##

 * JavaEEについて
   * JavaEEはEclipse財団に移管することをアナウンスしました。Eclipse財団で、スピード感のある開発が期待されています。
 * JavaSE 9について
   * 今までは、新しい機能ができた時に不定期にリリースしていましたが、スピード感を持った改善に取り組むために、JavaSE 9以降６か月ごとに必ずリリースすることにします
   * Java9での主要な仕様変更は、それぞれコードネームがあり、Amber/Payara/Vahalla/Loom
   * Project Amberが一番わかりやすい改善で、コーディングを簡潔に書ける文法の変更をいくつもとりいれることになります。例として以下ととりあげていました。
     * 変数宣言するときに、自明な場合(例えば代入文の右辺を見てわかる場合)、長いクラス名の型宣言を書かなくてもvarとするだけでよい。
     * switch文で、対象となるインスタンスの型に応じて呼び出すメソッドを分けるようなよくあるコードをさらに簡潔に書けるような言語拡張 
 * JFR(Java Flight Recorder)というJDK標準のプロファイラーの新機能がよくできていました。
   * いままでのJDK標準のプロファイラーでは、稼働しているJVMにアクセスして、ある時点のメモリ内のオブジェクトのスナップショットをとるぐらいでした
   * Java9のJFRは、あやしいオブジェクトが長い間使用されずに残っていると、それをメモリリークの候補として提示してくれるようです
 * Javaの傾向について
   * 10年前、JavaはAmazonやGoogleなどが採用して一気に世界で人気を得ることになりました。
   * 今は、というと、そういった主要なWebカンパニーは、Javaへの興味は失われて、Rubyなどに移っています。
   * ところが、RedMonkの最新の調査では、Javaは世界で最も使われている言語ということが証明されている。
   * 開発自体が主要なビジネス活動の一部であるそういったWebカンパニーでは、言語自体の表現力の善し悪しが致命的ですが、
   * 通常の事業会社では、安定したJava Virtual Machineと開発者を確保できるJavaのほうが魅力的であるという見解を示していました。
   * Javaにはそういった強みがあるので、Oracleが6か月サイクルのJavaSEのリリースを実践し、常に言語の改善に取り組んでいれば、
   * 主要なWebカンパニーも再度戻ってくるだろうとの見解でした。
 * Java9で導入されるモジュール化技術について (=Project Jigsaw)
   * Java9で導入された「モジュール」とは、複数のJavaパッケージをまとめて再利用する単位
   * 作り方は簡単で、module-info.javaという名前のコードに、外部に提供するパッケージ名と、外部から必要とするパッケージ名を記述して、コンパイルして、jarファイルに入れるだけ
   * module-infoをもとに、コンパイル時と実行時にチェックが入り、必要なパッケージが不足している場合はエラーをはきます。
   * ただし、mavenのように必要なパッケージのバージョンまでチェックをすることはできなさそうなので(要確認)、mavenなどのビルドツールは引き続き必要となりそうです。
   * デモでは、実行に255MBのイメージを必要としていたサンプルプログラムが、必要パッケージだけ残して40MBに削減していました。
   * 注意することとして、Java9は、Java8以前のAPIで書いたコードが動かないこともあるとのこと。ただし、主要なライブラリ類はすべてテストを通過しているとのこと。
   * 
 * 講演の動画はこちら
   * https://www.oracle.com/javaone/on-demand.html

   
------------------------------------------------------------------------------------------------------------------
## Panel: Accelerating the Adoption of Java EE 8 with MicroProfile [CON1825] ##
IBM Kevin Sutter
Redhat JBoss Mark Little
Redhat John Clingan
Tomitribe David Blevins
Payara Mike Croft

MicroProfileとはJavaEE7のサブセットで、IBMやRedhat、Tomitribeなどの数社が、策定を進めているものです。
MicroProfileはクラウド上でマイクロサービスを採用する設計を想定しており、最低限のモジュールの組み合わせで、
また、JavaEEの策定プロセスとは別のプロセスで、革新的なスピード感のある仕様策定を実現しようとしています。
2017年10月現在でバージョン1.2です。バージョン1.2の内容は、
JavaSE8,CDI1.2,JAX-RS2.0.1,JSON-P1.0,Common Annotations 1.2などJavaEEから取り込んだものと、
独自仕様として、MicroProfile Config 1.1, MicroProfile Fault Tolerance 1.0, MicroProfile Health Check 1.0
MicroProfile Metrics 1.0,MicroProfile JWT Authentication 1.0を加えたものです。
Health CheckやFault Toleranceは昨年のJavaOne2016で、JavaEE8に加えられる予定であったものの、
JavaEE8の最終版では結局取り除かれていたものです。JavaEEの仕様策定がいかに時間がかかるかがわかります。

JWT Authenticationを特に紹介したい。マイクロサービスでは、異なるサービス間での通信が頻繁に起こります。
JWT Authenticationではこのサービス間通信を安全に実現するものです。こういったものがJavaEEにはまだ搭載できていない。

MicroProfileはEE4Jの傘の下で、さらに今後も活動を進めていきます。

Refeence Implementationといったものはなくなります。

質問：既存のアプリケーションをMicroProfileに移行する方法はありますか？
既存のEEにMicroProfileのAPIを追加することはできます。それらは干渉することはない。

https://drive.google.com/file/d/0B7PK4ZIk1mjAUTJBem1FWTEwdDQ/view

------------------------------------------------------------------------------------------------------------------
## Journey’s End: Collection and Reduction in the Streams API [TUT6118] ##
#### 概要： ####
 * スピーカー：　Maurice Naftalin
 * Java8から導入されたStream APIやラムダという技術において、特にreduceとcollectorという一番わかりにくい終端操作を対比して説明してくれました。
 * Stream APIは複数の演算を並列処理化するための仕組みを持っています。
 * ただし、並列処理化させるには、個々の演算がいくつかの規則を守っていることが前提となっているAPIがあります。
 * そういった一部のStream APIはこの規則をコードに強制します。
 * そのため、並列処理をする気がないのにStream APIを使用すると、直観的には理解できない部分で思わぬ文法エラーでつまづきが起こりそうな気がしました。
 * 単純に「配列の処理を簡潔に書きたい」という意図でStream APIを採用すると想定以上に手間がかかるからやめたほうがよいな、と感じました。
 * また、Java10で、ラムダ式の文法がさらに変更される予定があり、Java8の今の文法で開発すると、後で書き直す必要もありえます。
 * ちなみに、説明はなかったものの、おそらく制約の強いforEach, reduce, collectの順に並列処理時の性能がよいんだろうなと思います。

#### 内容： ####
 * 一番最初は、最も直観的にわかりやすいforEach()メソッドを使用して、配列内の各要素の総和を求める累積演算の例でした。
 * forEachで副作用のある処理をしようとすると、冒頭で説明したように、forEach()で並列処理化できない可能性がありコンパイルエラーになる例でした。
 * ただし、すべての並列処理不可能な記述がコンパイルでチェックされるわけではないので注意が必要です。
 * ここでいう副作用のある処理とは、ある要素に対する演算の結果が、別の要素の演算に影響を与えるという意味です。
 * for分を使って累積演算をしていた例では、forEachに置き換えると、コンパイルエラーになりました。なぜなら、forEachは各要素への演算が
 * 独立していて、累積的な演算をすることを想定していないからです。並列処理を想定していない人は、forEachでなぜコンパイルエラーになるのか迷うかもしれません。

 * forEach()ではできなかったことが、reduce()メソッドを使うと実現できます。
 * しかし、どんな累積演算も可能ではなく、まず個々の演算が”結合律"を満たす必要があることと、
 * また、identityと称される累積演算の初期値を表す変数はステートレスでなくてはならない、ということ。
 * identityでコレクションを使用すると、並列処理化したときに正しく演算できなくなることを説明してくれました。
 * 結合律の例として、a+b+cという計算をしたいとき、a+bを先に計算してからcを足しても、b+cを先に計算してからaを足しても同じ結果になることなどがあげられます
 * 上記の制約がひっかかってしまう場合は、collector()を使用することになります。
 * ちなみにここでいうreduceは、数学的な用語で、和訳は、引き算ではなく、畳み込みと訳すのが適切なようです。
 * collector()はSQLの集計処理に似ていて、Group Byや、Havingと同等の処理が可能です。

#### 感想： ####
 * いろいろと時間をかけて説明してくれたのですが、結局Java8のStream APIのJavadocに記載されていることを説明してくれているだけでした。
 * ただ、このセッションの解説なしで、Javadocを読んでも全然わからなかったと思います。
 * https://docs.oracle.com/javase/jp/8/docs/api/

 * その他：
 * CollectorのtoMap()はtoMapはキーが重複するとIllegalStateExceptionをスローする
   * 並列処理内での例外発生の対応処理は難しいです。他の処理がどこまで進んでいるのか分からないなかで、どう対応するかを決めなければならないからです。
   * キーが重複してもよいようなMapの実装に変えたい場合は、mapFactoryを引数に渡せばよい
 * ここからcollectorのサンプルプログラム
   * 年齢ごとのリスト 
{{{
collect(groupingBy(Person::getAge)) returns Map<String, List<Person>>
}}}
   * 年齢ごとの名前リスト
{{{
 collect(groupingBy(Person::getAge,mapping(Person::getName,toList()))) returns Map<Integer, List<String>>
}}}
   * 年齢ごとの人数 
{{{
collect(groupingBy(Person::getAge, counting())) returns Map<Integer, Long>
}}}
   * 都市ごとの平均 
{{{
collect(groupingBy(Person::getCity, averageInt(Person::getAge))) returns Map<City,Double>
}}}
   * 人口が１人以上の都市一覧 
{{{
collect(groupbingBy(Person::getCity, counting())).    //Map<City, Long>を返す
                                                        .entrySet().stream()
                                                        .filter(e -> e.getValue() > 1)
                                                        .map(Map.Entry::getKey())
                                                        .collect(toSet())
}}}
   * 最も頻度の高い年齢 
{{{
collect(groupingBy(Person::getAge,counting())       //Map<Ineger,Long>
                              .entrySet().stream()
                              .max(Map.Entry.comparingByValue())
                              .map(Map.Entry::getKey)                                       //Optioinal<Map.Entry>
                              .orElse(-1)                                                             //Optional<Integer>

}}}

 * 10 Subtle Mistakes When Using the Streams API
   * https://blog.jooq.org/2014/06/13/java-8-friday-10-subtle-mistakes-when-using-the-streams-api/

------------------------------------------------------------------------------------------------------------------
## Java EE Postmodernism [CON1622] ##

#### 概要： ####
 * 講演者：　Bert Ertman, Lumnis
 * JavaEEが今後どうなるのか展望を、過去の経緯をもとに説明してくれました
 * サーバレス、Baas、Faas、fPassなどといった、クラウド上でアプリケーションサーバ相当の機能を提供してくれるようになる時代では
 * 配置反映(deploy)モデルとしてのアプリケーションサーバ(つまりJavaEEの実装)は今後開発者からあまり意識されないようになり
 * ハードウェアからアプリケーションサーバ相当のサーバまですべてクラウドのホスト側で管理してくれるサーバレスが主要な方式になるでしょう

#### 内容： ####
 * 2016年11月のガートナーの報告によると、2015年からJavaEEによるマーケット規模は縮小傾向にある
 * ベンダーやオープンソースのコミュニティは、JavaEE以外のものを開発することに熱心になりはじめているようです
 * 最近採用されるアーキテクチャの動向をみると、５層構造で業務ロジックをサーバ側に寄せる方式から
 * AngularJSのようにクライアント側にも業務ロジックを持たせる方式にシフトしています
 * これを50対50アーキテクチャと呼ぶことにします。
 * サーバ側の処理がそれなりに軽くなるアーキテクチャが好まれる中で、JavaEEのような重量級のサーバは適切ではありません
 * 軽量なサーバで十分稼働できるアーキテクチャが選ばれる中で、モジュール化はとても重要です
 * モジュール化、マイクロサービス化されたサーバを管理するのはかなり難しく、それをベンダーに任せることが好まれます。
 * Serverlessとは、ミドルウェアをもすべてクラウド側で管理してくれるタイプのサービスで
 * 他のクラウドサービスと異なり、開発者は、業務ロジックを書くことだけに集中でき
 * データの転送量やCPUの処理時間ではなく、何度業務ロジックが実行されたかに対して課金される形態です
 * AmazonのAWS Lambdaなどがサーバレスの例です。

 * ガートナーによる2016年11月の報告書
   * JavaEEサーバ自体の市場規模は2023年に、クラウドの同等サービスの市場規模に負けるとの予測
   * https://www.gartner.com/doc/reprints?id=1-3N8E378&ct=161205&st=sb
 * サーバレスとは：JavaEEなどのミドルウェアもすべてクラウドのホスト側で管理するようなスタイル
   * https://martinfowler.com/articles/serverless.html#WhatIsServerless
 * 講演者Bert Ertmanの類似のプレゼンテーション
   * https://www.slideshare.net/ertmanb

------------------------------------------------------------------------------------------------------------------
## Java EE: Heavyweight or Lightweight—Mythbusters [CON5578] ##

#### 概要： ####
 * 講演者：　Adam Bien
 * 軽量とか重量の比較がよくありますが、講演者は、わざわざ軽量なアプリケーションサーバ（例えばJetty）に追加するよりも
 * 重量なアプリケーションサーバを使用して、不要なものを抜いていけばいいのではないかという主張でした。

 * スピーカーのAdam Bienは常にJavaEEのFull Profileを使用している。わざわざコンパクトなアプリケーションサーバを使う必要がないと思う
 * 単純に、ポート８０番で受付てデータを受信するだけの数行のJavaプログラムが８MBのヒープメモリを消費していることをデモで実証してくれました
 * WildFlyのアプリケーションサーバのファイルサイズが１３８MBで、ヒープメモリ消費を４０MBであることをデモで実証してくれました。
 * クラウド上で２つのWildFlyを起動して一か月放置しても＄１６しかかかりません
 * 講演の動画
   * https://www.youtube.com/watch?v=LwimkQQDhio


------------------------------------------------------------------------------------------------------------------
## Effective Design of RESTful APIs [CON1206] ##

 * 講演者：Mohamed Taman
 * ValidateAPI
 * HTTPResponse & xxxxxx
 * REST Constraint
 * 3 approach to adding an API
    * Brute force   --- leak through 
    * Green field   --- API first
    * Facade strategy --- wrap existing logic
    * Modeling is key to succeed
 * Have a constance process
    * identify participants
    * identify activities
    * identify resource -> every noun, verb is only GET POST PUT DELETE
 * Relationships
    *  /movie/actor
    * /movie/character/actor
    * /actor/movie/charactor
    * ☆　この場合、characterだけがdependent　親フォルダとして決して現れない
 * HTTP is great
    * SOAP vs REST
    * HTTP Responseの中で、statusとcontent typeが重要
 * Cache: Etag is great for cache
    * Cacheを効かせるにはレイヤをうまくつくるとよい
 * Code on Demand
    * gmailのように、新しい機能をインストールせずに機能追加できる
  * HATEOS
    * RESTのレスポンスの中に、次に利用できる機能のURLが入っている。


------------------------------------------------------------------------------------------------------------------
## Refactoring to Functional Style [CON7323] ##
 * 講演者：　Venkat Subramaniam

 * 最初は、ファイルを読み込んで、条件に一致する行を絞り込むプログラムのコーディング
 * ３．Grouping
 * ４．Phtyagorean triplesの例：何をするのかがすごくわかりやすい
 * ５．sum of 
  * flatMap --> flatMapは入れ子の構造のStreamを一元配列に変換する
 * やはり、サンプルは数学的な処理が多い。契約DBのようにいくつも入れ子になった構造データを
　　処理しようとすると、どうしてもStreamではきれいに書けない。
　　Streamは、一元配列だけに最適という結論でよいか？
 * lazyが一番のベネフィット

------------------------------------------------------------------------------------------------------------------
## Ask the JDK Architects [CON6119] ##
Mark Reinhold
Brian Goetz
Alex Buckley
John Rose

 *Q: Java Virtual Machineのバージョン９で特に強調すべき仕様はなんですか？
    * 事実上のファイナルであれば定数として取り扱うように

https://www.youtube.com/watch?v=Pr2v9E_oPXI

------------------------------------------------------------------------------------------------------------------
## When Should You Look at GraphQL as an Alternative to REST APIs? [CON1673]] ##
Jobinesh Purushothaman
GraphQL

------------------------------------------------------------------------------------------------------------------
## Going Reactive with Spring 5 and Project Reactor [CON1708] ##
https://www.youtube.com/watch?v=wBArLch07lw
Mark Heckler
Josh Long
Spring5から、ReactiveProgrammingがサポートされるようになった。
https://github.com/spring-projects/spring-framework/wiki/What's-New-in-the-Spring-Framework#whats-new-in-spring-framework-5x

------------------------------------------------------------------------------------------------------------------
# Delivering Better Code Faster with Spock [CON6182]　Burk Hufnagel #
https://vimeo.com/154136945
SpockというGroovyで動作するテストフレームワーク。JUnitが有名だが、テストコードを
簡潔にすることができるし、結果もわかりやすい。さらに、単体テストだけでなく、UATレベル
もカバーできるほど、テストケースの表現が豊富にできる。テストコードの記述が、スクリプト
言語のGroovyならではの簡潔な記述ができるものの、Groovy言語の範囲内での
テストケース記述になるので、シンタックスエラーなどをIDEがコーディング中でも検出してくれる。
以下のように、JUnitだけでは手が届かなかった部分も１つで対応できる点が魅力。

UAT:   Spck  - Cucumber
HTTP: Geb   - Selenium
Unit:   Spock - JUnit
Mock/Spy: Spock Mockito


------------------------------------------------------------------------------------------------------------------
## Transactions for Microservices? Really? [CON1725] ##
Mark Little
Tom Jenkinson

## What’s New in JAX-RS 2.1? [CON3625] ##
David Delabassee

------------------------------------------------------------------------------------------------------------------
## Developer Keynote [KEY7383] ##

開発者の動線が、クラウド化とマイクロサービス化によってどう変わるかという解説でした。
ただ、Oracleのセールス色が強かったので、そこは、中立的に見るべきものでした。

 * Amit Zavery, Senior Vice President Oracle Cloud Platform, Oracle 
 * Cloudによって、スケールダウンのメリットを得られるMicroserviceという選択肢を選ぶ可能性が高まり、
 * Microserviceによって、チームをもっと細分化することができ、
 * チームが細分化されると、それぞれのチームで得意なプログラミング言語を選択する体制(polyglotと呼ぶ)がとれ、
 * Microservice化によって、APIの設計が実装の詳細化より優先され、
 * Cloudとの関係性はなさそうだが、いろいろなデバイスを想定したアプリケーションを設計することになる。

 * 開発者はClould上で開発し、ビルドからリリースまでが統合化・自動化されていて開発効率がよいなどなどでした。

 * 本当にそうなるのかどうかはおいておいて、クラウド化とかMicroService化をする際は、開発フローも一変させてしまうとさらにメリットが得られる感覚を受けました。各端末には高価でインストールできないようなミドルウェア（データベースサーバや、メッセージングシステムなど）を単体テストレベルで使用できたり、自動テストの環境を準備する手間を省いたりするメリットとして享受するべきだと思いました。逆に、開発やテストだけ端末上で実施しようとすると、端末とクラウドの環境を同期化する手間が多くかかるのではないかという懸念が生まれます。


https://www.oracle.com/openworld/on-demand.html?bcid=5600354378001

------------------------------------------------------------------------------------------------------------------
## JCPパーティ ##
　UFJの高橋さんとお会いした。JavaEE9はあきらめて、Springでいくそうだ。
　基幹システムではまだ実現していないものの、Cloudの方針で進めており、
　理由がなければCloudにする方向のようだ。ただし、Clouldの魅力である、
　スケールダウンが以外に難しいらしい。わざと落としたプロセスを再起動するときに
　起動できなかったりすることがあり、そういった障害の分析にかなり手間がかかっている模様。


------------------------------------------------------------------------------------------------------------------
## The Java EE-stic (=No Dependencies) Way to Develop HTML5 Applications [CON5567] ##
Adam Bien


------------------------------------------------------------------------------------------------------------------
## TestContainers: Integration Testing Without the Hassle [CON3827] ##
Anton Arhipov

------------------------------------------------------------------------------------------------------------------
## Java EE 7 with Apache Spark for the World’s Largest Credit Card Core Systems [CON4998] ##
Hirofumi Iwasaki
Ville Misaki

------------------------------------------------------------------------------------------------------------------
## Selenium Testing Patterns Reloaded [CON3276] ##
Jorge Hidalgo
Vicente Gonzalez Arellano

------------------------------------------------------------------------------------------------------------------
## JavaScript: Does It Make Sense In Large Web and Mobile Apps? [CON5172] ##
Geertjan Wielenga
John Sim

------------------------------------------------------------------------------------------------------------------
## Java Test Automation for REST, Web, and Mobile [CON6070] ##
Edson Yanaga
Elias Nogueira


