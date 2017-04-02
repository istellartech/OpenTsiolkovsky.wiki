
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

使い方のサンプルは[こちら](http://qiita.com/ina111/items/a56ec9221a2ecaa11ae0)を参照。

----

## コンパイル・実行
* Windows実行ファイルをダウンロード
* Windows,Mac OS X,Linuxで自分でコンパイル

の2種類で使えるようになります。

ダウンロードの場合は、64bit版Windowsの方は最新版を[Releases](https://github.com/istellartech/OpenTsiolkovsky/releases)のOpenTsiolkovsky_vXX_win64.zipからダウンロード。解凍すると.exeファイルがあります。コマンドプロンプト(スタートメニューから「cmd.exe」で検索すると出てきます)でOpenTsiolkovsky.exeのあるフォルダに移り、実行できます。

Windowsでコンパイルする場合は[[こちら|for_windows]]

［追記］Windows10上のUbuntu(Bach on Ubuntu on Windows)でコンパイルする場合は[[こちら|for_ubuntu_on_windows]]

Mac OS X,Linuxでコンパイルの場合は、gccとboostがインストールされている前提で、

    $ git clone https://github.com/istellartech/OpenTsiolkovsky.git
    $ cd OpenTsiolkovsky
    $ make

でコンパイルできます。色々エラーはきますがたぶんできます。

    $ cd bin
    $ ./OpenTsiolkovsky

で実行できます。

boostライブラリはMac OS Xは公式ページからダウンロードしてインストール、Ubuntuなどでは下記の通りでインストールされます。

    $ sudo apt-get install libboost-all-dev

## 実行

    $ ./OpenTsiolkovsky input.json

引数にjsonファイルを入れることでそのパラメータでの軌道計算ができます。（引数無しの場合、デフォルトはparams.json）
入力ファイルの中身は[[こちら|input_file]]

（jsonファイルは人間にもコンピューターにも容易に読み込みのできる形式のテキストファイルです）

Windowsの場合は末尾に.exeが付きます。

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

とPythonスクリプトを使うと.kmlファイルが作られます。多段ロケットの場合であれば段ごとのファイルになります。Google Earthなどをインストールしていれば.kmlファイルを読み込むことに寄って飛翔履歴が可視化されます。ライブラリにsimplekmlというものを使っています。スクリプトの中身では事前にOpenTsiolkovskyによって出力されたCSVファイルを読み込んでいますので、出力結果が正常に出力されているか確認して下さい。

    $ pip install simplekml

として、インストールしておいて下さい。Windows以外の人はsudoでの実行が必要かもしれません。

### 結果の可視化（簡易、カスタマイズ簡単版）

	$ python rocket_dunamics.py (CSV_FILE)

とするとoutputフォルダがの中のcsvファイルを読み取ってグラフ化できます。スクリプトの中身が簡単なのでカスタマイズしやすいです。

### 最適化ルーチン
- 軌道最適化
- 落下位置最適化
- ステージング最適化
- 能力最適化

のシューティング法による最適化が可能です。初歩的なサンプルとしてopt_test.pyファイルを作ってあります。

### Monte Carlo analysis
モンテカルロ法により落下分布を算出できます。任意のパラメータをガウス分布による分散として、出力し、Tsiolkovskyに計算させ、出力から求めたいものを求めます。

一様分布列はpythonではnumpy.random.normal(mu,sigma,num)で出力されます。

サンプルスクリプトとしてbinフォルダにmonte_carlo.pyファイルを入れてあります。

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
- boostライブラリの依存をなくす（odeintはヘッダのみ？）
