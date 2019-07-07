# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[2nd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/2nd_week_completed.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 先週の課題の回答について

[2nd_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/2nd_week_completed.unitypackage) をインポートしてください。こちらに課題の回答が含まれています。今週はこの続きから始まるので、皆さんインポートしてください。自分の回答を保存しておきたい人は、プロジェクトごとバックアップコピーを取り、パッケージをインポートしてください。もしくは新しい空の Unity プロジェクトを作ってパッケージをインポートしてください。

# 今回のテーマ

1. ストップウォッチのプログラム（Time.deltaTime の使い方）を学ぶ
2. 敵を生成する
3. タイトル画面を作る

# ストップウォッチのプログラムを学ぶ

1. [3rd_week_stopwatch_asset.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/3rd_week_stopwatch_asset.unitypackage) をダウンロードしてプロジェクトにインポートする
   - アセットは StopWatch シーンと StopWatchController スクリプトのみ
2. StopWatch シーンを実行し、ボタンを押して動作を確認する



## ポイント

1. 動作中はタイマーに Time.deltaTime を加算する
2. スタート/停止・リセットは public 関数として書き、ボタンから呼び出す
3. 表示の更新は「タイマーの数値が変わった時」に行う

# 準備

1. [3rd_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/3rd_week_assets.unitypackage) をダウンロードしてインポートする

# 画面外の敵や弾が消える仕組みを構成する

前回にこの仕組みを作った人はこの作業はやらなくてよい。

1. 画面を囲むようにトリガーを置き、以下のように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/60769618-0b6f4880-a10d-11e9-80cd-1ea86945af1d.png)
2. 敵を適当に配置してシーンを実行し、画面外に出た敵がこのトリガーにぶつかったら消えることを確認する

# 敵を生成する

敵を生成する仕組みを作る。

1. 空の GameObject を生成し、以下のように設定する
   1. 名前を GameManager にする
   2. EnemyGenerator コンポーネントを追加する
   3. Position を画面外の上の方に置く
   4. EnemyPrefabs を以下のように設定する
      - ![image](https://user-images.githubusercontent.com/4126881/60769464-001b1d80-a10b-11e9-84c5-7210756599ea.png)
   5. シーンを実行すると、敵が４体出てくる。それらがいなくなったら、さらに４体出てくる。これが繰り返されれば OK です。

## 課題

プレハブ LShapeEnemies, CurveEnemies は敵の編隊を構成するプレハブである。このような敵の編隊を構成するプレハブを他に３種類作り、EnemyGenerator により敵が生成されるように構成せよ。

# タイトル画面を作る

1. 新しいシーンを作り、Title という名前で保存する

2. 新しい Empty な GameObject を作り、SceneLoader コンポーネントを追加する

3. 新しい UI > Panel オブジェクトを作り、以下のように設定する

   - ![image](https://user-images.githubusercontent.com/4126881/60770308-9c95ed80-a114-11e9-8ec9-baf472e2aab1.png)
   - (Game は自分のロードしたいシーン名を設定する)

   ## 課題

   上記のシーンを作り、画面をクリックするとエラーになる。エラーメッセージを呼んで検索するなどしてトラブルシュートし、「画面をクリックしたらゲームのシーンに切り替わる」ように修正せよ。

   ## タイトルシーンに対してやる（とよい）こと

   1. Panel についている Image を削除・無効にするかアルファを下げて透明にする
   2. 画像を用意して表示する
      - Panel の Image を使って表示してもよい
   3. タイトル文字をつける
      - TextMesh Pro を使うと簡単に凝った文字が作れる
      - TextMesh Pro で日本語を表示するにはフォントのテクスチャアトラスを作る必要がある
   4. 音楽や SFX をつける
   5. フェード切り替えをする
      - [Simple Fade Scene Transition System](https://assetstore.unity.com/packages/tools/particles-effects/simple-fade-scene-transition-system-81753) を使うと簡単だが、検索してもやり方はすぐに見つかる