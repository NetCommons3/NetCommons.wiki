# Currentユーティリティ

https://github.com/NetCommons3/NetCommons/blob/master/Utility/Current.php

このユーティリティは、共通のデータを一元管理するためのユーティリティである。[NetCommonsAppController::beforeFilter()](https://github.com/NetCommons3/NetCommons/blob/master/Controller/NetCommonsAppController.php#L150)でリクエストからFrame、Block、Room、Page、Permission、User等のデータを取得し、必要に応じてController（Component）、Model（Behavior）、View（Helper）で利用することができる。

## 保持しているデータ


## 利用方法

### データの取得【 Current::read() 】

参考：
https://github.com/NetCommons3/Blocks/blob/master/Model/Behavior/BlockBehavior.php#L203

> Current::read('Language.id')<br>
Current::read('Room.id')<br>
Current::read('Block.key')<br>
Current::read('Frame')<br>

### 権限チェック【 Current::permission() 】

> Current::permission()