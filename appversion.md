
***
### 功能描述

关于我们，手机端用webview展示一段html

### API信息

#### URL:`/bims/m/appVersions/{flag}` 
#### method:`GET`

### req
```
 flag：ios传true,安卓传false
```
### resp
```
{
    "status": "success",
    "data": {
        "id": 1,
        "sys": true,
        "appVersion": "1.1"     //版本号，字符串类型
    }
}
```