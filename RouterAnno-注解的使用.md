**@RouterAnno** 注解用于标记一个跳转目标. 它有几个比较重要的点：

- 可标记 **Activity**
- 可跳转系统界面或者第三方界面. 标记自定义的静态方法, 返回值需要是 Intent().
- 可配合使用 [[页面拦截器](https://github.com/xiaojinzi123/KComponent/wiki/%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8)](https://github.com/xiaojinzi123/KComponent/wiki/%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8)
- 可重复标记同一个静态方法或者 **Activity** , 达到多个路由对应一个目标的需求
- 支持正则表达式, 可自定义匹配任意的 url , 比如做了一个浏览器的界面

### 标记 Activity

```Kotlin
@RouterAnno(
    hostAndPath = "user/login",
)
@ViewLayer
class LoginAct: AppCompatActivity {
  // xxxxxx
}

```

### 重复标记 Activity

```Kotlin
@RouterAnno(
    hostAndPath = "user/login1",
)
@RouterAnno(
    hostAndPath = "user/login2",
)
@ViewLayer
class LoginAct: AppCompatActivity {
  // xxxxxx
}

```



### 标记静态方法

```Kotlin
/**
 * 系统 App 详情
 */
@RouterAnno(
    hostAndPath = "system/appDetail",
)
fun appDetail(request: RouterRequest): Intent {
    val intent = Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS)
    intent.data = Uri.parse("package:" + request.rawContext!!.packageName)
    return intent
}

/**
 * 系统打电话界面, 并且处理电话权限
 */
@RouterAnno(
    hostAndPath = "system/callPhone",
    interceptorNames = ["callPhonePermissionInterceptor"],
)
fun callPhone(request: RouterRequest): Intent {
    val tel = ParameterSupport.getString(request.bundle, "tel")
        ?: throw NullPointerException("the tel is empty")
    return Intent(Intent.ACTION_DIAL, Uri.parse("tel:$tel"))
}

```



### 做一个简单的浏览器界面

```Kotlin
@RouterAnno(
    regex = "^(http|https)(.*)",
)
class WebAct: AppCompatActivity {
  
  // 路由的 uri, toString() 后可当网址
  @UriAutowiredAnno
  lateinit var uri: Uri
  
  // xxxxxx
  
}
```

那么所有 **scheme** 是 **http** 或者 **https** 开头的都会路由到此界面