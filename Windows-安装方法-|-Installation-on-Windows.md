**第一步：安装小狼毫输入法<br/>Step 1: Install the Weasel IME**

去这里安裝小狼毫輸入法 <https://rime.im/>。<br/>Install the Weasel IME from <https://rime.im/>.

**第二步：安装女书输入方案<br/>Step 2: Install the Nushu input schema**

- 用 <kbd>Win</kbd> + <kbd>space</kbd> 切换到小狼毫輸入法<br/>Click <kbd>Win</kbd> + <kbd>space</kbd> to switch to Weasel IME
- 右击「中」字，选择「輸入法設定」<br/>Right click on the 中 symbol, and click 輸入法設定 (the first option)<br/>![](https://camo.githubusercontent.com/b700793e415e8f08d4c30147dd394cf72ce38e5f/68747470733a2f2f692e696d6775722e636f6d2f5858484d5343432e706e67)
- 点击「獲取更多輸入方案」<br/>Click 獲取更多輸入方案<br/>![](https://camo.githubusercontent.com/d12fa6d13b7c2dd3236e64d226ded20bad4c447c/68747470733a2f2f692e696d6775722e636f6d2f657578684543562e706e67)
- 在弹出的命令窗口中輸入 `nushu-script/rime-nushu`，然后按 <kbd>Enter</kbd><br/>Enter `nushu-script/rime-nushu` in the console popup window. Then press <kbd>Enter</kbd>

由于小狼毫輸入法的 bug，需要额外做如下配置：

- 右击「中」字，选择「用户文件夾」<br/>Right click on the 中 symbol, and click 用户文件夾 (the fourth option)<br/>![](https://camo.githubusercontent.com/b700793e415e8f08d4c30147dd394cf72ce38e5f/68747470733a2f2f692e696d6775722e636f6d2f5858484d5343432e706e67)
- 找到 `luna_pinyin_nushu.schema.yaml`，在文件末尾加入如下內容：<br/>Find `luna_pinyin_nushu.schema.yaml`, and add the following content to the end of the file:<br/><pre><code>style:
&nbsp;&nbsp;font_face: Unicode Nushu</code></pre><br/>![](https://i.imgur.com/toBi2ez.png)<br/>其中 `font_face` 后面填写你电脑上有的女书字体，例如 [Unicode Nushu](https://github.com/nushu-script/font-unicode-nushu)<br/>In which `font_face` is the Nushu font available on your computer, for example, [Unicode Nushu](https://github.com/nushu-script/font-unicode-nushu)

**第三步：启用女书输入方案<br/>Step 3: Enable the Nushu input schema**

- 关闭命令窗口，返回「輸入法設定」界面，勾选「女书」与「朙月拼音・女书」，然后点击「中」<br/>Close the console panel，return to the 輸入法設定 panel，and check 女书 and 朙月拼音・女书. Click 中 to apply the changes
- 选择自己喜欢的主题，再点击「中」完成设置<br/>Select your favorite theme, and click 中 to complete the setup<br/>![](https://camo.githubusercontent.com/c0b75558270d2e15d87f737e0429dca6e875ae35/68747470733a2f2f692e696d6775722e636f6d2f354e6d476247332e706e67)
- 回到选单点击「重新部署」，等待程序处理词库数据<br/>Use the 重新部署 option in the option list to compile the installed schema libraries<br/>![](https://camo.githubusercontent.com/62e99adda2a400d874076d37ac9ddf8912e88726/68747470733a2f2f692e696d6775722e636f6d2f7a6b507964624c2e706e67)
- 按 <kbd>Ctrl</kbd> + <kbd>&#x60;</kbd>（注意是数字 1 左边的按键，不是单引号！），然后通过数字键选取「朙月拼音・女书」（你可能要按 <kbd>=</kbd> 翻页才会看到）<br/>Click <kbd>Ctrl</kbd> + <kbd>&#x60;</kbd> (grave, the key on the top left corner, not to be confused with single quote) and select 朙月拼音・女书 by the number keys (You may need to navigate to the next page with <kbd>=</kbd>)