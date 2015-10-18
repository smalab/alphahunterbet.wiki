# アルファ―ハンターベット

## 基本ルール

決められたアルファベットを、決められた順に集める

CATなら、C,A,Tの順に集める

くわしくは、企画書を参照

https://docs.google.com/presentation/d/14zIHak9XGZAN1rwpaUWRmC2LiZ_8m0HEfqSo03Tqeig/edit?usp=sharing

## プロジェクトの整理

### 継続的インテグレーション (CI)  

AlphaHunterBetのbuildブランチのルートディレクトリにあるプロジェクトは、Unity Cloud Buildによって自動ビルドされる。
ビルド結果はoitsmalab@gmail.comにリンクとして送られるので、iPadでリンクを開いて、リンク先のサイトからダウンロードすることで、実機にインストールできる。

### プロジェクトの粗結合化

多くの人が一つのアプリを作るので、ほかの人の作業が完成していなくても、とりあえず動作するよう、お互いのプロジェクトの依存関係を最小限にする。

[詳細説明](https://github.com/smalab/alphahunterbet/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E7%96%8E%E7%B5%90%E5%90%88%E5%8C%96)

### パッケージ構成

* BossRocketPrefabs ボス、ロケット(自機）のプレハブ
* SceneManager　シーン管理用のプレハブ
* Alphabet アルファベットのプレハブ、関連するファイル
* PlayerView  
    自機の表示。Sprite Renderer, Rigidbody 2D, 自機のスプライト表示に関するAnimator（PlayerViewでコントロール）  
    通常の動きのステートはMovePlayerInNormal　
    参照解決はPlayerViewBuilder。IPlayerInputへの参照はIUnifiedでpublicにして定義。Containerに注意。ResultでInterfaceを参照。パッケージではMock（MockIUserInput)をアタッチしている。
* ParticleSystem
  主にプレイヤー側のグラフィカルな効果を集めたもの
* SoundManager
    静的なSoundManagerScriptを作り、SoundPlayerで指定した組み合わせで文字列を指定し、AudioClipを取得する。
    SoundManagerScriptに保存されている参照をつかって、AudioSourceから音を出せる。
* EasyTouchControl
    タッチコントロールのための外部アセット
* PlayerCollision
    Playerの子ライダーに衝突した際、ICollisionObservableからICollisionObserverに通知する。
    
    
    

## 処理系の整理

* [Playerとオブジェクト衝突時の処理](https://github.com/smalab/alphahunterbet/wiki/%E6%95%B5%E3%81%A8%E3%81%AE%E8%A1%9D%E7%AA%81)