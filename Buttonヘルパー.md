## Buttonヘルパー

### ヘルパーの設定

	public $helpers = array(
		'NetCommons.Button',
	);

※親クラスのNetCommonsAppControllerで設定済み

#### 追加・作成ボタン　addLink()

	<?php echo $this->Button->addLink('', null, array('tooltip' => __d('bbses', 'Create article'))); ?>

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
