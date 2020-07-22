**第一步：安装鼠须管输入法<br/>Step 1: Install the Squirrel IME**

去这里安裝鼠须管輸入法 <https://rime.im/>。<br/>Install the Squirrel IME from <https://rime.im/>.

**第二步：安装女书输入方案<br/>Step 2: Install the Nushu input schema**

打开你的 terminal，复制粘贴运行以下命令。<br/>Open your terminal, and copy the following command to the terminal.

```sh
curl -fsSL https://git.io/rime-install | bash -s -- nushu-script/rime-nushu custom:set:config=default,key=installed_from,value=nushu-script/rime-nushu custom:add:schema=nushu custom:add:schema=luna_pinyin_nushu
```

其中可能弹出提示需要安装 git，要点击允许，否则无法下载女书输入方案。<br/>A prompt may appear if you have not installed git. git is required for the code to function properly.

如果你不知道如何打开 terminal，可以按 <kbd>Ctrl</kbd> + <kbd>Enter</kbd> 打开 spotlight，然后搜索 terminal。<br/>If you do not know how to open the terminal, you can press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> to open spotlight and search for it.

**第三步：启用女书输入方案<br/>Step 3: Enable the Nushu input schema**

- 点击「重新部署」和「同步用户数据」，等待程序处理词库数据<br/>Click the 重新部署 and 同步用户数据 options in the option list to compile the installed schema libraries<br/>![](https://camo.githubusercontent.com/a45aaa3f55651ed9c24d0cf644a67e88baff5fe3/68747470733a2f2f692e696d6775722e636f6d2f366139435331522e6a7067)
- 按 <kbd>Ctrl</kbd> + <kbd>&#x60;</kbd>（注意是数字 1 左边的按键，不是单引号！），然后通过数字键选取「朙月拼音・女书」（你可能要按 <kbd>=</kbd> 翻页才会看到）<br/>Click <kbd>Ctrl</kbd> + <kbd>&#x60;</kbd> (grave, the key on the top left corner, not to be confused with single quote) and select 朙月拼音・女书 by the number keys (You may need to navigate to the next page with <kbd>=</kbd>)