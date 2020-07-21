**第一步：安装 fcitx5-rime 输入法<br/>Step 1: Install the fcitx5-rime IME**

使用以下命令安装：<br/>Install with the following command:

```sh
sudo pacman -S fcitx5 fcitx5-qt fcitx5-gtk fcitx5-rime kcm-fcitx5
```

新建配置文件 `~/.pam_environment`：<br/>Create the configuration file `~/.pam_environment`:

```
GTK_IM_MODULE DEFAULT=fcitx
QT_IM_MODULE  DEFAULT=fcitx
XMODIFIERS    DEFAULT=@im=fcitx
```

**第二步：安装女书输入方案<br/>Step 2: Install the Nushu input schema**

从 [AUR](https://aur.archlinux.org/packages/rime-nushu/) 安装。<br/>Install from [AUR](https://aur.archlinux.org/packages/rime-nushu/).

**第三步：启用女书输入方案<br/>Step 3: Enable the Nushu input schema**

修改 `~/.local/share/fcitx5/rime/default.custom.yaml`：<br/>Modify `~/.local/share/fcitx5/rime/default.custom.yaml`:

```yaml
patch:
  schema_list:
    - schema: nushu
    - schema: luna_pinyin_nushu
```

然后重新部署 rime。<br/>Then redeploy rime.
