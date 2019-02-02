## インストール手順

1. インストールに必要なパッケージをインストールする
2. ソースコードをダウンロードする
3. configureスクリプトを実行する
4. makeコマンドを実行する
5. make installを実行する

## configureのオプション

|オプション名|意味|
|-----------|----|
|--disable-bootstrap|bootstrapビルドを実施しない。bootstrapビルドはコンパイルを3回実施し、検証を行う|
|--disable-multilib|32bitライブラリを探さない|
|--enable-languages=c,c++|インストールするプログラミング言語を指定<br>デフォルトはC, C++, Objective-C, Fortran, Java|
|--prefix|インストール先のパス|
|--with-system-zlib|OSにインストール済みのzlibを使用する|

他のオプションは下記を参照してください。  
[Installing GCC Configure](https://gcc.gnu.org/install/configure.html)

## makeのオプション

|オプション名|意味|
|-----------|----|
|-j|make実行時の並列数|

他のオプションは下記を参照してください。  
[Installing GCC Build](https://gcc.gnu.org/install/build.html)