# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[1st_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/1st_week_completed.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 先週の課題の回答について

[1st_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/1st_week_completed.unitypackage) をインポートしてください。こちらに課題の回答が含まれています。今週はこの続きから始まるので、皆さんインポートしてください。自分の回答を保存しておきたい人は、プロジェクトごとバックアップコピーを取り、パッケージをインポートしてください。もしくは新しい空の Unity プロジェクトを作ってパッケージをインポートしてください。

# 今回のテーマ

1. 敵を作る
2. 「一定間隔ごとに」何かをさせるのをどうやって作るかを学ぶ
3. オブジェクトを動かす

# 準備

[2nd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/2nd_week_assets.unitypackage) をインポートする。今回は４つのスクリプト コンポーネントを新規に追加している。

# 敵を作る

1. スプライト Spaceship_4 ~ 7 をまとめて選択し、Scene ウィンドウにドラッグ＆ドロップする
   - スプライトは以下の場所にある
   - ![image](https://user-images.githubusercontent.com/4126881/60397318-cc7a4980-9b86-11e9-8a92-851a403d2644.png)
2. 新しい Animation が作られるので、EnemyDefault という名前で保存する
3. /Assets/Sprites に EnemyDefault (Animation) と Spaceship_4 (Animator Controller) が作られているので、これら２つのアセットを /Assets/Animation/ に移動する
4. Spaceship_4 (Animator Controller) の名前を Enemy に変える
5. Hierarchy 上に Spaceship_4 というオブジェクトができているので、これの名前を Enemy に変える
6. シーンを実行して、敵が以下のようにアニメーションしていることを確認できれば OK です
   - ![image](https://user-images.githubusercontent.com/4126881/60397383-a903ce80-9b87-11e9-85f7-e1683319dae5.gif)

# 敵に弾が当たったら消えるようにする

1. Hierarchy 上の Enemy オブジェクトに Circle Collider 2D を追加する
   - Circle Collider 2D の Radius を適当に調整する
2. Enemy オブジェクトに EnemyController を追加する
3. シーンを実行し、弾を当てたら敵が消えることを確認する

# 敵が弾を出すようにする

## 弾を作る

1. Bullet_1 を Scene 上にドラッグ＆ドロップして弾を作る
   - ![image](https://user-images.githubusercontent.com/4126881/60397661-30524180-9b8a-11e9-92f9-c8e7f09e8096.png)
2. Hierarchy を見ると、作られたオブジェクトは Bullet_1 という名前になっているので、これを以下のように変更する
   1. オブジェクト名を EnemyBullet に変える
   2. EnemyBulletController コンポーネントを追加する
   3. Rigidbody2D コンポーネントの Gravity Scale を 0 にする
   4. Circle Collider 2D コンポーネントを追加し、Is Trigger にチェックを入れ、Radius を適当に調整する
      - ![images](https://user-images.githubusercontent.com/4126881/60397811-d6eb1200-9b8b-11e9-9eb8-fa2bfa600bb1.png)
3. Player オブジェクトの tag を Player に設定する
   - ![image](https://user-images.githubusercontent.com/4126881/60397729-e28a0900-9b8a-11e9-8fa3-5495936a88d6.png)
4. EnemyBullet をプレハブ化し、名前を EnemyBulletPrefab に変える
5. シーンを実行し、弾がプレイヤーの方に向かって飛ぶことを確認する
   - EnemyBulletPrefab をシーンに置くとプレイヤーの方に飛ぶ
6. Hierarchy 上の EnemyBullet (EnemyBulletPrefab) は削除しておく

### 説明

EnemyBulletController.Start() で「弾がプレイヤーの方に飛ぶ」ようにベクトルを計算している。

## トピック： コンパイル エラーとランタイム エラー

## 敵が弾を発射するように設定する

1. Enemy オブジェクト - Enemy Controller の Bullet Prefab に、先ほど作った EnemyBulletPrefab をアサインする
2. シーンを実行して、一秒ごとに敵から弾が発射されることを確認する
3. Enemy オブジェクトをプレハブ化し、名前を EnemyPrefabBase に変える
   - Base と名前を付けたとおり、ここからいろいろなバリエーションを派生させる
4. Hierarchy 上の Enemy (EnemyPrefabBase) は削除しておく

### 説明

EnemyController.Update() で「一定時間おきに何かをさせる」という処理をしている。

# 敵が動くように設定する

1. EnemyPrefabBase プレハブをシーンに配置する
2. MoveObjectStraight コンポーネントを追加する
3. Rigidbody2D コンポーネントの Gravity Scale を 0 にする
4. シーンを実行して、敵がまっすぐ下に移動していくことを確認する
5. EnemyPrefabBase オブジェクトの名前を EnemyStraightDownPrefab に変えて、プレハブ化する
   - 実行中に EnemyStraightDownPrefab をシーンに配置しても同様に下に移動しながら弾を発射していく

## 課題

1. MoveObjectStraight コンポーネントと同様にオブジェクトを動かす MoveObjectWaveDown コンポーネントを用意してある。EnemyStraightDownPrefab プレハブを作ったのと同様に、EnemyPrefabBase と MoveObjectWaveDown コンポーネントを組み合わせて、横に揺れながら下に動く敵のプレハブ EnemyWaveDownPrefab を作れ。
2. 敵のオブジェクトや敵が発射する弾は今回もシーンに残ってしまう。もうゲームに関わらなくなったそれらのオブジェクトを破棄するように修正せよ。
3. 最初はまっすぐ（下に）動くが、プレイヤーと近くなるとプレイヤーに寄ってくるように動くスクリプト コンポーネントを作り、そのコンポーネントを使って新たな動きをする敵のプレハブを作れ。