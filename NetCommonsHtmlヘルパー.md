NetCommons内の共通的な設定をして、HtmlHelperを読みだすためのヘルパー

### script()

javascriptの読み込む際に使用する。

	<?php echo $this->NetCommonsHtml->script(array(
		'/net_commons/js/wysiwyg.js',
		'/announcements/js/announcements.js'
	)); ?>
	
もしくは、
	
	<?php echo $this->NetCommonsHtml->script('/faqs/js/faqs.js', false); ?>

### css

CSSを読み込む際に使用する

	<?php echo $this->NetCommonsHtml->css(array(
		'/bbses/css/style.css',
		'/likes/css/style.css'
	)); ?>

もしくは、

	$this->NetCommonsHtml->css('/blocks/css/style.css');


### json()

json形式でレスポンスを返す

	echo $this->NetCommonsHtml->json(array(
		'announcement' => $announcement
	));

### editLink()

編集画面に遷移するためのリンク。編集ボタンとは異なる。
主に、ブロック一覧などで使用する。

	<?php echo $this->NetCommonsHtml->editLink($bbs['Bbs']['name'], array('block_id' => $bbs['Block']['id'])); ?>

### url()

現在のプラグイン、コントローラ、アクションの他、Frame.idがあれば、Frame.idを付与する。また、block_id、key、origin_idを付けると、自動的に正しいURLに変換する。

	<?php echo $this->Form->create('', array(
			'div' => false,
			'class' => 'nc-bbs-edit-link',
			'type' => 'get',
			'url' => $this->NetCommonsHtml->url(array('action' => 'reply', 'key' => $bbsArticleKey))
		)); ?>

### link()

NetCommonsHtmlHelper::url()に<a>タグを付与する

