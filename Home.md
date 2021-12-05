- [推奨開発環境](#推奨開発環境)
- [環境構築](#環境構築)
    - [C/C++開発用パッケージのインストール](#cc開発用パッケージのインストール)
    - [定義書執筆用パッケージのインストール](#定義書執筆用パッケージのインストール)
    - [VS Code拡張のインストール](#vs-code拡張のインストール)
- [ビルド](#ビルド)
- [単体テストおよびデバッグ](#単体テストおよびデバッグ)
- [Linterルールの無効化](#linterルールの無効化)

## 推奨開発環境

| Item | Value |
| --- | --- |
| OS | Ubuntu 20.04 LTS (on [WSL](https://docs.microsoft.com/ja-jp/windows/wsl/install)) |
| g++ | 9.3.0 |
| cmake | 3.16.3 |
| gdb | 9.2 |
| Editor | [VS Code](https://code.visualstudio.com/) |

## 環境構築

### C/C++開発用パッケージのインストール

一般的なビルド環境に加えて，以下のパッケージを使用しています．

- [Ninja](https://ninja-build.org/)：ビルドの高速化．
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html)：コードの整形．
- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)：コードの静的解析．

```bash
sudo apt update && sudo apt install -y \
  build-essential cmake gdb \
  ninja-build clang-format clang-tidy
```

### 定義書執筆用パッケージのインストール

定義書中の図は[PlantUML](https://plantuml.com)で作成する想定のため，JAVAと[Graphviz](https://graphviz.org/)を使用しています．ローカルにすでにJAVAを入れてある場合は，`graphviz`のみインストールしてください．

```bash
sudo apt update && sudo apt install -y \
  default-jdk graphviz
```

### VS Code拡張のインストール

[Workspace Recommended Extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions)を設定しているため，VS Codeの拡張タブで`@recommended`と検索することで開発に必要ないしあると便利な拡張機能を一括でインストールできます．

![recommenced-extensions](figures/extension-setting.png)

## ビルド

C/C++で作成したプログラムには[CMake](https://cmake.org/)を使用する設定になっているため，コンパイルはConfigureとBuildの2手順で行います．なお，一度Configureした後はBuildのみでOKです．逆に，CMakeの設定を変更した後はConfigureから再度実行してください．

ConfigureなどはVS Codeのコマンドでも実行できますが，下部にあるstatus barを利用すると便利でしょう．以下の図に示すボタンを順に押すことでビルドおよび対象プログラムの実行両方が行なえます．

![building](figures/configure-and-build.png)

1. （optional）ビルド環境の指定：ワークスペースを開いた際に指定を促されますが，まだ指定していない場合はここから使用するコンパイラなどを設定できます．
2. ビルドタイプの指定：`Debug`や`Release`などのビルドタイプを指定できます．基本的に`Debug`で開発を行い，pull requestを作成する前などに`Release`で問題なく動作するか確認するとよいでしょう．
3. ビルド：指定したターゲットをビルドします．デフォルトで`all`が指定されているため，変更しない限り全てのターゲット（メインプログラムおよび単体テスト）がビルドされます．
4. 実行対象の指定：デバッグないし実行するターゲットを指定できます．
5. デバッグまたは実行：指定したターゲットをデバッグまたは実行します．
    - 単体テストもターゲット（`.cpp`ファイル）単位で行われるため，細かい粒度でテストを実行したい場合は後述するテスト機能を用いましょう．
6. [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html)を用いて全ての単体テストを実行します．

## 単体テストおよびデバッグ

上述した環境構築が正常に終了していれば，[GoogleTest](https://github.com/google/googletest)による単体テストが使用可能になっているはずです．`test`以下で作成した単体テストを一つずつ，もしくは一括で実行できます．また，テスト単位でデバッガを走らせることも可能なため，テストが失敗した場合はここからどの動作に不備があるか確認するとよいでしょう．

![testing](figures/testing.png)

なお，テストを追加する際は`test/CMakeLists.txt`の末尾に新しく作成したテスト用の`.cpp`ファイルの名前を追加してください．

## Linterルールの無効化

Linterには[clang-tidy](https://clang.llvm.org/extra/clang-tidy/)を使用していますが，特に低レイヤのライブラリを作成するときなど，意図的にルールから外れる書き方をしたいときもあると思います．その際は，ワークスペース直下の`.clang-tidy`内で無効化したいルールを指定してください．よく無効化したくなるルール（生のポインタの使用とかC配列の使用とか）はコメントアウトした状態で残してあります．

また，ある特定の行でのみルールを無効化したい場合は[`NOLINT`による警告の抑制](https://clang.llvm.org/extra/clang-tidy/#suppressing-undesired-diagnostics)を使用してください．サンプルファイル内でもgflagsで用意されているマクロの警告を抑制するために使用しています．なお，リンク先では`NOLINTBEGIN`...`NOLINTEND`によるブロック単位の抑制も紹介されていますが，こちらはclang-tidyのバージョンが古いと使用できないため注意が必要です．
