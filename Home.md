## 推奨（検証済み）開発環境

| Item | Value |
| --- | --- |
| OS | Ubuntu 20.04 LTS (on [WSL](https://docs.microsoft.com/ja-jp/windows/wsl/install)) |
| g++ | 9.3.0 |
| cmake | 3.16.3 |
| gdb | 9.2 |
| Editor | [VS Code](https://code.visualstudio.com/) |
| Extensions | Extensionタブで`@recommended`と検索（[参照](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions)）|

## 環境構築

### C/C++開発用

一般的なビルド環境に加えて，以下のパッケージを使用しています．

- [Ninja](https://ninja-build.org/)：ビルドの高速化．
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html)：コードの整形．
- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)：コードの静的解析．

```bash
sudo apt update && sudo apt install -y \
  build-essential cmake gdb \
  ninja-build clang-format clang-tidy
```

### 定義書執筆用

定義書中の図は[PlantUML](https://plantuml.com)で作成する想定のため，JAVAと[Graphviz](https://graphviz.org/)を使用しています．ローカルにすでにJAVAを入れてある場合は，`graphviz`のみインストールしてください．

```bash
sudo apt update && sudo apt install -y \
  default-jdk graphviz
```
