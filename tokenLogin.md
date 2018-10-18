
***
### 功能描述

token登陆

### API信息

#### URL:`/m/login`
#### method:`POST`

### req
```
{
			"nonceToken":"NjA3MzI2NDE1MzYyNDIzMTU=",
			"deviceId":"1",//设备ID（必填）
			"deviceType":"1",//设备类型（必填）
			"osType":"1",//操作系统类型（必填）
			"osVersion":"1"//操作系统版本（必填）
		}
```
### resp
```
{
    "data": {
        "email": "123@a111c.com",
        "id": 3,
        "loginId": "test1",
        "mobile": "13101010201",
        "name": "服务商1用户",
        "nickname": null,
        "no": "test1",
        "nonceToken": "Njg2NzE0MjgxNTM5ODQ0NDY2",
        "orgIds": [
            3
        ],
        "roles": null,
        "userType": "SERVICE"
    },
    "status": "success"
}
```