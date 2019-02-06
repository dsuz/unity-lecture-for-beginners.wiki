# はじめに～自己紹介

- 名前
- 現状
- Unity を学ぶことで目指していること
- これまで Unity をどれくらい触ってきたか

# まずは起動し、何か作ってみる

- プロジェクトを作る
- シーン名が Untitled であることを確認する
- シーンを GameScene という名前で保存する

## Standard Assets をインポートする

- Assets メニュー > Import Package > 2D を選び、インポートする

## シーンにオブジェクトを配置する

- /Assets/Standard Assets/2D/Prefabs 以下の次のプレハブをシーンに適当に配置する
  - CharacterRobotBoy（一つだけ配置する）
  - CratePink（複数配置してよい）
  - Platform??x01（複数配置してよい）
  - PlatformRamp（複数配置してよい）
- Main Camera オブジェクトに Camera 2D Follow を追加し、Target に CharacterRobotBoy をアサインする
- シーンを実行し、動作を確認する

参考

- [シーンビューの操作](https://docs.unity3d.com/jp/current/Manual/SceneViewNavigation.html)（ここではハンドツールの使い方が特に重要）
- [横スクロール2Dアクションゲームを作るのに便利そうなPlatformerCharacter2Dの使い方](http://tsubakit1.hateblo.jp/entry/2014/10/11/233000)（やや難しい）
- [【Unity】2Dカメラを制御する奴を試作した日記](http://tsubakit1.hateblo.jp/entry/2015/09/28/044952)（やや難しい）

# 各ウインドウについて知る

以下のウインドウは特に重要です。

- Scene
- Hierarchy
- Game
- Inspector
- Project
- Console

参考

- [主なウィンドウ](https://docs.unity3d.com/ja/current/Manual/UsingTheEditor.html)
- [その他のウィンドウ](https://docs.unity3d.com/ja/current/Manual/OtherViews.html)

# エディターウインドウをレイアウトする

各ウインドウを閉じたり、呼び出したり、レイアウトを変えてみましょう。

参考

- [ワークスペースのカスタマイズ](https://docs.unity3d.com/ja/2018.1/Manual/CustomizingYourWorkspace.html)

# Asset Store を使う

- [Unity Asset Store](https://www.assetstore.unity3d.com/) をブラウザで開き、sprite pack で検索する
- フィルタを使って無料のものだけを表示する
- UNITY TECHNOLOGIES の 2D Sprite Pack を探し、画面に従ってダウンロード・プロジェクトにインポートする

# ブロック崩しを作る

最低限のゲームを作ってみましょう。

- File メニュー > New Scene を選んで新しいシーンを作り、Breakout として保存する
- 壁で囲む
  - /Assets/Standard Assets/2D/Prefabs/Platform36x01 を上と左右の壁を作るように配置し、UpperWall, LeftWall, RightWall と名付ける
- ボールを作る
  - GameObject メニュー > 2D Object > Sprite を選んで名前を Ball にする
  - Ball オブジェクトに以下の設定をする
  - Sprite Renderer コンポーネントの Sprite に BallSprite をアサインする
  - Transform - Scale を (0.7, 0.7, 1) に変更する
  - Add Component をクリックして Rigidbody 2D を追加し、以下の設定をする
    - Gravity Scale: 0
  - Add Component をクリックして Circle Collider 2D を追加し、以下の設定をする
    - Radius: 0.43
  - Assets メニュー > Create > C# Script を選んでファイルを作り、名前を BallController に変える
    - BallController が /Assets/ の直下にない場合は、ドラッグ＆ドロップして  /Assets/ 直下に移動する
    - BallController をダブルクリックして Visual Studio を開き、[BallController](https://github.com/dsuz/unity-lecture-for-beginners/blob/283453c09465abc5699026fbe80a5f4d10ba4c52/Assets/BallController.cs) の内容をコピペする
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
  - Hierarchy で Paddle を展開し、２つある Slider を２つとも削除する
  - Paddle オブジェクトに Rigidbocy 2D コンポーネントを追加し、次のように設定する
    - Gravity Scale: 0
    - Constraints: Freeze Position：Y, Freeze Rotation にチェックを入れる
  - Assets メニュー > Create > C# Script を選んでファイルを作り、名前を PaddleController に変える
  - PaddleController をダブルクリックして Visual Studio を開き、[PaddleController](https://github.com/dsuz/unity-lecture-for-beginners/blob/f4a96268a5ac473fc5564a6cfd64d03b93c37f2f/Assets/PaddleController.cs) の内容をコピペする
  - Paddle オブジェクトに PaddleController コンポーネントを追加する
- ここまでで一度実行し、パドルが動くことを確認する
- ブロックを作る
  - /Assets/Standard Assets/2D/Prefabs/Platform04x01 を画面に配置する
  - Platform04x01 の子オブジェクト Collider と PrototypeWhite04x01 を外に出し、PrototypeWhite04x01 を Collider の子オブジェクトにする
  - Platform04x01 オブジェクトを削除し、Collider オブジェクトの名前を Block にする
  - Assets メニュー > Create > C# Script を選んでファイルを作り、名前を BlockController に変える
  - BlockController をダブルクリックして Visual Studio を開き、[BlockController](https://github.com/dsuz/unity-lecture-for-beginners/blob/f4a96268a5ac473fc5564a6cfd64d03b93c37f2f/Assets/BlockController.cs) の内容をコピペする
  - Block オブジェクトに BlockController コンポーネントを追加する
- ここまでで一度実行し、ブロックにボールが当たると消えることを確認する
- ブロックを並べる
  - Block オブジェクトを複製して適当に並べる
- 実行してブロック崩しができることを確認する

# 既存のプロジェクトを開く

- github（のリポジトリ）からプロジェクトの zip をダウンロードする
- zip ファイルを展開する
- 展開したプロジェクトを Unity で開く

参考

- [既存のプロジェクトを開く](https://docs.unity3d.com/jp/current/Manual/GettingStartedOpeningProjects.html)

# 重要・便利な操作など

- 検索窓 (Hierarchy, Project)
- ファイルリストのスライダー (Project, オブジェクト ピッカー)
- ラベルのドラッグ (Inspector)
- Inspector の歯車アイコン（[コンポーネントのコンテキストメニューコマンド](https://docs.unity3d.com/ja/current/Manual/UsingComponents.html)）
- [ウインドウのロック (Inspector, etc.)](https://docs.unity3d.com/ja/current/Manual/InspectorOptions.html)
- 更新されて保存されていないものには名前の右に * がつく (Scene, Visual Studio)

# 重要な用語

- アセット
- オブジェクト
- コンポーネント
- プレハブ

# おわりに～今後の学習について

- 書籍
- 図書館を使おう
- イベント
  - [TECHPLAY](https://techplay.jp/)
- サイト
  - [はじめての Unity](https://unity3d.com/jp/learn/tutorials/projects/hajiuni/creating-a-project?playlist=45986)
  - [Unity チュートリアル 2D シューティング](https://github.com/unity3d-jp-tutorials/2d-shooting-game/wiki)
  - [teratail](https://teratail.com/)
