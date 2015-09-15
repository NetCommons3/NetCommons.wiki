コントローラへのアクセスのチェックを行う。

### 設定方法

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'edit' => 'block_permission_editable',
			),
		),
	);

もしくは、

	public $components = array(
		'NetCommons.Permission' => array(
			'allow' => array(
				'add,edit,delete' => 'content_creatable',
				'reply' => 'content_comment_creatable',
				'approve' => 'content_comment_publishable',
			),
		),
	);
	
※コンテンツの編集・削除に関しては、コンテンツの中身自体をチェックする必要があるため、別な方法でチェックを行う。
[Workflowプラグイン::編集権限チェック](https://github.com/NetCommons3/Workflow/wiki#workflowbehaviorcaneditworkflowcontent)、[Workflowプラグイン::削除権限チェック](https://github.com/NetCommons3/Workflow/wiki#workflowbehaviorcandeleteworkflowcontent)を参照