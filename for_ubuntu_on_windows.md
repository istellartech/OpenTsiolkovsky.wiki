# OpenTsiolkovskiy for Ubuntu on Windows

## Bashを使えるように
2016年8月からWindows10上でUbuntuが動作するようになっている。
ここではBash on Ubuntu on Windows上でOpenTsiolkovskyをコンパイルし動作させる方法を記述します。
BashをWindowsから使えるようにするためのは他で調べてください。

## インストールと実行
Windows10上でBash on Ubuntu on Windowsを起動し、

    $ sudo apt-get install git
    $ sudo apt-get install gcc
    $ sudo apt-get install g++
    $ sudo apt-get install libboost-all-dev
    $ sudo apt-get install make

また、ソースコードをCloneして、コンパイルします。

    $ git clone https://github.com/istellartech/OpenTsiolkovsky.git
    $ cd OpenTsiolkovsky
    $ make

でコンパイルできます。色々エラーはきますがたぶんできます。

    $ cd bin
    $ ./OpenTsiolkovsky

で実行。

Windows用バイナリを使うほうが簡単だし、使いやすいわけではないが、
Msysなどの環境を作らず手元ですぐにコンパイルしたい場合に。
