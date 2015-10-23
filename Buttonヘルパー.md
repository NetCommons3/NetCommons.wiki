### ヘルパーの設定

	public $helpers = array(
		'NetCommons.Button',
	);

※親クラスのNetCommonsAppControllerで設定済み

#### 追加・作成ボタン　addLink()

	<?php echo $this->Button->addLink('', null, array('tooltip' => __d('bbses', 'Create article'))); ?>

第一引数：title 

　　ボタンに表示するテキスト文字列を設定

　　未設定時は”＋”アイコンのみが表示される

第二引数：url

　　未設定時は、内部で自動的に[プラグイン名]/addの値が設定される。

　　デフォルトのURLに合わない場合は、自分で設定する。

　　設定するのは配列。

    controller

    action

    frame_id

    block_id

　　上記要素をインデックスに持つ配列値を渡す


#### 編集ボタン　editLink()

	<?php echo $this->Button->editLink('', array('key' => $faqQuestion['FaqQuestion']['key']), array(
			'tooltip' => true,
			'iconSize' => 'btn-xs'
		)); ?>

#### 削除ボタン　delete()

	<?php echo $this->Button->delete(
			__d('net_commons', 'Delete'),
			sprintf(__d('net_commons', 'Deleting the %s. Are you sure to proceed?'), __d('announcements', 'Announcement')),
			array('addClass' => 'pull-right')
		); ?>

#### 決定ボタン　save()

	<?php echo $this->Button->save(__d('net_commons', 'OK')); ?>

#### キャンセルボタン　cancel()

	<?php echo $this->Button->cancel(__d('net_commons', 'Cancel'), '', array(
			'data-dismiss' => 'modal',
			'aria-hidden' => 'true',
		)); ?>

#### 決定・キャンセルボタン　cancelAndSave()

	<?php echo $this->Button->cancelAndSave(__d('net_commons', 'Cancel'), __d('net_commons', 'OK')); ?>
