このユーティリティは、共通のデータを一元管理するためのユーティリティである。[NetCommonsAppController::beforeFilter()](https://github.com/NetCommons3/NetCommons/blob/master/Controller/NetCommonsAppController.php#L150)でリクエストからFrame、Block、Room、Page、Permission、User等のデータを取得し、必要に応じてController（Component）、Model（Behavior）、View（Helper）で利用することができる。

## 保持しているデータ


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

### その他
上記以外のメソッドについては、下記のコードを参照してください。
https://github.com/NetCommons3/NetCommons/blob/master/Utility/Current.php