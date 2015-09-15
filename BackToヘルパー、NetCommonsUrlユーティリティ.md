## BackToヘルパー

### button()

キャンセルや閉じるなどで使用する<button>タグを表示する。<br>
※pageButton()、indexButton()から呼ばれる

### pageButton()

プラグインURLからページURLに遷移する<button>タグを表示する。<br>
※未使用

### indexButton()

一覧表示画面に遷移する<button>タグを表示する。<br>
厳密には、plugins.default_actionフィールド、plugins.default_setting_actionフィールドに遷移する。

※未使用

### linkButton()

キャンセルや閉じるなどで使用する<a class="btn btn-default">タグを表示する。<br>
※pageLinkButton()、indexLinkButton()から呼ばれる

### pageLinkButton()

プラグインURLからページURLに遷移する<a class="btn btn-default">タグを表示する。<br>
※未使用

### indexLinkButton()

一覧表示画面に遷移する<a class="btn btn-default">タグを表示する。<br>
厳密には、plugins.default_actionフィールド、plugins.default_setting_actionフィールドに遷移する。<br>
※未使用

## NetCommonsUrlユーティリティ

### backToPageUrl()

ページに遷移するためのURLを生成する

	if ($this->AccessCounterFrameSetting->saveAccessCounterFrameSetting($data)) {
		$this->redirect(NetCommonsUrl::backToPageUrl());
		return;
	}


### backToIndexUrl()

plugins.default_actionフィールド、plugins.default_setting_actionフィールドに遷移するURLを生成する

	if ($this->AccessCounter->saveAccessCounter($data)) {
		$this->redirect(NetCommonsUrl::backToIndexUrl('default_setting_action'));
		return;
	}



### actionUrl()

アクションURLを生成する。

	$url = NetCommonsUrl::actionUrl(array(
		'controller' => $this->params['controller'],
		'action' => 'view',
		'frame_id' => $this->data['Frame']['id'],
		'key' => $bbsArticle['BbsArticle']['key']
	));
	$this->redirect($url);

