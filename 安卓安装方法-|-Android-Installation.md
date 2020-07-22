**第一步：安装同文输入法<br/>Step 1: Install trime**

[<img alt='Get it on F-Droid' src='https://fdroid.gitlab.io/artwork/badge/get-it-on.png' height='80px'/>](https://f-droid.org/packages/com.osfans.trime)
[<img alt='Google Play立即下載' src='https://play.google.com/intl/en_us/badges/images/generic/zh-tw_badge_web_generic.png' height='80px'/>](https://play.google.com/store/apps/details?id=com.osfans.trime)
[<img alt='酷安' src='https://static.coolapk.com/images/header-logo.png'
height='80px'/>](https://www.coolapk.com/apk/com.osfans.trime)

**第二步：安装女书输入方案<br/>Step 2: Install the Nushu input schema**

打开[女书输入方案首页](https://github.com/nushu-script/rime-nushu)，点击 Code -> Download ZIP 下载女书输入方案，然后解压。<br/>Open the [homepage of Nushu input schema](https://github.com/nushu-script/rime-nushu). Click Code -> Download ZIP to download the Nushu input schema, and then unarchive the file.

![](https://i.imgur.com/kcKZv0v.png)

**将以下文件复制到手机的 `rime` 文件夹中：<br/>Copy the following files to the `rime` folder of the phone:**

- `opencc/s2nushu.json`
- `opencc/s2nushu.txt`
- `luna_pinyin_nushu.schema.yaml`
- `nushu.dict.yaml`
- `nushu.schema.yaml`

**由于女书输入方案依赖朙月拼音输入方案，还需要手动安装朙月拼音输入方案。<br/>The Nushu input schema depends on the luna-pinyin input schema. So you also need to install the luna-pinyin input schema manually.**

打开[朙月拼音输入方案](https://github.com/rime/rime-luna-pinyin)，点击 Code -> Download ZIP 下载朙月拼音输入方案，然后解压。<br/>Open the [homepage of luna-pinyin input schema](https://github.com/rime/rime-luna-pinyin). Click Code -> Download ZIP to download the Nushu input schema, and then unarchive the file.

**将以下文件复制到手机的 `rime` 文件夹中：<br/>Copy the following files to the `rime` folder of the phone:**

- `luna_pinyin.dict.yaml`
- `luna_pinyin.schema.yaml`
- `luna_pinyin_simp.schema.yaml`

**第三步：启用女书输入方案<br/>Step 3: Enable the Nushu input schema**

在安卓手机上打开同文输入法程序，依次点击「输入」->「方案」，选择「朙月拼音·简化字」、「女书」和「朙月拼音・女书」三项。<br/>Open trime IME on your Android phone. Click "Input" -> "Schema". Select the following three items: 朙月拼音·简化字, 女书 and 朙月拼音・女书.