## 推奨拡張機能

- [C/C++ (ms-vscode.cpptools)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
- [CMake Tools (ms-vscode.cmake-tools)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
- [CMake (twxs.cmake)](https://marketplace.visualstudio.com/items?itemName=twxs.cmake)
- [C++ TestMate (matepek.vscode-catch2-test-adapter)](https://marketplace.visualstudio.com/items?itemName=matepek.vscode-catch2-test-adapter)
- [Test Explorer UI (hbenl.vscode-test-explorer)](https://marketplace.visualstudio.com/items?itemName=hbenl.vscode-test-explorer)
- [Better C++ Syntax (jeff-hykin.better-cpp-syntax)](https://marketplace.visualstudio.com/items?itemName=jeff-hykin.better-cpp-syntax)
- [cpplint (mine.cpplint)](https://marketplace.visualstudio.com/items?itemName=mine.cpplint)
- [Code Spell Checker (streetsidesoftware.code-spell-checker)](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
- [Doxygen Documentation Generator (cschlosser.doxdocgen)](https://marketplace.visualstudio.com/items?itemName=cschlosser.doxdocgen)
- [Remote Development (ms-vscode-remote.vscode-remote-extensionpack)](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

## cpplintのインストール

上記拡張機能で使用される`cpplint`はグローバルな`PATH`に追加されていないと動かない（つまり，`pipenv`などでインストールしても動かない）．Ubuntuであれば，システム標準のPython（`/usr/bin/pip3`）で入れてしまうのが楽．

```bash
sudo apt update && sudo apt install -y pip3
sudo /usr/bin/pip3 install cpplint
```
