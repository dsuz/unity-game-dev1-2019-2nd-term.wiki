# 今日のテーマ

1. 2D Game Kit を使う
2. Kit を使う過程で Unity の機能を学ぶ
3. 標準的なゲームの実装方法を学ぶ

# 準備

1. 新しいプロジェクト (2D) を作る
2. Asset Store から [2D Game Kit](https://assetstore.unity.com/packages/essentials/tutorial-projects/2d-game-kit-107098) をインポートする（もしくは[こちら](https://www.dropbox.com/s/4607lz0p2evwq2j/2D%20Game%20Kit.unitypackage?dl=0)から unitypackage をダウンロードしてインポートする）
3. Project ウィンドウから Assets/2DGameKit/Scenes/Start を開いて実行する
4. 操作方法は以下の通り
   - WASD - キャラクターを動かす
   - Space - ジャンプ
   - S + Space - 降りる
   - O/K - 遠距離/近距離攻撃（最初は使えない）
   - ESC - メニューを開く
5. サンプルゲームを遊んでみましょう

# 新しいシーンを作り、そこにステージを作る

1. メニューの Kit Tools > Create New Scene... を選ぶと、必要なオブジェクトが設定された新しいシーンが作られるので実行する
2. 足場が何もないので、実行を停止して部品を置いていく
3. メニューの Window > 2D > Tile Palette を選ぶ
4. 以下の要領でタイルを選び、シーンを塗ってみる
   - ![image](https://user-images.githubusercontent.com/4126881/60276769-33a1bf00-9937-11e9-9d32-9ce165a9aadb.png)
5. これは Unity のタイルマップという機能を使っている。この機能を使うと、スプライトのパーツ（タイル）を塗って 2D ゲームのマップを簡単に作ることができる
   - このプロジェクトにおいては、スクリプタブルタイルという高度な機能を使って、自動的に置くタイルを変更している

# 既存の Prefab を置く

1. Project ウィンドウの /Assets/2DGameKit/Prefabs/Environment/ にある Acid, Spikes というプレハブをシーンに配置する
2. シーンを実行して、それらにぶつかって以下を確認する
   - Acid に落ちるとスタート地点に戻る
   - Spikes にぶつかるとダメージを受ける

# 動く床を作る

1. /Assets/2DGameKit/Prefabs/Interactables/MovingPlatform プレハブをシーンに追加する
2. シーンを実行して左右に動くことを確認する
3. 実行を停止し、MovingPlatform オブジェクトの Moving Platform コンポーネントの設定を変える
4. Looping を BACK_FORTH から LOOP に変える
5. Add Node ボタンをクリックして経路を追加し、シーンビューで経路を動かす
   - ![image](https://user-images.githubusercontent.com/4126881/60283700-c72dbc80-9944-11e9-9556-82164f7253c1.png)
   - ![image](https://user-images.githubusercontent.com/4126881/60283862-2390dc00-9945-11e9-8b8c-5d5046e8eb48.gif)
6. 実行して、作った経路を動く床が巡回することを確認する

# テレポートするギミックを作る

1. /Assets/2DGameKit/Prefabs/SceneControl にある TransitionStart プレハブを **２つ** シーンに追加する
2. 片方の TransitionStart オブジェクト - Transition Point コンポーネントの設定を次のように変える
   - Transitioning Game Object に、Hierarhy から Ellen（プレイヤー）をアサインする
   - Transition Type を Same Scene に変える
   - Destination Transform にもう一つの TransitionStart オブジェクトをアサインする
     - ![image](https://user-images.githubusercontent.com/4126881/60285008-f134ae00-9947-11e9-9a9e-54ccc88bab2d.png)
3. 同じプレハブで、Transition Type を Different Zone にすることで、別のシーン (Zone) にワープさせることができる
   - 別のシーンにワープする時は、Build Settings の Scenes In Build にそのシーンを追加しておくこと

# スイッチ (PressurePad) を踏んだらドアが開く

何かをすることで（イベントを起こすことで）ドアが開く、というギミックを作ることができる。

1. 次の２つのプレハブをシーンに配置する
   - /Assets/2DGamekit/Prefabs/Interactable/Door
   - /Assets/2DGamekit/Prefabs/Interactable/PressurePad
2. PressurePad と Door を以下のように関連付ける
   - ![image](https://user-images.githubusercontent.com/4126881/60671897-1cbb1980-9eaf-11e9-9ee4-12d4db8af27d.png)
3. シーンを実行して「スイッチを踏んだらドアが開く」ことを確認する

## 参照

- [イベントで扉を開く](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/opening-door-events?playlist=50641)
- [Pressure Pad（感圧パッド）](https://unity3d.com/jp/learn/tutorials/projects/2d-game-kit/pressure-pad)

## ポイント

1. ドアを開けるのに、Animator.Play と State を指定していることに着目する

   - つまり、対象オブジェクトの Animator Controller を確認すると、ドアを閉じる State があり、それを指定すればドアを閉じることができる

2. PressurePad の以下の設定で、上に載っているものの数や重さでスイッチを入れることができる

   - Activation Type: Item Count/Item Mass - 上に載っているアイテムの数でスイッチが入るのか、重さで入るのか
   - Required Count/Mass - スイッチを入れるために必要なアイテムの数/重さ

3. トリガーとして /Assets/2DGamekit/Prefabs/Interactable/SingleUseSwitch, ReusableSwitch プレハブを以下のように設定して使うこともできる

   - ![image](https://user-images.githubusercontent.com/4126881/60672281-eb8f1900-9eaf-11e9-98a7-c1c5b84d2666.png)

# 参考

- [2D Game Kit チュートリアル（日本語）](https://unity3d.com/jp/learn/tutorials/s/2d-game-kit)
- [Video: 2D Game Kit Walkthrough（日本語字幕付き動画）](https://learn.unity.com/tutorial/video-2d-game-kit-walkthrough?projectId=5c51481eedbc2a00206944f0#)
- [2D Game Kit はじめの一歩：ジャンプゲームを作ってみよう](https://am1.jp/tutorials/unity/jump-game/)
- [Unity 2D Game Kitの基本的な使い方](https://qiita.com/squall22446688/items/caec9d2d7d72ae6522ef)
- [2D Game Kitで2Dの勉強](http://bibinbaleo.hatenablog.com/entry/2018/02/20/195454)
- [2D Game Kitでキャラクターの絵を差し替える際のポイント](http://tsubakit1.hateblo.jp/entry/2018/04/14/233426)