## 如果有问题的话请先移步[FAQ](https://github.com/lingfengsan/MillionHero/wiki/FAQ),若仍不能解决请前往[issue](https://github.com/lingfengsan/MillionHero/issues)提问
## 安卓手机操作步骤

### 如果您仅仅想使用的话按照以下步骤来
1.  下载jar包
   [版本](https://github.com/lingfengsan/MillionHero/releases)
2.  然后打开cmd 输入 
    -  `java -jar [jar包所在目录]`
    -  比如 `java -jar J:\jar\hero-1.0-SNAPSHOT.jar`
3.  设置好adb环境,没有经验的话看4，有的话设置后看5
4.  详细请看下一段落中的步骤1
5.  设置图片存放文件夹，保证文件夹存在
6.  选择OCR方式，默认TessOCR
7.  点击设置完成
8.  连接手机，打开一张答题图片
9.  点击获取答案
10.  完成，等待下一题出现后点击获取答案即可
### 如果您想要开发的话，请按照以下步骤
### 手动配置 adb 到环境变量中
1. 如果你是 Android ，请参考下面的配置：
    - adb下载[下载请点击](http://url.cn/5nahQml)，
    - adb配置
      - windows 解压出来的路径+\adb 如 'D:\adb\adb'
      - MAC   解压出来的路径+/adb  如 '/home/adb/adb'
    - 安装完后插入安卓设备且安卓已打开 USB 调试模式，终端输入 `adb devices` ，显示如下表明设备已连接
    ```
    List of devices attached
    6934dc33    device
    ```
    - 部分新机型可能需要再另外勾上**允许模拟点击**权限
    - 小米设备除了 USB 调试，还要打开底下的 USB 调试（安全）
    - USB 可能要设置成 MTP 模式
    - 手机连接后可能没有驱动，作者比较懒，直接用的驱动精灵安装的
2. TessOCR识别需要的tessdata文件，[下载请点击](http://url.cn/5nahQml)，下载后放在/src/main/resource目录下
3. 设置resouce目录为resouce，右键目录->Mark Directory as->Resources Root

### 如果您需要使用百度OCR请更换为自己的APPID/AK/SK
1. 获取地址 [百度OCR](https://console.bce.baidu.com/ai/?_=1516027251024#/ai/ocr/app/list)
2. 创建一个应用，然后打开该应用就可以看到属于你自己的AppID、API Key、Secret Key

### 如果您需要使用百度Nlp请更换为自己的APPID/AK/SK
1. 获取地址 [百度NLP](https://console.bce.baidu.com/ai/?_=1516027251024#/ai/ocr/app/list)
2. 创建一个应用，然后打开该应用就可以看到属于你自己的AppID、API Key、Secret Key
### 操作步骤

1. 安卓手机打开 USB 调试，设置 > 开发者选项 > USB 调试
2. 电脑与手机 USB 线连接，确保执行 `adb devices` 可以找到设备 ID
3. 界面转至答题界面
4. 进入项目目录，运行Main里面的main 

