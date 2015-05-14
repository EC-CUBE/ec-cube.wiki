## 概要

EC-CUBE3.0 では、デザインテンプレートのファイルを探す際に`render()`に渡されたファイルをいくつかのフォルダを順に探査し、該当するテンプレートファイルを発見次第、そのデザインテンプレートのファイルを利用する。  
なお、Pluginによるデザインテンプレートへの介入は許容するが、完全な上書きは認めない

### 探査順

* フロント
  * デフォルトのtemplate_nameは`Default`とする。  
```
  1. app/template/[template_name]
  2. src/Eccube/Resource/template/Default
  3. app/plugin/[plugin_name]/Resource/template/[template_name]
```

* 管理画面
  * 管理画面のtemplate_nameは`Admin`とする
```
1. app/template/Admin
2. src/Eccube/Resource/template/Admin
3. app/plugin/[plugin_name]/Resource/template/Admin/[template_name]
```

### 探査例

* フロントの例  
デザインテンプレート名「MyDesign」を利用しており、Controllerで
`$app['view']->render('TemplateDir/template_name.twig');`  とされている場合  
```
 1. app/template/MyDesign/TemplateDir/template_name.twig
 2. src/Eccube/Resource/template/Default/TemplateDir/template_name.twig
 3. app/plugin/[plugin_name]/Resource/template/TemplateDir/template_name.twig
```

* 管理画面の例  
`$app['view']->render('Product/index.twig');`  とされている、商品マスターのテンプレートをカスタマイズし、app/以下においている。

```
 1. app/template/Admin/Product/index.twig
 2. src/Eccube/Resource/template/Default/Admin/Product/index.twig
 3. app/plugin/[plugin_name]/Resource/template/Admin/Product/index.twig
```

## 管理画面での編集時の挙動（ブロック編集やページ詳細） 

現在利用しているテンプレートを読み込み。なければ標準(src/Eccube/Resource/template/Default/以下のファイル）をもってきて、新たにapp/template/Default/以下に保存

### 読み込みイメージ

```
if (app/template/[TPL_CODE]/block/category.tpl) { 
    read(app/template/[TPL_CODE]/block/category.tpl); 
} else { 
    read(src/Eccube/Resource/template/Default/block/category.tpl) 
} 
```

### 保存 

save (app/template/[TPL_CODE]/block/category.tpl) 
