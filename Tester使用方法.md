**本文章旨在为使用者详尽地介绍该默写器的功能和用法。**
## 基本用法
### 运行程序
+ 由于作者不会将Python文件打包成exe文件，所以只能通过下载其源代码。
+ 由于Window压根没有Python运行环境，macOS和Unix类系统只提供了2.x版本的Python，根本无法满足程序的版本需要（需要3.5以上的版本）。因此你需要手动安装Python，大家自行百度即可。
+ 我们建议你在Shell下通过利用Python的解释器调试的方式来启动程序，因为如果直接打开程序单独出现窗口，不大美观（至少我个人这么觉得）。打开PowerShell或者是cmd等类似的Shell程序，首先输入`python`和**一个空格**,意思是用解释器调试Python程序。之后将`main.py`文件拖入到Shell里，之后按下回车就可以运行程序了。***当然，你若直接双击主程序运行，也无伤大雅。***

![image](https://user-images.githubusercontent.com/81836540/183244522-4775af97-a8ff-4c79-8cad-e329598d81f3.png)

### 如何加入词库
+ 目前，`JsonDatas`和`TxtDatas`文件夹仅支持读取名为`MainFile.json`和`MainFile.txt`文件夹，后续随着更新，这个问题会得到解决。
+ 你只需要在`MainFile`文件中编辑即可，JSON文件需要符合JSON文件的格式，TXT文件需要符合规范，具体为：单词与释义之间必须有间隔符（间隔符在`Datas\SettingsFile.json`的"ReadingFormat"参数对应的值定义，可以自由设置），不同的单词必须加换行符（这个不支持自定义，也没有必要）。
