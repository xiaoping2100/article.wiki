# 简介
uiautomator2可以在PC上使用Python脚本 对安卓APP进行自动化控制

# 安装
## 准备工作：安装adb，PC连接手机
### PC上
PC上安装Android Studio，或者安装Android Platform Tools，解压并加包含adb.exe的目录加入到系统的PATH中
PC上执行adb devices显示启动成功即可
```
C:\>adb devices
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
```
### 手机上
手机上启动“开发人员选项”，设置“开启USB调试”
不同手机操作不一样，自行搜索解决
### 连接手机到PC的USB口
PC上执行adb devices,找到对应的手机（例如：下面的PN14902001367）
```
C:\>adb devices
List of devices attached
PN14902001367        device
```
提示：尽量使用真机，AVD模拟器不能安装或运行 微信等APP

## 安装python和uiautomator2
```
c:\>pip install uiautomator2
```
## 安装weditor，方便PC查看手机APP的元素信息
```
pip install weditor
```
## 手机上安装ATX等环境
注意：手机必须已经连接好PC，ADB等运作正常
在PC上执行python -m uiautomator2 init
因为要安装app，注意手机上可能有提示，选择同意安装
```
C:\>python -m uiautomator2 init
[I 200129 10:21:54 init:132] uiautomator2 version: 2.5.3
[I 200129 10:21:54 init:317] Install minicap, minitouch
[D 200129 10:21:54 init:53] Use cached assets: C:\Users\mailx\.uiautomator2\cache\minitouch-028124b3b0\minitouch
[D 200129 10:21:54 init:204] Push to /data/local/tmp/minitouch:0755
[D 200129 10:21:54 init:53] Use cached assets: C:\Users\mailx\.uiautomator2\cache\minicap.so-853de28699\minicap.so
[D 200129 10:21:54 init:204] Push to /data/local/tmp/minicap.so:0755
[D 200129 10:21:54 init:53] Use cached assets: C:\Users\mailx\.uiautomator2\cache\minicap-eeeef31fcb\minicap
[D 200129 10:21:54 init:204] Push to /data/local/tmp/minicap:0755
[D 200129 10:21:54 init:222] apk-debug package-info: {'version_name': '2.1.1', 'version_code': '2001001', 'flags': ['DEBUGGABLE', 'HAS_CODE', 'ALLOW_CLEAR_USER_DATA', 'ALLOW_BACKUP'], 'first_install_time': datetime.datetime(2020, 1, 27, 18, 17, 32), 'last_update_time': datetime.datetime(2020, 1, 27, 18, 17, 32), 'signature': '8f9ee7'}
[D 200129 10:21:54 init:223] apk-debug-test package-info: {'version_name': '', 'version_code': '', 'flags': ['DEBUGGABLE', 'HAS_CODE', 'ALLOW_CLEAR_USER_DATA', 'ALLOW_BACKUP'], 'first_install_time': datetime.datetime(2020, 1, 27, 18, 17, 39), 'last_update_time': datetime.datetime(2020, 1, 27, 18, 17, 39), 'signature': '8f9ee7'}
[I 200129 10:21:54 init:335] Already installed com.github.uiautomator apks
[D 200129 10:21:54 init:258] Real version: [0, 8, 2], Expect version: [0, 8, 2]
[D 200129 10:21:54 init:139] Shell: ('/data/local/tmp/atx-agent', 'server', '--nouia', '-d')
[I 200129 10:21:55 init:342] Check atx-agent version
[D 200129 10:21:55 init:352] Forward: local:tcp:51772 -> remote:tcp:7912
[D 200129 10:21:55 init:355] atx-agent version 0.8.2
Successfully init AdbDevice(serial=PN14902001367)
```
安装完成后，手机上会增加一个ATX的APP

## 检查
### uiautomator2检查
在PC上python环境中，执行uiautomator2.connect,显示成功
注意：如果PC上只连接一个手机（含模拟器），执行d = uiautomator2.connect()即可
```
>>> import uiautomator2
>>> d = uiautomator2.connect("PN14902001367")
[32m[I 200129 10:24:04 init:132][39m uiautomator2 version: 2.5.3
[36m[D 200129 10:24:04 __init__:764][39m restart-uiautomator since "atx-agent restarted"
[36m[D 200129 10:24:04 __init__:817][39m Device: Huawei, PN14902001367
[36m[D 200129 10:24:06 __init__:823][39m stop app: com.github.uiautomator
[36m[D 200129 10:24:06 __init__:827][39m kill process(ps): uiautomator
[36m[D 200129 10:24:07 __init__:840][39m uiautomator-v2 is starting ... left: 40.0s
[36m[D 200129 10:24:08 __init__:840][39m uiautomator-v2 is starting ... left: 39.0s
[36m[D 200129 10:24:09 __init__:840][39m uiautomator-v2 is starting ... left: 37.9s
[32m[I 200129 10:24:09 __init__:784][39m uiautomator back to normal
>>> 
```
### weditor检查
在PC上cmd下执行
```
C:\>python -m weditor
listening on http://192.168.0.103:17310
[I 200129 10:29:23 web:2242] 304 GET / (::1) 134.83ms
[I 200129 10:29:24 web:2242] 304 GET /cdn.jsdelivr.net/bootstrap/3.3.7/css/bootstrap.min.css (::1) 184.52ms
.......
```
此时会自动打开一个浏览器页面，地址类似http://localhost:17310/，
参考<https://www.cnblogs.com/RuguoCheng/p/10457637.html>操作

# 基本操作


#
