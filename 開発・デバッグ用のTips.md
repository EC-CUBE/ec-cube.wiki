## デバッグモードの有効化

html/index.phpを書き換えて、Applicationに設定を渡してあげれば、デバッグモードで開発ができます。  
開発の手助けになる、WebProfilerやDebug情報が出力されるようになります。  
設定は、 array('env' => 'dev') です。

#### before
```
<?php

require_once __DIR__.'/../vendor/autoload.php';

$app = new Eccube\Application();
$app->run();
```

#### after
```
<?php

require_once __DIR__.'/../vendor/autoload.php';

$app = new Eccube\Application(array(
    'env' => 'dev',
));
$app->run();
```

## 開発と本番でconfig.ymlを使い分ける

config_dev.yml を用意することで開発環境だけの値を利用することができる  
https://github.com/EC-CUBE/ec-cube/issues/207

## メールの誤送信防止機能

config.yml に delivery_addressを追加することで
メール誤送信を防ぐことが可能
delivery_addressにメールアドレスが設定されていればそのアドレスのみにメール送信されます。
この機能はdev環境でのみ有効となります。

https://github.com/EC-CUBE/ec-cube/issues/195
