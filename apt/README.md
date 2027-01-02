# Mini Games APT 源（usr-terminal-lab）

所有历史构建的 .deb 都在这里（`pool/main/`，54 个文件、48 个可安装版本），Ubuntu / Debian 通用。

## 添加源

```bash
# 1) 导入签名公钥
sudo mkdir -p /usr/share/keyrings
curl -fsSL https://usr-terminal-lab.github.io/mini-games/apt/minigames-archive-keyring.asc \
  | gpg --dearmor | sudo tee /usr/share/keyrings/minigames-archive-keyring.gpg > /dev/null

# 2) 添加源
echo "deb [signed-by=/usr/share/keyrings/minigames-archive-keyring.gpg] https://usr-terminal-lab.github.io/mini-games/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/minigames.list

# 3) 更新 + 安装
sudo apt update
sudo apt install minigames          # 主版（最新 1.2.1）
sudo apt install minigames-auto     # 自动版
sudo apt install minigames-custom   # 成人版
sudo apt install minigames-debug    # 调试版
sudo apt install minigames-kids     # 儿童版
sudo apt install minigames-user     # 用户系统
```

安装完打开 `mini-games` 或 `/usr/share/minigames/mini-games.html`。

架构：包都是 `Architecture: all`，索引提供 `all` 与 `amd64`；x86_64 的 Ubuntu / Debian 直接可用。

包名：minigames、minigames-auto、minigames-custom、minigames-debug、minigames-kids、minigames-user。

许可：GNU GPL v3（仓库根 LICENSE 与各包 `/usr/share/doc/<包名>/copyright`）。

签名密钥指纹：D83E 7025 32D9 7075 7FD5 8446 75BD 432B 2FE4 D706
