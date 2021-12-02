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

```bash
sudo apt update && sudo apt install -y \
  build-essential cmake ninja-build gdb \
  clang-format clang-tidy
```
