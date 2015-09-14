# Currentユーティリティ

https://github.com/NetCommons3/NetCommons/blob/master/Utility/Current.php

このユーティリティは、共通のデータを一元管理するためのユーティリティである。[NetCommonsAppController::beforeFilter()](https://github.com/NetCommons3/NetCommons/blob/master/Controller/NetCommonsAppController.php#L150)でリクエストからFrame、Block、Room、Page、Permission、User等のデータを取得し、必要に応じてController（Component）、Model（Behavior）、View（Helper）で利用することができる。

## 利用方法

### Current::read()

