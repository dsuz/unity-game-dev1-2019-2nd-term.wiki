# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[4th_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/4th_week_completed.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 先週の課題の回答について

[4th_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/4th_week_completed.unitypackage) をインポートしてください。こちらに課題の回答が含まれています。今週はこの続きから始まるので、皆さんインポートしてください。自分の回答を保存しておきたい人は、プロジェクトごとバックアップコピーを取り、パッケージをインポートしてください。もしくは新しい空の Unity プロジェクトを作ってパッケージをインポートしてください。

# 今回のテーマ

1. 爆発エフェクトを作る
2. 自機が画面外に出ないように Layer を使って制御する

# 準備

1. [5th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/5th_week_assets.unitypackage) をダウンロードしてプロジェクトにインポートする
   - 以下のスクリプトが更新されています
     1. [EnemyController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/8abc2d72c3f26edc33c362582a6a0c03adbfa916#diff-da69acbd0e8325cceb0cb23720e19fdd)
     2. [PlayerController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/8abc2d72c3f26edc33c362582a6a0c03adbfa916#diff-f41a9748fc7daee482568757de62c61a)
   - 以下のスクリプトが追加されています
     - [ExplosionEffectController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/8abc2d72c3f26edc33c362582a6a0c03adbfa916#diff-6a6361faec98308eda104319f5ab2b87)
     - [DestroyerController.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/commit/26d53560803c1ae442ca1584e023f2ecf394ecdf#diff-1e32e987db33a2c25ebfa249de135200)

# 爆発エフェクトを作る

1. /Assets/Sprites/RetroExplosion の下にある Explosion_0~10 をまとめて選択し、Scene ウィンドウにドラッグ＆ドロップする
   - ![image](https://user-images.githubusercontent.com/4126881/61709330-e96efa80-ad89-11e9-9522-38e1f0ed5a4e.gif)
   - Animation が作られるので、Explosion と名付ける
   - Animator Controller (Explosion_0) が作られるので、Explosion に名前を変える
   - Project ウィンドウで Animation と Animator Controller を /Assets/Animation/ に移動する
2. Hierarchy 上の Explosion_0 オブジェクトに AudioSource コンポーネントを追加し、以下のように設定する
   - AudioClip に Explosion1 をアサインする
   - Play On Awake にチェックを入れる
   - Loop はチェックしない
3. Hierarchy 上の Explosion_0 オブジェクトに ExplosionEffectController を追加する
4. シーンを再生し、爆発音が鳴り、アニメーションが再生され、オブジェクトが消えることを確認する
5. Explosion_0 オブジェクトをプレハブ化し、ExplosionEffectPrefab と名前を付ける
6. シーンを再生し、ExplosionEffectPrefab をシーン上に置くと、爆発エフェクトが動作することを確認する
   - シーン上の ExplosionEffectPrefab は削除しておくこと

## 説明

ExplosionEffectController コンポーネントでは、指定した秒数が経過したらオブジェクトを破棄するように作られている。

# 爆発エフェクトを自機や敵に設定する

1. PlayerPrefab の PlayerController コンポーネント、各敵の EnemyController コンポーネントに Explosion Effect という設定があるので、そこに Project ウィンドウから ExplosionEffectPrefab アセットをアサインする
   - ![image](https://user-images.githubusercontent.com/4126881/61711141-508eae00-ad8e-11e9-8641-0e2aa2ca5985.png)
2. シーンを再生し、敵を倒したら（自機がやられたら）爆発エフェクトが生成されることを確認する

## 説明

PlayerController, EnemyController に「自分自身のオブジェクトを破棄する前に爆発エフェクトを生成する」という変更を加えている。

# プレイヤーが画面外に出ないようにする

Unity には Layer とレイヤーベースの衝突検出という機能がある。これを使うと、「レイヤー A に所属するオブジェクトとレイヤー B に所属するオブジェクトは衝突しない（あるいは衝突する）という設定を作ることができる。

今回は、自機のみと衝突する Screen Edge というレイヤーを作り、そのレイヤーにスクリーンの端となるコライダーを作る。

1. メニューから Edit > Project Settings (> Tags ＆ Layers) を選び、Player と Screen Edge というレイヤーを追加する
   - ![image](https://user-images.githubusercontent.com/4126881/61714343-8edb9b80-ad95-11e9-99d6-0788a0d089cc.png)
2. メニューから Edit > Project Settings (> Physics 2D) を選び、Screen Edge レイヤーは Player レイヤーのみと衝突するように設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61714526-06112f80-ad96-11e9-8278-35d4664d0df3.png)
3. 画面の端に見えないコライダーを設定し、それぞれを Screen Edge レイヤーに設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61714856-ce56b780-ad96-11e9-80d9-44efa1b10ed6.png)
   - 敵や弾を消すための Destroyer より内側に配置すること
4. 自機のプレハブに ScreenEdge との当たり判定を行うコライダーを設定する
   - ![image](https://user-images.githubusercontent.com/4126881/61715232-9f8d1100-ad97-11e9-9bf9-34f61f6a6990.png)
5. シーンを実行し、プレイヤーが Screen Edge に衝突し、画面外に出ていかないことを確認する

## 説明

一つのオブジェクトは一つのレイヤーにしか所属できない。そのため、レイヤーの設計は慎重に行う必要がある。

自分の弾を消すための仕組みはタグで衝突したオブジェクトを判定していたが、その代わりにレイヤーを使うこともできる。

このような仕組みの場合、画面サイズを固定する必要がある。Game ウィンドウの設定が Free Aspect の場合は適宜変更する必要がある。また、Game ウィンドウのサイズとビルド後のウィンドウサイズは無関係であることに注意すること。



## 参考

- [Unity マニュアル - レイヤー](https://docs.unity3d.com/ja/current/Manual/Layers.html)
- [Unity マニュアル - レイヤーベースの衝突検出](https://docs.unity3d.com/ja/current/Manual/LayerBasedCollision.html)

# 訂正: 画面外に出たオブジェクトを破棄する

以前の授業で Object Destroyer コンポーネントを使って「画面外に出たオブジェクトを破棄する」機能を作ったが、その機能では「上の方に消えていったオブジェクト」を破棄できないため修正する。

1. 画面を覆うようにトリガーを設定し、Destroyer Controller コンポーネントを追加する
   - ![image](https://user-images.githubusercontent.com/4126881/61720259-65287180-ada1-11e9-8409-53b92d890ca0.png)
2. 以前に作った Object Destroyer コンポーネントを追加したオブジェクトは削除する
3. シーンを実行し、画面外に出たオブジェクトが破棄されることを確認する

## 説明

 Object Destroyer コンポーネントでは、OnTriggerExit2D でトリガーから出ていったオブジェクトをすべて破棄している。

# 課題

## 課題 1

テストプレイ用に無敵モード (God Mode) を実装せよ。

### ヒント

以下のように、PlayerController に無敵モードかどうかを判定するためのメンバ変数を追加する。

```c#
public class PlayerController : MonoBehaviour
{
    /// <summary>プレイヤーの移動速度</summary>
    [SerializeField] float m_moveSpeed = 5f;
    /// <summary>弾のプレハブ</summary>
    [SerializeField] GameObject m_bulletPrefab;
    /// <summary>弾の発射位置</summary>
    [SerializeField] Transform m_muzzle;
    /// <summary>一画面の最大段数（非連射時）</summary>
    [SerializeField] int m_bulletLimit = 3;
    /// <summary>爆発エフェクト</summary>
    [SerializeField] GameObject m_explosionEffect;
    AudioSource m_audio;
    Rigidbody2D m_rb2d;
    /// <summary>無敵モード</summary>
    [SerializeField] bool m_godMode;    // ← このメンバ変数を追加する
```

無敵モードが有効である時は、敵に当たってもやられる処理が実行されないように処理を変更すればよい。

## 課題 2

キャラクターのスプライトやアニメーションの差し替えを練習しましょう。素材は好きなものを使ってよいのですが、以下にいくつか挙げておきます。

- [Basic Pixel Art for Retro 2D Shooter](https://assetstore.unity.com/packages/2d/characters/basic-pixel-art-for-retro-2d-shooter-38653)
- [Spaceship - OpenGameArt.org]([https://opengameart.org/art-search-advanced?keys=&title=&field_art_tags_tid_op=or&field_art_tags_tid=spaceship&name=&field_art_type_tid%5B%5D=9&sort_by=score&sort_order=DESC&items_per_page=24&Collection=](https://opengameart.org/art-search-advanced?keys=&title=&field_art_tags_tid_op=or&field_art_tags_tid=spaceship&name=&field_art_type_tid[]=9&sort_by=score&sort_order=DESC&items_per_page=24&Collection=))
- [Explosion - OpenGameArt.org]([https://opengameart.org/art-search-advanced?keys=&title=&field_art_tags_tid_op=or&field_art_tags_tid=explosion&name=&field_art_type_tid%5B%5D=9&sort_by=score&sort_order=DESC&items_per_page=24&Collection=](https://opengameart.org/art-search-advanced?keys=&title=&field_art_tags_tid_op=or&field_art_tags_tid=explosion&name=&field_art_type_tid[]=9&sort_by=score&sort_order=DESC&items_per_page=24&Collection=))