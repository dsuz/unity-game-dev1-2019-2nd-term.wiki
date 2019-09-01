# プロジェクトが失われてしまった人は

新しく空の Unity プロジェクト (2D) を作り、[5th_week_completed.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/5th_week_completed.unitypackage) をインポートすることで先週の授業終了時の状態になる。

# 今回のテーマ

1. キャラクターを追いかけるカメラを作る (Cinemachine)
2. enum と switch 文を使う

# 準備

1. [7th_week_assets.unitypackage](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/raw/master/UnityPackages/7th_week_assets.unitypackage) をダウンロードしてプロジェクトにインポートする
   - 以下のスクリプトが更新されています
     - GameManager
     - PlayerController

# キャラクターを追いかけるカメラを作る 

Cinemachine を使ってカメラがキャラクターを追跡するようにする。

## Cinemachine のセットアップ

1. メニューの Window > Package Manager を選んで Package Manager を起動する
2. 以下のようにして、Cinemachine パッケージをプロジェクトに追加する
   - ![](https://user-images.githubusercontent.com/4126881/64075200-3c748f80-ccf0-11e9-80a3-ea89173ed5de.png)
3. Cinemachine がプロジェクトに追加されたら、メニューに Cinemachine という項目が増えていることを確認する

## 仮想カメラを作る

Cinemachine では「仮想カメラ」(Virtual Camera) を使って動きのあるカメラを実装することができる。

1. メニューの Cinemachine > Create 2D Camera を選んで、以下のように Hierarchy が変わることを確認する
   - ![](https://user-images.githubusercontent.com/4126881/64075346-1bad3980-ccf2-11e9-89dc-82cc7f41b4a4.png)
   - Cinemachine を選んだ時に他にどのような項目があるのかは目を通しておくこと
2. 以下のようにして、仮想カメラにプレイヤーを追いかけさせるように設定する
   1. シーンを実行してすぐ一時停止する
   2. 無敵モード (god mode) に設定する
   3. CM vcam1 オブジェクトの Cinemachine Virtual Camera - Follow にプレイヤーのオブジェクトを指定する
      - ![](https://user-images.githubusercontent.com/4126881/64075453-8ad75d80-ccf3-11e9-9010-121b29e18513.png)
   4. シーンの実行の一時停止を解除し、カメラがプレイヤーを追いかけることを確認する
   5. もし、敵やプレイヤーが表示されない場合は、VCam の Z 座標を調整してカメラの撮影範囲に敵やプレイヤーが入るようにする
3. カメラにプレイヤーを追いかけさせることができたら、以下の設定値を調整して、何を変えたらどう動きが変化するのかを確かめる
   1. Game Window Guides - Game ウィンドウに設定をやりやすくするための補助線が描かれる
   2. Save During Play - 普段は実行中に Inspector の設定を変えると、実行を停止した時に変更はすべて破棄されるが、これにチェックを入れておくと実行中に変えた設定も保存される
   3. Lens - Orthographic Size - カメラの映る範囲が決まる
   4. Lookahead Time - 大きくすると「これから移動する方向」にカメラが先回りする
   5. Lookahead Smoothing / Lookahead Ignore Y - 説明は省略する
   6. X / Y / Z Damping - 大きくすると、カメラが遅れて追いかける
   7. Screen X / Y - 説明は省略する
   8. Dead Zone Width / Height / Depth - 説明は省略する
   9. Center On Activate - 最初（アクティブ化した時）にカメラをセンタリングする
4. 設定値を調整して、いい感じにカメラがプレイヤーを追うように設定する

## 備考

- Package Manager でインストールされる Package と Asset Store でインポートする Asset の違いとは何か
- 代表的な Package
  - TextMesh Pro - 文字を装飾する機能を提供する
  - ProBuilder - 簡易 3D モデリングツール
  - Polybrush - 簡易 3D モデリングツール
  - Post Processing - 画面にエフェクトをかける
  - In App Purchase - アプリ内課金の機能を提供する
  - 各種 VR/AR/MR デバイスで動かすための機能

# コードを修正して、カメラがプレイヤーを自動的に追うようにする

現状ではカメラにプレイヤーを追わせるために、毎回 VCam に Follow を設定しなくてはならないが、以下のコード (PlayerController) を修正することで「プレイヤーが画面に登場した時に、プレイヤーを VCam の Follow 対象に設定させる」ようになる。

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
// using Cinemachine;  // Cinemachine を使うため  ← ここをコメントインする

/// <summary>
/// シューティングゲームの自機を操作するためのコンポーネント
/// </summary>
[RequireComponent(typeof(Rigidbody2D))]
public class PlayerController : MonoBehaviour
{
	// （中略）

    void Start()
    {
        m_rb2d = GetComponent<Rigidbody2D>();
        m_audio = GetComponent<AudioSource>();

        // Virtual Camera がプレイヤーを見るように設定する
        /*
        CinemachineVirtualCamera vCam = GameObject.FindObjectOfType<CinemachineVirtualCamera>();
        if (vCam)
        {
            vCam.Follow = transform;
        }
        */
        // ↑ここの範囲コメントをコメントインする
    }
```

# カメラの動きを制限する

Cinemachine を使ってカメラがプレイヤーを追う機能を作ったが、現状では「映ってはいけないところ（背景のない部分）が映ってしまう」ことが問題である。これは Camera の Background の色を調整することなどである程度避けられるが、「カメラの動きを制限する」ことで問題を避ける手法は必ず知っておく必要がある。

カメラの動きを制限するには、Composite Collider を使ってカメラの移動範囲を設定しなければならない。

1. Empty な GameObject を使って原点に配置し、CameraEdge と名前を付ける
2. CameraEdge に Composite Collider 2D と Box Collider 2D コンポーネントを追加し、以下のように設定する
   - ![](https://user-images.githubusercontent.com/4126881/64077344-b1ed5980-cd0a-11e9-9c8c-06cdc0c4f32b.png)
3. Camera という名前の Layer を新しく追加して、以下のように「どのレイヤーとも衝突しない」ように設定する
   - ![](https://user-images.githubusercontent.com/4126881/64077378-07296b00-cd0b-11e9-8226-9a834460cf37.png)
   - これをやらないと、プレイヤーと衝突判定が発生してしまう
4. VCam の Cinemachine Virtual Camera の設定 Add Extension から以下のように CinemachineConfiner を選んで拡張機能を追加する
   - ![](https://user-images.githubusercontent.com/4126881/64077398-52437e00-cd0b-11e9-8736-af9bc607946c.png)
5. Cinemachine Confiner の Bounding Shape 2D に以下のように CameraEdge をアサインする
   - ![](https://user-images.githubusercontent.com/4126881/64077482-e1509600-cd0b-11e9-96b2-bdfd5f436c2a.png)
6. シーンを実行して、CameraEdge で設定した範囲しかカメラが動かないことを確認する

## 参考

- [Cinemachine を 2D で使用する ― ヒントとテクニック](https://blogs.unity3d.com/jp/2018/07/17/cinemachine-for-2d-tips-and-tricks/)

#  switch ステートメントと enum (C#)

[GameManager.cs](https://github.com/dsuz/unity-game-dev1-2019-2nd-term/blob/5e82e47a8ac88c24180d533216a97e9ad5e66b3a/Assets/Scripts/GameManager.cs) を確認し、switch 文と enum が使われていることを確認する。

## enum

詳しくは C# の教科書を参照すること。

- [enum キーワード（Microsoft 公式）](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/keywords/enum)
- [列挙型 (Microsoft 公式)](https://docs.microsoft.com/ja-jp/dotnet/csharp/programming-guide/enumeration-types)

## switch

詳しくは C# の教科書を参照すること。

- [switch ステートメント (Microsoft 公式)](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/keywords/switch)