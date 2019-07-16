# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[3rd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/3rd_week_completed.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 先週の課題の回答について

[3rd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/3rd_week_completed.unitypackage) をインポートしてください。こちらに課題の回答が含まれています。今週はこの続きから始まるので、皆さんインポートしてください。自分の回答を保存しておきたい人は、プロジェクトごとバックアップコピーを取り、パッケージをインポートしてください。もしくは新しい空の Unity プロジェクトを作ってパッケージをインポートしてください。

# 今回のテーマ

1. 背景を作る
2. ゲームループを作る

# 準備

1. [4th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/4th_week_assets.unitypackage) をダウンロードしてプロジェクトにインポートする
   - 以下のスクリプトが更新されているので注意してください
     1. [EnemyBulletController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/5f5bf52788373fcc57aac976c41e1d9d40914b38#diff-d483144d8fb05580bc3f44ffb79209db)
     2. [EnemyGenerator.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/5f5bf52788373fcc57aac976c41e1d9d40914b38#diff-c008e0266839709dd35c3e56df498cc8)
     3. [MoveObjectCurve.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/5f5bf52788373fcc57aac976c41e1d9d40914b38#diff-ff1a7637ac00073c7515dccb65c6b2ed)
     4. [PlayerController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/5f5bf52788373fcc57aac976c41e1d9d40914b38#diff-f41a9748fc7daee482568757de62c61a)

# 背景を作る

1. /Assets/Sprites/Space スプライトをシーンの原点に配置する
   - Z座標はカメラから離し、背景としてキャラクターより後ろに表示させるようにすること
2. GameManager オブジェクトに Background Controller コンポーネントを追加し、以下のように、設定の Background Sprite に Space スプライトの GameObject をアサインする
   - ![image](https://user-images.githubusercontent.com/4126881/61314573-de6f1400-a837-11e9-911a-2c19feb6d340.png)
3. シーンを実行し、背景がスクロールすることを確認する

## ポイント

1. Background Controller スクリプト コンポーネントは指定された Background Sprite を複製し、切り替えながらスクロールさせている
2. 背景画像は GIMP を使って作った
   - やり方は[こちら](https://www.google.com/search?q=gimp+星空)を参照
3. マップチップを組み合わせて大きな背景画像を作ることも GIMP でできる
   - 参考: [GIMP のグリッド(格子線)を使って画像を正確に配置する方法](https://synclogue-navi.com/gimp-grid)

# 自機をやられるように設定し、プレハブ化する

1. Player オブジェクトにトリガーを設定し、適当に調整する
   - 設定例:
      ![image](https://user-images.githubusercontent.com/4126881/61315110-04e17f00-a839-11e9-8b68-c0c0307ac477.png)
2. <u>全ての</u>敵のプレハブに Enemy というタグを作って割り当てる (case-sensitive)
3. 敵の弾のプレハブに EnemyBullet というタグを作って割り当てる (case-sensitive)
   - ![image](https://user-images.githubusercontent.com/4126881/61315371-94872d80-a839-11e9-9ba7-a36f55720bfd.png)
   -  ![image](https://user-images.githubusercontent.com/4126881/61315535-ef208980-a839-11e9-8308-c739402f8546.png) ![image](https://user-images.githubusercontent.com/4126881/61315639-2b53ea00-a83a-11e9-81f8-e9c9d6e3c54a.png)
4. シーンを実行し、敵または敵の弾にぶつかって自機が消えることを確認する
5. 確認出来たら、Player オブジェクトをプレハブ化し、<u>シーン上の Player オブジェクトは削除するか無効化しておく</u>

## ポイント

1. PlayerController 内の OnTriggerEnter2D 内でタグを使って衝突相手を判別している

# ゲームループを作る

1. GameManager オブジェクトに GameManager コンポーネントを追加し、項目 Player Prefab に Project ウィンドウから Player プレハブアセットをアサインする
   - ![image](https://user-images.githubusercontent.com/4126881/61316484-0bbdc100-a83c-11e9-8dd9-014f65c4e5b2.png)
2. GameManager オブジェクトの Enemy Generator コンポーネントの項目 Play On Start をオフにする
   - ![image](https://user-images.githubusercontent.com/4126881/61317100-46742900-a83d-11e9-85ab-00b69a6136a6.png)

## ポイント

1. Game Manager コンポーネントでゲームループ（ゲームが始まって、終わる）を管理している
2. プレイヤーがいなくなった時にエラーが起きないようにいくつかのスクリプトを修正している
3. ゲームの状態管理をしているが、この変数（実際は定数）は、本来 const または enum を使って定義すべき

# 課題

1. 残機数を画面上に表示せよ
   - 残機数は数字でよい
   - 可能であれば、自機の画像を残機数分表示するとよりよい
2. 敵を倒したら点数が加算されるようにせよ
   - GameManager.AddScore() を呼び出すことで点数を加算せよ
   - PlayerController.Die() を参考にするとよい
3. 点数を画面に表示するようにせよ