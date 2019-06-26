

# 今回のテーマ

1. プレイヤー（自機）を作り、上下左右に動く機能を作る
2. 弾を作る
3. プレイヤーから弾を発射する

# 準備

第2タームはまた新たなプロジェクトを作って作業します。

1. 新しい 2D の Unity プロジェクトを作る
2. [1st_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/1st_week_assets.unitypackage) をダウンロードして以下のアセットをインポートする
   - ![image](https://user-images.githubusercontent.com/4126881/59974439-42ab0900-95e7-11e9-99d8-4ecfd87d76e2.png)
3. 新しいシーンに名前を付けて保存しておく

# プレイヤーを作る

1. スプライト アセット Spaceship_0 をシーンウィンドウにドラッグ＆ドロップする
   - ![image](https://user-images.githubusercontent.com/4126881/59974503-f3b1a380-95e7-11e9-999a-878d884abf2c.png)
2. オブジェクト名を Spaceship_0 から Player に変え、以下の変更を加える
   1. PlayerController コンポーネントを追加する
   2. Rigidbody2D コンポーネントの Gravity Scale を 0 にする
3. シーンを実行する
   - WSAD またはカーソルキーでプレイヤーが上下左右に動けばよい

## ポイント

InputManager から入力を取得し、それに応じた速度ベクトルを Rigidbody2D.velocity に代入することでオブジェクトを動かしている。

参考: [一般的なゲーム入力](https://docs.unity3d.com/ja/current/Manual/ConventionalGameInput.html)

# 弾を作る

1. スプライト アセット Bullet_0 をシーンウィンドウにドラッグ＆ドロップする

   - ![image](https://user-images.githubusercontent.com/4126881/59976378-9e34c100-95fe-11e9-9021-87a7c6689d7e.png)

2. オブジェクト名を Bullet_0 から Bullet に変え、以下の変更を加える

   1. BulletController コンポーネントを追加する
   2. Rigidbody2D コンポーネントの Gravity Scale を 0 にする

3. Bullet オブジェクトをプレハブ化し、アセット名を BulletPrefab に変える

   - 参考: [プレハブの作り方](https://www.sejuku.net/blog/54672#prefab-2)

4. シーンを実行する

   - 弾が上に飛んでいけばよい
   - また以下の動画のように、実行中に BulletPrefab をシーンにドラッグ＆ドロップしたらそれも上に飛んでいけばよい

   - ![image](https://user-images.githubusercontent.com/4126881/59976433-6f6b1a80-95ff-11e9-9a4b-ead53eb21039.gif)

## ポイント

弾自身に「飛んでいく」機能があることがポイントです。これにより、BulletPrefab 単独で機能の確認ができる。

# プレイヤーから弾を発射する

1. Hirarchy から、シーン上の BulletPrefab オブジェクトを削除する
2. Player オブジェクトの PlayerComponent - BulletPrefab に、BulletPrefab アセットをアサインする
3. シーンを実行する
   - 左クリックまたは左 Ctrl で弾が発射されればよい

## ポイント

弾のプレハブに「飛んでいく」機能があるため、プレイヤーは「弾を生成する」だけでよい。

# 課題

1. 以下の機能を追加せよ。

   1. 現状では、発射された弾はどこまでも飛んでいく。弾がどこまでも飛んでいく処理は無駄であり、弾が残っているとメモリーや CPU リソースを消費する。リソースを節約するため、ある程度の距離を飛んだら弾は破棄される。
   2. 弾を発射する時に効果音を鳴らす。
   3. 発射ボタンを押したままで弾が連射される。

2. 以下の修正を加えよ。

   1. 現状では、弾は一つのスプライトを発射しているのみだが、以下のようにスプライトを２つ並べて発射する。
      - ![image](https://user-images.githubusercontent.com/4126881/59976831-bc9dbb00-9604-11e9-8690-e8ecb8a23fa6.gif)
   2. 現状では、「自機の位置」から弾を発射している。これを以下のように「自機のやや前」から弾を発射する。
      - 現状
        ![image](https://user-images.githubusercontent.com/4126881/59976836-d212e500-9604-11e9-9f2d-4bf7c4f4b030.gif)     
      - 修正後
        ![image](https://user-images.githubusercontent.com/4126881/59976846-e820a580-9604-11e9-91ba-717f526e8620.gif)
   3. 現状では、弾の連射に制限はない。これを「画面内に３発まで」というように連射を制限する。

3. その他

   1. 以下のような横画面シューティングを作成せよ。

      - ![image](https://user-images.githubusercontent.com/4126881/59976853-fc64a280-9604-11e9-9b55-bcc47c8c7300.gif)

      - 上記の素材は https://opengameart.org/content/stg-object-image にあるものを使った

# プレイヤーをアニメーションさせる

1. 新規に Animator Controller アセットを作り、以下の設定をする
   1. Player という名前に変える
   2. Animator ウィンドウを右クリックして新しく空の State を作り、名前を Default にする
   3. Default ステートの Motion に PlayerDefault を割り当てる
      - 以下の画像のようになればよい
      - ![image](https://user-images.githubusercontent.com/4126881/59976668-c9b9aa80-9602-11e9-99da-c96e013d162d.png)
2. Player オブジェクトに Animator コンポーネントを追加し、Controller にいま作った Player という名前の Animator Controller アセットをアサインする
3. シーンを再生する
   - 以下のようにプレイヤーがアニメーションすればよい
   - ![image](https://user-images.githubusercontent.com/4126881/59976741-a3e0d580-9603-11e9-82f2-f72bd6765f79.gif)

## ポイント

PlayerDefault アニメーションクリップアセットは最初にインポートしたパッケージに含まれている。このアニメーションクリップは新規に Animation アセットを作り、シート上に Spaceship_0~3 スプライトアセットをドラッグ＆ドロップして作成している。

参考: [Animation Clipを作成する](https://miyagame.net/animation-make-sprite/#Animation_Clip)

# まとめ

今回は新しい知識は特に使っていない。課題もほとんどのものは特に新しいことを使わなくてもできるため、今までやったことのどれを組み合わせているのか、またどれを組み合わせれば課題を解決できるのかを考えることが重要です。