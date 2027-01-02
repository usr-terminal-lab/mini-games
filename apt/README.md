# Mini Games APT 源（usr-terminal-lab）

一个仓库，Ubuntu 和 Debian 都能用。所有历史构建的 deb 都在 `pool/main/`（54 个文件 / 48 个可安装版本），索引按发行版代号分套件发布。

## 支持的套件

| 发行版 | 代号（套件名） |
| --- | --- |
| Ubuntu 20.04 | focal |
| Ubuntu 22.04 | jammy |
| Ubuntu 24.04 | noble |
| Debian 11 | bullseye |
| Debian 12 | bookworm |
| Debian 13 | trixie |
| Debian 不稳定版 | sid |
| 通用（不看发行版） | stable |

每个套件都是同一份索引，包全是 `Architecture: all`，所以哪个套件写对了都能装；不确定就写 `stable`。

## 安装（把 <套件> 换成上表的代号）

```bash
sudo mkdir -p /usr/share/keyrings
curl -fsSL https://usr-terminal-lab.github.io/mini-games/apt/minigames-archive-keyring.asc \
  | gpg --dearmor | sudo tee /usr/share/keyrings/minigames-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/minigames-archive-keyring.gpg] https://usr-terminal-lab.github.io/mini-games/apt <套件> main" \
  | sudo tee /etc/apt/sources.list.d/minigames.list
sudo apt update
sudo apt install minigames
```

一行换套件的例子：Ubuntu 22.04 写 `jammy`，Debian 12 写 `bookworm`。

## 可装的包

`minigames`（主版，最新 1.2.1）、`minigames-auto`、`minigames-custom`、`minigames-debug`、`minigames-kids`、`minigames-user`。

安装后入口：`/usr/share/minigames/mini-games.html`。

许可：GNU GPL v3（仓库根 LICENSE，及每包 `/usr/share/doc/<包名>/copyright`）。
签名密钥指纹：D83E 7025 32D9 7075 7FD5 8446 75BD 432B 2FE4 D706
