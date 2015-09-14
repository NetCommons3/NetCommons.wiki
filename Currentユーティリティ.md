このユーティリティは、共通のデータを一元管理するためのユーティリティである。[NetCommonsAppController::beforeFilter()](https://github.com/NetCommons3/NetCommons/blob/master/Controller/NetCommonsAppController.php#L150)でリクエストからFrame、Block、Room、Page、Permission、User等のデータを取得し、必要に応じてController（Component）、Model（Behavior）、View（Helper）で利用することができる。


## 利用方法
### データの取得【 Current::read() 】
（例）
https://github.com/NetCommons3/Blocks/blob/master/Model/Behavior/BlockBehavior.php#L203

> Current::read('Language.id')<br>
Current::read('Room.id')<br>
Current::read('Block.key')<br>
Current::read('Frame')<br>
・・・

### 権限チェック【 Current::permission() 】
（例）
https://github.com/NetCommons3/Announcements/blob/master/Controller/AnnouncementsController.php#L62

> Current::permission('content_publishable')<br>
Current::permission('content_editable')<br>
Current::permission('content_creatable')<br>
・・・

※ただし、基本的には、ComponentやBehavior、Helperのラッピングしたメソッドを使用。

> PermissionComponent<br>
WorkflowBehavior::canCreateWorkflowContent<br>
WorkflowBehavior::canEditWorkflowContent<br>
WorkflowBehavior::canDeleteWorkflowContent<br>
WorkflowHelper::canEdit<br>
WorkflowHelper::canDelete<br>
・・・



## 保持しているデータ
※詳しくは、Current::$currentをvar_dumpやprint_rで確認して下さい。

	Array
	(
		[User] => Array
			(
				[id] => 1
				[username] => admin
				[key] => 640f981d6104fd21463d674f18477348
				[avatar] => 
				[avatar_file_id] => 
				[is_avatar_public] => 
				[handlename] => admin
				[is_handlename_public] => 
				[is_name_public] => 
				[email] => 
				[is_email_public] => 

				・・・

				[Role] => Array
					(
						[id] => 1
						[language_id] => 2
						[key] => system_administrator
						[type] => 1
						[name] => システム管理者
						[is_systemized] => 1
					)

			)

		[Language] => Array
			(
				[id] => 2
				[code] => ja
				[weight] => 2
				[is_active] => 1
			)

		[PluginsRole] => Array
			(
				[13] => Array
					(
						[id] => 13
						[role_key] => system_administrator
						[plugin_key] => rooms
					)

				[20] => Array
					(
						[id] => 20
						[role_key] => system_administrator
						[plugin_key] => user_manager
					)

			)

		[Page] => Array
			(
				[id] => 1
				[room_id] => 1
				[parent_id] => 
				[lft] => 1
				[rght] => 2
				[permalink] => 
				[slug] => 
				[is_published] => 1
				[from] => 
				[to] => 
				[is_container_fluid] => 
			)

		[Room] => Array
			(
				[id] => 1
				[space_id] => 2
				[page_id_top] => 1
				[root_id] => 
				[parent_id] => 
				[lft] => 1
				[rght] => 2
				[active] => 1
				[default_role_key] => visitor
				[need_approval] => 1
				[default_participation] => 1
				[page_layout_permitted] => 1
			)

		[ParentPage] => Array
			(
				・・・
			)

		[RolesRoomsUser] => Array
			(
				・・・
			)

		[RolesRoom] => Array
			(
			 ・・・
			)

	（省略）

		[Permission] => Array
			(
				[page_editable] => Array
					(
						[id] => 9
						[role_key] => room_administrator
						[type] => room_role
						[permission] => page_editable
						[value] => 1
						[fixed] => 1
						[roles_room_id] => 1
					)

				[block_editable] => Array
					(
						・・・
					)

				[content_readable] => Array
					(
						・・・
					)

				[content_creatable] => Array
					(
						・・・
					)

				[content_editable] => Array
					(
						・・・
					)

				[content_publishable] => Array
					(
						・・・
					)

				[content_comment_creatable] => Array
					(
						・・・
					)

				[content_comment_editable] => Array
					(
						・・・
					)

				[content_comment_publishable] => Array
					(
						・・・
					)

				[block_permission_editable] => Array
					(
						・・・
					)

				[html_not_limited] => Array
					(
						・・・
					)

			)

		[Plugin] => Array
			(
				[id] => 5
				[language_id] => 2
				[key] => announcements
				[name] => お知らせ
				[namespace] => netcommons/announcements
				[weight] => 
				[type] => 1
				[default_action] => announcements/view
				[default_setting_action] => announcement_blocks/index
			)

		[Frame] => Array
			(
				[id] => 1
				[language_id] => 2
				[room_id] => 1
				[box_id] => 3
				[plugin_key] => announcements
				[block_id] => 1
				[key] => frame_1
				[name] => お知らせ
				[header_type] => default
				[translation_engine] => 
				[is_first_auto_translation] => 
				[is_auto_translated] => 
				[weight] => 1
				[is_deleted] => 
			)

		[Box] => Array
			(
				[id] => 3
				[container_id] => 3
				[type] => 4
				[space_id] => 
				[room_id] => 1
				[page_id] => 1
				[weight] => 1
			)

		[Block] => Array
			(
				[id] => 1
				[language_id] => 2
				[room_id] => 1
				[plugin_key] => announcements
				[key] => block_1
				[name] => NetCommons 3! セッティングモードで編集しよう.
				[public_type] => 1
				[from] => 
				[to] => 
				[translation_engine] => 
				[is_auto_translated] => 
				[is_first_auto_translation] => 
			)

	)


### その他
上記以外のメソッドについては、下記のコードを参照してください。
https://github.com/NetCommons3/NetCommons/blob/master/Utility/Current.php