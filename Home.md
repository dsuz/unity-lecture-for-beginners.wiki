# はじめに～自己紹介

1. 名前
1. 現状
1. Unity で何をするか
1. これまで Unity を触ったことがあるか

# まずは起動し、何か作ってみる

1. プロジェクトを作る（テンプレートは 2D を選ぶ）
2. シーン名が Untitled であることを確認する
   - ![](https://user-images.githubusercontent.com/4126881/73124116-c80df600-3fda-11ea-95dc-5907e3e786bd.png)
3. シーンを GameScene という名前で保存する
   - どこに保存したか覚えておくこと

## Standard Assets をインポートする

- （Unity 2018 以降の場合）[Asset Store](https://www.assetstore.unity3d.com/) から Standard Assets を検索し、ダウンロード・インポートする
- （Unity 2017 の場合）Assets メニュー > Import Package > 2D を選び、インポートする

## シーンにオブジェクトを配置する

1. /Assets/Standard Assets/2D/Prefabs 以下の次のプレハブをシーンに適当に配置する

   - ![](https://user-images.githubusercontent.com/4126881/73124212-1d96d280-3fdc-11ea-844e-76e0b231b8c7.png)
     - CharacterRobotBoy（一つだけ配置する）
     - CratePink（複数配置してよい）
     - Platform??x01（複数配置してよい）
     - PlatformRamp（複数配置してよい）

  2. 実行して、キャラクターをカーソルキー＋スペースキーで動かしてみる

3. 一度実行を停止して、Main Camera オブジェクトに Camera 2D Follow を追加し、Target に CharacterRobotBoy をアサインする

   - ![](https://user-images.githubusercontent.com/4126881/73124269-cc3b1300-3fdc-11ea-8a6a-ae20b105b694.png)![](https://user-images.githubusercontent.com/4126881/73124287-12907200-3fdd-11ea-873d-4971f1d9ba53.png)

     

   - ![](https://user-images.githubusercontent.com/4126881/73124327-892d6f80-3fdd-11ea-898b-269ce3906b14.png)![](https://user-images.githubusercontent.com/4126881/73124343-b2e69680-3fdd-11ea-92e9-97ed990480bd.png)

4. シーンを実行し、動作を確認する

参考

1. [シーンビューの操作](https://docs.unity3d.com/jp/current/Manual/SceneViewNavigation.html)
1. [ゲームオブジェクトの配置](https://docs.unity3d.com/ja/2018.1/Manual/PositioningGameObjects.html)
1. [横スクロール2Dアクションゲームを作るのに便利そうなPlatformerCharacter2Dの使い方](http://tsubakit1.hateblo.jp/entry/2014/10/11/233000)（やや難しい）
1. [【Unity】2Dカメラを制御する奴を試作した日記](http://tsubakit1.hateblo.jp/entry/2015/09/28/044952)（やや難しい）

# 各ウインドウについて知る

以下のウインドウは特に重要です。

1. Scene
1. Hierarchy
1. Game
1. Inspector
1. Project
1. Console

参考

1. [主なウィンドウ](https://docs.unity3d.com/ja/current/Manual/UsingTheEditor.html)
1. [その他のウィンドウ](https://docs.unity3d.com/ja/current/Manual/OtherViews.html)

# エディターウインドウをレイアウトする

各ウインドウを閉じたり、呼び出したり、レイアウトを変えてみましょう。

参考

- [ワークスペースのカスタマイズ](https://docs.unity3d.com/ja/2018.1/Manual/CustomizingYourWorkspace.html)

# Asset Store を使う

1. [Unity Asset Store](https://www.assetstore.unity3d.com/) をブラウザで開き、sprite pack で検索する
1. フィルタを使って無料のものだけを表示する
1. UNITY TECHNOLOGIES の 2D Sprite Pack を探し、画面に従ってダウンロード・プロジェクトにインポートする

# ブロック崩しを作る

最低限のゲームを作ってみましょう。

- File メニュー > New Scene を選んで新しいシーンを作り、Breakout として保存する
- 壁で囲む
  - /Assets/Standard Assets/2D/Prefabs/Platform36x01 を上と左右の壁を作るように配置し、UpperWall, LeftWall, RightWall と名付ける
  - ![](https://user-images.githubusercontent.com/4126881/73124442-f988c080-3fde-11ea-9ba0-f02153ebe446.png)
- ボールを作る
  - GameObject メニュー > 2D Object > Sprite を選んで名前を Ball にする
    - ![](https://user-images.githubusercontent.com/4126881/73124464-381e7b00-3fdf-11ea-8acb-66fed2a65c93.png)
  - Ball オブジェクトに以下の設定をする
    - Sprite Renderer コンポーネントの Sprite に BallSprite をアサインする
    - Transform - Scale を (0.7, 0.7, 1) に変更する
      - ![](https://user-images.githubusercontent.com/4126881/73124529-c98ded00-3fdf-11ea-8325-e4c53c60fdf8.png)
  - Add Component をクリックして Rigidbody 2D を追加し、以下の設定をする
    - Gravity Scale: 0
  - Add Component をクリックして Circle Collider 2D を追加し、以下の設定をする
    - Radius: 0.43
  - Assets メニュー > Create > C# Script を選んでスクリプトアセットを作り、名前を BallController に変える
    - ![](https://user-images.githubusercontent.com/4126881/73124538-f5a96e00-3fdf-11ea-926e-d84f51537c66.png)
    - BallController が /Assets/ の直下にない場合は、ドラッグ＆ドロップして  /Assets/ 直下に移動する
    - BallController をダブルクリックして Visual Studio を開き、[BallController](https://github.com/dsuz/unity-lecture-for-beginners/blob/a3f2baa45223dba8086f4afc10b4b13cba856e78/Assets/BallController.cs) の内容をコピペする
    - Add Component をクリックして BallController を追加する
  - Assets メニュー > Create > Physics Material 2D を選んで新たなアセットを作り、以下のように設定する
    - 場所: /Assets/ の直下
    - 名前: Solid
    - Friction: 0
    - Bounciness: 1
  - Ball オブジェクトの Rididbody 2D コンポーネント内にある Material に Solid をアサインする
- ここまでで一度実行し、ボールが動いて跳ね返ることを確認する
- パドルを作る
  - /Assets/Standard Assets/2D/Prefabs/Platform04x01 を画面に配置し、名前を Paddle に変える
  - ![](https://user-images.githubusercontent.com/4126881/73124590-6a7ca800-3fe0-11ea-9249-2966f4a6d48d.png)
  - Hierarchy で Paddle を展開し、２つある Slider を２つとも削除する
  - ![]()
  - Paddle オブジェクトに Rigidbocy 2D コンポーネントを追加し、次のように設定する
    - Gravity Scale: 0
    - Constraints: Freeze Position：Y, Freeze Rotation にチェックを入れる
  - Assets メニュー > Create > C# Script を選んでスクリプトアセットを作り、名前を PaddleController に変える
  - PaddleController をダブルクリックして Visual Studio を開き、[PaddleController](https://github.com/dsuz/unity-lecture-for-beginners/blob/a3f2baa45223dba8086f4afc10b4b13cba856e78/Assets/PaddleController.cs) の内容をコピペする
  - Paddle オブジェクトに PaddleController コンポーネントを追加する
- ここまでで一度実行し、パドルが動くことを確認する
- ブロックを作る
  - /Assets/Standard Assets/2D/Prefabs/Platform04x01 を画面に配置する
  - Platform04x01 の子オブジェクト Collider と PrototypeWhite04x01 を外に出し、PrototypeWhite04x01 を Collider の子オブジェクトにする
  - ![](https://user-images.githubusercontent.com/4126881/73124703-a9f7c400-3fe1-11ea-8a59-1511e17b7d12.png) ![](https://user-images.githubusercontent.com/4126881/73124679-51282b80-3fe1-11ea-95e1-478a90d53834.png)
  - Platform04x01 オブジェクトを削除し、Collider オブジェクトの名前を Block にする
  - ![](https://user-images.githubusercontent.com/4126881/73124680-52595880-3fe1-11ea-95d2-1cb1d70f61aa.png)
  - Assets メニュー > Create > C# Script を選んでスクリプトアセットを作り、名前を BlockController に変える
  - BlockController をダブルクリックして Visual Studio を開き、[BlockController](https://github.com/dsuz/unity-lecture-for-beginners/blob/f4a96268a5ac473fc5564a6cfd64d03b93c37f2f/Assets/BlockController.cs) の内容をコピペする
  - Block オブジェクトに BlockController コンポーネントを追加する
- ここまでで一度実行し、ブロックにボールが当たると消えることを確認する
- ブロックを並べる
  - Block オブジェクトを複製して適当に並べる
- 実行してブロック崩しができることを確認する

# 既存のプロジェクトを開く

1. github（のリポジトリ）からプロジェクトの zip をダウンロードする
1. zip ファイルを展開する
1. 展開したプロジェクトを Unity で開く

参考

- [既存のプロジェクトを開く](https://docs.unity3d.com/jp/current/Manual/GettingStartedOpeningProjects.html)

# 重要・便利な操作など

1. 検索窓 (Hierarchy, Project)
1. ファイルリストのスライダー (Project, オブジェクト ピッカー)
1. ラベルのドラッグ (Inspector)
1. Inspector の歯車アイコン（[コンポーネントのコンテキストメニューコマンド](https://docs.unity3d.com/ja/current/Manual/UsingComponents.html)）
1. [ウインドウのロック (Inspector, etc.)](https://docs.unity3d.com/ja/current/Manual/InspectorOptions.html)
1. 更新されて保存されていないものには名前の右に * がつく (Scene, Visual Studio)

# 重要な用語

1. アセット
1. オブジェクト
1. コンポーネント
1. プレハブ

# おわりに～今後の学習について

1. 書籍
1. 図書館を使おう
1. イベント
  1. [TECHPLAY](https://techplay.jp/)
1. サイト
  1. [はじめての Unity](https://unity3d.com/jp/learn/tutorials/projects/hajiuni/creating-a-project?playlist=45986)
  1. [Unity チュートリアル 2D シューティング](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki)
  1. [teratail](https://teratail.com/)