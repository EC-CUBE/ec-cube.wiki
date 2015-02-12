以下は、EC-CUBE3の開発要件の素案であり、本リリースまで大きく変更する可能性があります。
ご意見や気になる点は、 #51 に集約していきますので、そちらへお願いいたします。

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 



# タスクの分割

## トレーニングアナウンス系
* Silex
* Smarty / Twig
* 開発版導入方法
* GitHub の利用方法
* テストサービスの登録方法




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 




# 方針

## 標準規約

以下の規約に準拠する。
* PSR-0 – オートローディング規約
* PSR-1 – 基本コーディング規約
* PSR-2 – コーディングスタイルガイド




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 





## 動作環境

* OS
  以下でディストリなどの推奨を検討する。
  + Linux
  + Windows
  + Mac
* WebServer
  + Apache
  + WindowsServer
  + Nginx にも対応？・・・(ドキュメントだけでいいはず)
* PHP 5.4.x
  + Silexに依存する。
* MySQL
  + Doctrine などによる。
* PostgreSQL
  + Doctrine などによる。




## 外部コンポーネント/PEAR

### 選定基準

* できるだけ、テストが行われているものを利用する。
* ライブラリの採用時には事前に検討を行う
* EC-CUBEの 3.0.X では基本的に外部ライブラリもAPIの変わらないバージョンを利用する。  

### 開発時には Composer による依存環境の解消を行う

* Composer を標準で採用し、autoloader も同様に Composer 付属のものを利用する。


## ディレクトリ構造

わかりやすい構造とし、PSR-0 に準拠する。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 





## 開発環境
* 基本的に動作を永続できる状態のもの以外は ``PullRequest`` できない。
* テストに失敗する場合はmergeしない。





## 開発提案
* チケットにてプロポーザルを行い、場合によってはコードをWIPとして付属させる。
* 機能は検討後、取り込みを行う。


## プラグイン
* 単体テスト、Webテストともに行えることを条件とする。
* Composer で導入を可能とする。
  + Composer 対応により、テストを容易とする。
  + 依存関係の解消が簡単。
  + 異なるEC-CUBEのバージョンに対応したインストールが可能。
* プラグインのViewはSmarty / Twigとする。
* プラグインはWordpressのようにZIPからの導入も可能に
* プラグインから Routing への追加を可能に
* 以下をプラグインに分離
  + レビュー
  + ガラケー対応
  + 問い合わせ もプラグイン化？要検討
* Composer のリポジトリで導入可能とする。
* イベントで拡張できる内容を増やす
* 現状はClassの拡張が必須だが、複数プラグインの場合には多重継承となってしまうため、
  できるだけ、イベントでの拡張を検討する。
  例：注文完了→メール送信

### 拡張方法
* DIコンテナのクラス名の置き換え
* クラスの拡張
* イベントの登録




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 



## カスタマイズ

### カスタマイズ方法は以下の候補から検討中

1. ``\Eccube\Foo\Bar`` を拡張する際には ``\Eccube\Foo\BarEx`` をしてディレクトリに置くだけで良いようにする。  
その際には ``\Eccube\Foo\Bar`` を継承すればよい
2. 読み込みクラスを``index.php``などで指定する。
```php
$app = new \Eccube\Application();
$app['eccube.foo.bar.class_name'] = '\\Eccube\\Foo\\BarEx';
$app->run();
```
3. プラグインとして開発。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 




# 開発ガイドライン

## Controller

### Controller では基本的に処理を行わないようにする。

* Service を利用する。
* Eventを活用し、Eventをフックにした処理を行う
  例)メール送信：受注完了のイベントから送信。
* 決済やメールなどの処理は ``Service`` として実装する。
* DBからの取得は ``Repository`` として実装する。





## View
* Twig の対応を検討する。
  + オブジェクトへのアクセス対応がよく、.でarrayもObjectもアクセスできる。
  + 処理も早い。
  + メンテが適切に行われているため。
```smarty
{$app.foo->getVar()}
```

```twig
{{ app.foo.var }}
```
* View側でautoescapeを行う
  + 基本は ``autoescape`` をおこない、エスケープ漏れを防ぐ。
