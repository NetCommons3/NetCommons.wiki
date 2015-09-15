表示件数を設定するためのヘルパー

### 利用方法

	public $helpers = array(
		'NetCommons.DisplayNumber',
	);

#### ドロップダウンリスト [Bootstrapドロップダウンリスト](http://getbootstrap.com/components/#dropdowns)

	<?php echo $this->DisplayNumber->dropDownToggle(); ?>

#### セレクトボックス

	<?php echo $this->DisplayNumber->select('BbsFrameSetting.comments_per_page', array(
			'label' => __d('bbses', 'Show comments per page'),
			'unit' => array(
				'single' => __d('bbses', '%s article'),
				'multiple' => __d('bbses', '%s articles')
			),
		));

