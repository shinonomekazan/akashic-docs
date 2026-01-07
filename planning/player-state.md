# プレイヤーの状態遷移

## 権限の構成

権限|解説|主な権限|備考
----|----|----|----
Guest|非ログインのユーザー|Userになれる|
User|ログイン済のユーザー|Place OwnerやPlayerになれる|
Place Owner|その枠のプレイ権限を持っている人|マルチプレイを開始することができる|
Play Owner|そのマルチプレイを開始した人|あらゆる操作、Viewer等の権限昇格|joinイベント発火はoptional？
Guest Viewer|そのマルチプレイを見ているGuest|受信のみ|
Viewer|そのマルチプレイを見ているUser|受信のみ|
Player|そのマルチプレイに参加している人|操作権|ニコ生ゲームのデフォルト
Joined Player|そのマルチプレイに「ちゃんと」参加している人|操作権|joinイベント発火あり。ニコ生ゲームに無い
Administrator|管理者。あらゆる枠のPlace Owner権、Play Owner権を持つ|全権|

## ユーザー権限

```mermaid
stateDiagram-v2
	guest: Guest
	user: User
	administrator: Administrator
	[*] --> guest
	guest --> user: ログイン
	guest --> administrator: ログイン（権限あり）
	user --> guest: ログアウト
	administrator --> guest: ログアウト
```

以後、Administratorはややこしいので割愛。

## 枠の権限

```mermaid
stateDiagram-v2
	guest: Guest
	user: User
	place_owner: Place Owner
	play_owner: Play Owner
	[*] --> guest
	guest --> user: ログイン
	user --> place_owner: 枠の確保
	place_owner --> play_owner: ゲームプレイの開始
	play_owner --> place_owner: ゲームプレイの終了
	play_owner --> user: 枠権利の失効
	place_owner --> user: 枠権利の失効
```

## 参加の権限

```mermaid
stateDiagram-v2
	guest: Guest
	user: User
	guest_viewer: Guest Viewer
	viewer: Viewer
	player: Player
	joined_player: Joined Player
	[*] --> guest
	guest --> user: ログイン
	guest --> guest_viewer: プレイページにアクセス
	user --> viewer: プレイページにアクセス
	viewer --> player: プレイに参加
	viewer --> joined_player: プレイ開始
	player --> joined_player: プレイ開始
	joined_player --> player: プレイ停止
	player --> viewer: 離脱
	joined_player --> viewer: 離脱
```

ViewerからUser、Guest ViewerからGuestは割愛（プレイページから離脱するとそうなる）。

また、中間の状態として、枠にアクセスしているUserやGuestもいると思われるが、こちらはいったん割愛。

Joined Playerはニコ生ゲームには存在しない概念なので、当初いらんかもしれない。

Guest ViewerからViewerになるにはページ離脱が必要なので、Guest Viewer -> Viewerのパスはない。

## 参加の承認

```mermaid
sequenceDiagram
	actor viewer as Viewer
	actor player as Player
	actor joined_player as Joined Player
	actor play_owner as Play Owner
	viewer ->> play_owner: プレイ要求
	play_owner -->> viewer: 承認
	viewer ->> viewer: Playerに昇格
	viewer ->> play_owner: プレイ開始要求
	play_owner -->> viewer: 承認
	viewer ->> viewer: Joined Playerに昇格
	player ->> play_owner: プレイ開始要求
	play_owner -->> player: 承認
	player ->> player: Joined Playerに昇格
	joined_player ->> joined_player: プレイ停止
	joined_player ->> joined_player: Playerに降格
```

上記の遷移をデフォルトとするが、毎回Play OwnerがViewer -> Playerへの昇格を承認するのは面倒なケースも多い（ニコ生ゲームは実際そんな遷移はしてない）。

この問題を解消するため、Place Ownerがゲームプレイを開始する時、デフォルトの権限を選べるようにしておく。デフォルトの権限がPlayerであるプレイは、ViewerではなくPlayerから始まる。その設定のプレイは、Viewerの存在が無くなるため、以下の状態遷移になる。

```mermaid
stateDiagram-v2
	guest: Guest
	user: User
	guest_viewer: Guest Viewer
	player: Player
	joined_player: Joined Player
	[*] --> guest
	guest --> user: ログイン
	guest --> guest_viewer: プレイページにアクセス
	user --> player: プレイページにアクセス
	player --> joined_player: プレイ開始
	joined_player --> player: プレイ停止または離脱
```

## 付録

### Guestに操作権を与えるべきか

難しい問題だが、BAN等の操作を考慮すれば、この権利を与えることは難しいと判断。

Guest Viewerはプレイを見る事はできるが、プレイに干渉したければログインはしてもらう、という建付けとしたい。操作権はお題でお絵描きのように、UGCを生成できる権限がコンテンツによってはどうしても付与されるので、BAN操作ができないのは厳しいと判断。

なお、GuestであってもユーザーIDをブラウザ単位で付与してそこにBAN操作を紐づける事自体はできるが、キャッシュ削除で突破できる容易性を考慮して、不十分と判断。

