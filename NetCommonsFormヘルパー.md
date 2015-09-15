## NetCommonsFormヘルパー

このヘルパーは、FormHelperを継承したものです。必要に応じてオーバライドもしくは、メソッドを追加しています。

### input()

FormHelper::input()をオーバライドし、共通的な属性を設定する。また、エラー文字を赤色で表示する

	<?php echo $this->NetCommonsForm->input('Block.name', array(
			'type' => 'text',
			'label' => __d('access_counters', 'Access counter name'),
			'required' => true
		)); ?>
	
	※required => trueにすると、ラベル横に「*」を表示する

_基本的に、このinputメソッドを使用する事とする_

### radio()

FormHelper::radio()をオーバライドし、共通的な属性を設定する。

### inlineCheckbox()

チェックボックスをインライン表示する

	<?php echo $this->NetCommonsForm->inlineCheckbox('BbsSetting.use_comment', array(
				'label' => __d('bbses', 'Use comment')
		)); ?>

### wysiwyg()

Wysiwygを表示するためのメソッド

	<?php echo $this->NetCommonsForm->wysiwyg('Announcement.content', array(
			'label' => __d('announcements', 'Content'),
			'required' => true,
		));
