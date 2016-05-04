
![Logo](https://github.com/istellartech/OpenTsiolkovsky/wiki/img/OpenTsiolkovsky_Logo_small.png)

OpenTsiolkovskyはオープンソースの特定の用途にカスタマイズされたロケットフライトシミュレータです。ロケットの軌道を計算することができます。

主な特徴は以下の通りです。

* 姿勢制御を有した3段ロケットの6自由度フライトシミュレーション
* コマンドラインインターフェイス
* v0.1ではブースタは非対応
* サブオービタルや地球低軌道の軌道計算まで対応
* 可視化や最適化やモンテカルロ法などのPythonスクリプトを付属
* C++のBoostライブラリに依存
* C++で書かれ、クロスプラットフォーム

----

## コンパイル
Windowsの場合は[[こちら|for_windows]]
Mac,Linuxの場合は、ソースコードをダウンロードもしくはクローンしたのち、gccがインストールされている前提で、


    $ cd OpenTsiolkovsky
    $ make

でコンパイルできます。色々エラーはきますがたぶんできます。

    $ cd bin
    $ ./OpenTsiolkovsky

で実行。

## 実行

    $ ./OpenTsiolkovsky input.json

引数にjsonファイルを入れることでそのパラメータでの軌道計算ができます。（引数無しの場合、デフォルトはparams.json）
入力ファイルの中身は[[こちら|input_file]]
（jsonファイルは人間にもコンピューターにも容易に読み込みのできる形式のテキストファイルです）
Windowsの場合は

    $ ./OpenTsiolkovsky.exe input.json



## 結果
OpenTsiolkovskyを実行した後は、結果はoutputフォルダに入ります。
出力ファイルはjsonファイルのnameに記述されている文字列がファイル名の一部になります。
- (name)\_dynamics_xth.csv

## ツール
### 結果のグラフ化

    $ python plot_rocket.py (JSON_FILE)

とPythonスクリプトを使うと可視化されます。グラフのまとめは以下のPDFにまとまります。
- (name)\_input.pdf
- (name)\_output.pdf

### 飛翔履歴をGoogle Earthにプロット

    $ python create_kml.py (JSON_FILE)

とPythonスクリプトを使うと.kmlファイルが作られます。多段ロケットの場合であれば段ごとのファイルになります。Google Earthなどをインストールしていれば.kmlファイルを読み込むことに寄って飛翔履歴が可視化されます。

### 結果の可視化（簡易、カスタマイズ簡単版）

	$ python rocket_dunamics.py

とするとoutputフォルダがの中のcsvファイルを読み取ってグラフ化できます。スクリプトの中身が簡単なのでカスタマイズしやすいです。

### 最適化ルーチン
- 軌道最適化
- 落下位置最適化
- ステージング最適化
- 能力最適化
の最適化が可能ですが、初歩的なサンプルとしてopt_test.pyファイルを作ってあります。

### Monte Carlo analysis
モンテカルロ法により飛翔の分布を算出できます。任意のパラメータをガウス分布による分散として、出力し、Tsiolkovskyに計算させ、出力から求めたいものを求めます。
一様分布列はpythonではnumpy.random.normal(mu,sigma,num)で出力されます。サンプルスクリプトとしてbinフォルダにmonte_carlo.pyファイルを入れてあります。

	$ python monte_carlo.py


----

## Future works
- 多段切り離ししたときの1段目の重量変更処理を入れる
- 多段化の部分にブースター対応→初期重量ではなく減少重量にするなど
- rocketクラスとrocket_dunamicsクラスの整理
- 説明文
- CL,CDを迎角の変数に
- 時間要素から時刻込みの軌道要素出力
- ユリアス時刻の実装
- 時刻機能実装
- KMLファイルに時刻付与し、アニメーションに
- 英語説明
- 例外処理
- 質量ゼロなどの際にエラーを吐かせる
- TVC
- 空力安定モード
- boostライブラリの依存をなくす（odeintはヘッダのみ？）


## 軌道投入に成功したかの判断について
1. 現在時刻でのECI座標系での位置・速度取得
1. ECI位置速度から軌道要素を計算
1. 軌道要素からM=0もしくはν=0のときのECI座標系での位置・速度を計算
1. 近地点での位置速度がわかるので、軌道投入されたかの閾値演算
1. 軌道投入に成功したかの判断

### 軌道投入の閾値について
軌道は必ず円錐曲線になる。その中でも楕円軌道になる。楕円の焦点の一つは地球中心になる。その中で、地表に落下せずに人工衛星になるための条件は下記
- 近地点距離が地球半径以上
