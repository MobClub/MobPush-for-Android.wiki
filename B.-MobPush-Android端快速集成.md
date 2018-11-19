如果Mob官网后台配置完成，同时需要厂商渠道也配置完成后，那么就可以进行客户端的集成了，实现推送功能了；如若没有集成，请先进行Mob官网后台配置，需要厂商渠道进行厂商渠道配置，不需要可不配置。

在集成之前相信已经创建了Android 应用了，如果还未创建就请先创建一个Android应用吧。

## 配置gradle
1. 打开项目根目录的build.gradle，在buildscrip–>dependencies 模块下面添加  classpath ‘com.mob.sdk:MobSDK:+’，如下：

```

buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        //...
        classpath 'com.mob.sdk:MobSDK:+'
    }
}

```

2. 在使用MobPush模块的build.gradle中，添加MobSDK插件和扩展，如下：

```

// 添加插件
apply plugin: 'com.mob.sdk'
 
// 在MobSDK的扩展中注册MobPush的相关信息
MobSDK {
appKey "替换为mob官方申请的appkey"
appSecret "替换为mob官方申请的appkey对应的appSecret"

// 如果不需要集成厂商推送，可以不填入devInfo{}这部分代码，只加入MobPush{}即可。
MobPush {
    //集成其他推送通道（可选）
    devInfo {
        //华为推送配置信息
        HUAWEI{
            appId "华为的appid"
        }
 
        //魅族推送配置信息
        MEIZU{
            appId "魅族的appid"
            appKey "魅族的appkey"
        }
 
        //小米推送配置信息
        XIAOMI{
            appId "小米的appid"
            appKey "小米的appkey"
        }

        //OPPO推送配置信息
        OPPO {
            appKey "OPPO的appKey"
            appSecret "OPPO的appSecret"
        }
    }
}

```

## 混淆设置

```

-keep class com.mob.**{*;}
-dontwarn com.mob.**

-keep class com.huawei.**{*;}
-keep class com.meizu.**{*;}
-keep class com.xiaomi.**{*;}
-keep class com.coloros.** {*;}
-keep class android.os.SystemProperties
-keep class com.google.** {*;}
-keep class org.apache.thrift.**{*;}
 
-dontwarn com.huawei.**
-dontwarn com.meizu.**
-dontwarn com.xiaomi.**
-dontwarn com.coloros.**
-dontwarn android.os.SystemProperties
-dontwarn com.google.**
-dontwarn org.apache.thrift.**

```


以上就是MobPush android 端的快速集成步骤了，简单易操作。如果想要了解MobPush一些客户端API调用，可参考Sample，示例的github开源地址：
https://github.com/MobClub/MobPush-for-Android