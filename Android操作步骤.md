## 安卓手机操作步骤

### 环境搭建

### 手动配置 adb 到环境变量中
1. 如果你是 Android + Windows，请参考下面的配置：
    - adb下载[下载请点击](http://url.cn/5nahQml)，下载后放在/src/main/resource目录下，也可放在其他目录下，但需要配置adb_path
    - 安装完后插入安卓设备且安卓已打开 USB 调试模式，终端输入 `adb devices` ，显示如下表明设备已连接
    ```
    List of devices attached
    6934dc33    device
    ```
    - 部分新机型可能需要再另外勾上**允许模拟点击**权限
    - 小米设备除了 USB 调试，还要打开底下的 USB 调试（安全）
    - USB 可能要设置成 MTP 模式
2. TessOCR识别需要的tessdata文件，[下载请点击](http://url.cn/5nahQml)，下载后放在/src/main/resource目录下
3. 设置resouce目录为resouce，右键目录->Mark Directory as->Resources Root
### 如果您需要使用百度OCR请更换为自己的APPID/AK/SK
1. 获取地址 [百度OCR](https://console.bce.baidu.com/ai/?_=1516027251024#/ai/ocr/app/list)
2. 创建一个应用，然后打开该应用就可以看到属于你自己的AppID、API Key、Secret Key
3. 更改\MillionHero\src\main\java\ocr\impl\BaiDuOCR.java里面的AppID、API Key、Secret Key

### 操作步骤

1. 安卓手机打开 USB 调试，设置 > 开发者选项 > USB 调试
2. 电脑与手机 USB 线连接，确保执行 `adb devices` 可以找到设备 ID
3. 界面转至答题界面
4. 进入项目目录，运行Main里面的main 