* プラグインによるテンプレートの拡張
  + Wordpressのようにタグ式を基本とする。
  + タグは Smarty Extension / Twig Extension として実装を行う。
  + 書き換えも対応予定だが、できる限り対応しない。





## JavaScript

* jQuery2.x系を利用
* underscore.jsを利用？
* eccubeオブジェクトを利用する（window objectを汚さない）
* 利用用途をDOM操作系やValidateに限定し、Ajax通信を行わない
* 管理画面に限り、bootstrap.jsを標準に実装を行う
* テストが行えるようにする。




## Model

### ORM
* ORMの利用を積極的に検討する。
  + Doctrine DBAL
  + Doctrine ORM
  + Eloquent ORM
* Formと連携することにより、保存を簡単かつ拡張可能とする。
```php
    $foo = new Foo();
    $form = $app['eccube.form.foo']($foo);
    $form->handleRequest($request);

    if ($form->isValid()) {
        $em = $this->getDoctrine()->getManager();
        $em->persist($foo);
        $em->flush();
  }
```
* マイグレーション
  + 全てのDB変更をマイグレーションとして用意する。
* スキーマ変更
  + マイナーバージョンアップでは互換性の確保のため、スキーマの変更を行わない。


### クエリ
* 基本的に ``Query Builder`` を利用する。
* 速度を重視し、サブクエリも可能だが、可読性の高いコードを書く。


### トランザクション
* トランザクションが必要な処理は実装を行う。

### ロック
* ロックをどうするか検討する。
  + 悲観的ロック
  + 楽観的ロック




## Routing
* Symfony\Routing を土台として利用する。
* HTTPSも対応する。
* Routing は Matcher のみではなく、UrlGeneratorも利用し、簡単にURLが生成できるようにする。
```twig
{{ path('homepage') }}
{{ url('homepage') }}
```





