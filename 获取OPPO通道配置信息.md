## 注意
1. OPPO推送目前只支持在OPPO应用商城上架并达到A级的应用，并且目前仅支持OPPO系统（ColorOS）Android APP应用。后续OPPO推送放开权限则MobPush则同步更新。

2. 在未接入OPPO PUSH前，应用的通知栏权限是默认关闭状态； 接入OPPO PUSH后，ColorOS3.1至5.0版本的OPPO手机，用户激活了相关应用后，通知栏权限会默认打开。特别说明，若用户在使用旧版本应用（未集成OPPO PUSH），手动将应用的通知栏权限进行了关闭，则只有用户手动卸载旧版本应用，再安装新版本（集成OPPO PUSH）并激活，通知栏才会默认打开。采用覆盖安装的方式，通知栏权限不会默认开启； ColorOS5.1及以后的版本的手机，通知栏权限由系统统一关闭，需用户手动打开

3. OPPO推送消息下发到OPPO OS系统模块并由系统通知模块展示，在用户点击通知前，不启动应用。点击通知启动应用，这个接收推送消息、展示在通知栏、点击通知这个操作，不会进行方法回调。

4. OPPO推送服务SDK支持的最低安卓版本为Android4.0系统。 

## 一、 注册申请账号成为开发者

访问OPPO开放平台，注册成为OPPO企业开发者，详情请参考[《OPPO企业开发者账号注册流程》](https://open.oppomobile.com/wiki/doc#id=10000)

## 二、 创建应用

登录OPPO企业开发者账号，并创建应用，详情请参考[《应用接入流程》](https://open.oppomobile.com/wiki/doc#id=10035)

## 三、 开通PUSH服务
1. 进入应用详情页，点击“移动服务”

![](img/oppo_1.png)

2. 在产品服务列表中选择“消息服务”, 并点击立即开通

![](img/oppo_2.png)

3. 审核通过后，会多出一个AppMaster信息，然后把AppId、AppKey、AppSecret、AppMaster填写到Mob官网后台的OPPO通道厂商配置中即可

![](img/oppo_3.png)