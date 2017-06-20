# Android App快速开发

## 概述

本文主要介绍如何快速使用公有云Android端的APP开源框架来进行APP的开发与测试。

## 快速App开发与打包

### 1.下载Android版的App开源框架(SDK)

App开发及编译环境：AndroidStudio

Android版开源框架(SDK)及包含基础功能的Sample地址：[点击查看](https://github.com/yuplusit/PublicCloud-Android)

Android版开源框架(SDK)最新版本：v1.0.0 

Android版开源框架(SDK)版本更新说明：[点击查看](https://github.com/yuplusit/PublicCloud-Android)

![开源框架(SDK)下载](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_github_download.jpg)

### 2.开源框架包结构说明

工程包简单介绍：

![工程包简单介绍](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_fw_introduce_01.jpg)

Sample基础App框架包名详细介绍：

![基础App框架包名详细介绍](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_fw_introduce_02.jpg)

此时可以清晰的看到整个工程的目录结构，如上图所示。

### 3.填写或修改所需要的基本信息

在工程的目录下的config中的release.properties和debug.properties是一个全局配置文件，在这里可以设置工程的配置信息：

- server_host : 服务器地址

- server_port : 服务器端口(默认为80端口)

- server_base_path : Api基本path

- forget_password_url : 忘记密码Web url

- wesite_url : 网站域名

- websocket_message : 长连接地址

- debug_switch : 调试模式

- alert_red_point_switch : 告警小红点开关


填写所需要的配置信息到release.properties或者debug.properties中，如下图所示：

![填写所需要的配置信息](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_config_args.jpg)

找到根目录下的gralde.properties全局配置文件,然后对App运行和编译环境进行配置：

- PROJECT_NAME : App工程名字(注：并不是App名字哦)
- COMPILE_SDK_VERSION : 编译App应用的SDK版本号
- BUILDTOOLS_VERSION : 构建工具的版本
- APPLICATION_ID : App应用的包名
- MIN_SDK_VERSION : 应用程序运行所需的最小API level
- TARGET_SDK_VERSION  : Android 提供向前兼容的主要依据
- PROJCET_VERSION_NAME : App版本名字
- PROJCET_VERSION_CODE : App内部版本号
- KEYSTORE_ALIAS : Release版本证书别名
- KEYSTORE_PASSWORD : Release版本证书密钥
- DEBUG_KEYSTORE_ALIAS : Debug版本证书别名
- DEBUG_KEYSTORE_PASSWORD : Debug版本证书密钥

填写所需要的配置信息到gradle.properties中，如下图所示：

![填写所需要的配置信息](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_build_config.jpg)

### 4.配置App网络请求框架所需的参数

根目录下有名为PublicCloudSDK的Moudle层，这个框架包含了网络请求框架和基本的业务逻辑。在配置参数的时候，可以在Application或者启动页当中进行配置 (建议在Application当中进行配置信息)，例如：

HttpsCerManager.SSLParams sslParams = HttpsCerManager.getSslSocketFactory(null, null, null);

    ClearableCookieJar cookieJar1 = new PersistentCookieJar(new SetCookieCache(), new SharedPrefsCookiePersistor(getApplicationContext()));
        OkHttpClient okHttpClient = new OkHttpClient.Builder()
                .connectTimeout(10000L, TimeUnit.MILLISECONDS)//网络请求超时时间设置
                .readTimeout(10000L, TimeUnit.MILLISECONDS)
                .cookieJar(cookieJar1)//cookies保存设置
                .hostnameVerifier(new HostnameVerifier() {
                    @Override
                    public boolean verify(String hostname, SSLSession session) {
                        return true;
                    }
                })
                .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager)//ssl证书配置
                .build();
        OkHttpUtils.getInstance(okHttpClient);
        SDKConfiguration configuration = new SDKConfiguration.Builder()
                .setAppName(AppCst.APP_NAME)//向SDK配置App名字
                .setHttpHost(AppCst.SERVER_HOST)//向SDK配置服务器地址
                .setHttpPort(AppCst.SERVER_PORT)//向SDK配置相对应服务器的端口号，默认为80端口号
                .setBasePath(AppCst.SERVER_BASE_PATH)//向SDK配置请求的基础路径
                .build();
        CloudSDKManager.getInstance()
                .setApplication(this)
                .initLogUtil(AppCst.APP_NAME)
                .setSdkConfiguration(configuration);
注意点：有了网络请求后，必然需要取消网络请求的功能，要不然会造成内存泄漏等不好的影响。

解决方法如下：在BaseActivity和BaseFragment的onDestory() 方法中添加

```
OkHttpUtils.getInstance().cancel(this);
```

在base类中进行统一处理，一但页面退出，无论请求是否完成，都对这些网络请求进行取消处理。

### 5.皮肤的配置说明

开发者可根据实际的开发需求，可添加或者移出更换皮肤这个功能，我们先看一下皮肤包做放的位置，位置处于assets目录下的skins目录。如下图所示：

![skins目录](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_skins_file_path.jpg)

那这些以.skin结尾的后缀名的文件是怎么来的呢？在这里，介绍其中一款皮肤——RedSkinStyle.skin(西瓜红)。

所谓的皮肤就是没有java代码只有资源配置文件的apk包。在这里注意下，建的应该是application的Moudle，而不是library的Moudle。

![](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_skin_config_care.jpg)

然后把换肤所需要的图片、drawable、color文件放到相对应的目录下，进行打包，然后后缀名.apk改成.skin，放到工程目录assets目录下的skins下就行了。

![](https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/ic_skins_drawable_config.jpg)

### 6.APP运行截图

<img src="https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/app_image_01.jpg" width="360px" />

<img src="https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/app_image_02.jpg" width="360px" />

<img src="https://raw.githubusercontent.com/yuplusit/PublicCloud-Android/master/image/app_image_03.jpg" width="360px" />