## 設定
* 設定はYamlを標準とし、 ``app/config/*.yml`` に保存する。
  + 可読性をあげる。
  + キャッシュも検討。
* Configはconstantsを利用せず、DIコンテナ内で呼び出せるようにする。
* プラグインで柔軟に利用・拡張できるように。






## Form

* Symfony Form を利用する。
  + Form の Build / Validation / View に対応している。
  + 複雑な入れ子フォームに対応
  + 非常に簡単にFormが生成できる。
```twig
<form action="#" method="post">
    {{ form_widget(form) }}

    <input type="submit" name="submit" />
</form>
```
* GETメソッドについてはFormを利用しない
* CSRF 対策を行う。
* プラグインでの拡張を可能にする。






## Session

* 現状のSessionを大幅に見直す。
  + 保存するデータが多すぎる。
  + 本当に必要な内容のみを保存するように
* 管理画面の完了メッセージなどはすべてflash messageとして実装する。
* Sessionにオブジェクトを保存する場合には ``__sleep`` ``__wakeup`` をどうするか必ず検討する。





## ログイン
* Symfony\Firewall を利用する。
  + ログインのセキュリティーが担保できる。
  + プラグインでOpenIDなどに対応しやすい
* 各種ログインサービス対応（プラグイン）
  + OpenID対応？
  + 郵便ID対応？
*  ログインの保持
  + Silexでログインの保持ができるため、対応するか検討する。
  + 対応する場合には設定でオンオフできるようにする。





## 権限

* 権限が管理できるようにする。
  + SmyfonyComponentでほぼ自動的に行える。
* プラグインに分離するか、本体に含めるかは要検討。




## カート

* Sessionに入れる方法を検討する。
* interfaceを統一して、SessionCart DbCart などを用意することも検討。





## 注文
* 値引き・手数料などの処理を一括して行える PurchaseService クラスを作成する。
* プラグインから追加可能なようにする。
```php
$app->extend('eccube.purchase.types', function ($types) use ($app) {
    $types[] = new CouponType(); // クーポン
    $types[] = new TimeDiscountType(); // 時間限定割引

    return $types;
});
```
* 決済処理を行う PaymentService クラスを作成する。
  + クレジットカードなどもextendで登録できるようにする。
  + 現状のmoduleのような確認画面の後の決済だけではなく、確認前の決済も可能とする。





## 配送
* 配送処理を DeiiveryService クラスとして実装する。
* 配送条件に応じたDeliveryを設定可能とする。
* デフォルトでは、NoDeliveryType として実装する。




##　国際化

* 基本的にはFW側の機能でなんとかする。
* 管理画面は対応を必須とする。
* ユーザー側は国際化テンプレートを別途検討する。
* 通常はテンプレートをカスタマイズすることを考慮し、日本語対応版をデフォルトとする。




## 管理画面

* 基本的にViewを書かなくても良いようにする。
  + bootstrap の利用。
  + メニューはclass化
* 国際化対応を行う
  + Formなどは定義ファイルのみで自動的に国際化される。
  + Symfony / Twig の国際化を利用する。
* 完了メッセージはJSのAlertを利用しない。
  + ユーザーの操作を妨げない。
  + Bootstrapのflash messageを利用
* RESTfulなURLを持つようにする。
  例：商品の編集 ``https://example.com/admin/product/12/edit`` など。
* プラグインで容易に拡張できる構造とする。




## メール送信

* Swiftmailer をベースとする。
  + 日本語対応、SSL対応など、現状よりセキュアな設定が可能となる。
  + queue もあるため、大量の送信時に有効




## ログ

### Monolog をベースとする。
* 現状よりもログの保存方法が増える
* Slack に通知も可能。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 




## テスト
* WebテストはSilexのWebテストを利用する。
* 単体テスト / Webテストを含め、カバレッジ100％を目指す。
* Webテストシナリオについては大河内さんのSeleniumをまずは移行する。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 




## セキュリティ
* 危険なコードを書きづらいようにする。
* FormなどはDBに保存する前に必ずValidationを行う。
  + 現在は選択肢については入力値がリストにあるかを確認していないが、必ず確認する。
* 他、セキュリティWGの中のインシデントなどを随時共有し、本体に反映する。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 




## バージョンアップ
* バージョンアップのスケジュールをできる限り公開する。
* 安定版を出す。
  + 3.0 ではなく、 3.2 ぐらいで検討、など。
* 自動バージョンアップを行えるようにする。




* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * 


## こんなん？
* Request
	```php
		https://example.com/customer/edit/13/
	```

* Router
	+
	```php
		$app->get('/customer/edit/{customer_id}/', 'Eccube\\Controller\Customer::edit');
	```
	+ 
	```php
		$app->get('/customer/edit/{customerId}/', function($customerId) use ($app) {
			$app['eccube.controller.customer']->edit($customerId);
		});
	```

* PluginList
	```php
		$app['eccube.controller.customer']
			->extend('addEx', 'Plugin\Vendor\Func'));
	```

* Controller
	```php
		class Customer
		{
			public function edit($customer_id)
			{
				// $app['eccube.service.customer'] = new Eccube\Service\Customer();と同義
				$res = $app['eccube.service.customer']->edit($customerId);
				if ($res) {
					return $app['eccube.smarty']->render('complete.tpl', array(
						'customer' => $customer
					));
				}
				return $app['eccube.smarty']->render('fault.tpl');
			}
		}
	```

* Service
	```php
		class CustomerService
		{
			public function edit($customerId)
			{
				$customer = $app['eccube.repository.customer']->find($customerId);
				
				/**************************
				 * ビジネスロジックが入る *
				 **************************/
				
				$app['eccube.repository.customer']->update($customer);
				return array_filter($customer, function($value) {
					return !Util::empty($value);
				});

			}
		}
	```

* Repository
	```php
		class CustomerRepository
		{
			public function find($customerId)
			{
				$repository = $this
					->getDoctrine()
					->getRepository('Eccube:Customer')
				;
				
				$qb = $repository
					->createQueryBuilder('c')
					->where('c.id= :customerId')
					->setParameters(array(
						'customerId' => $customerId
					))
				;
				
				$customer = $qb->getQuery()->getResult();
				return $customer;
			}
			
			public function update()
			{
				// $app['request']->get('hoge')をこねくり回す
			}
		}
	```

* View
	```php
		変わらず
	```