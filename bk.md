
***
### 功能描述

办卡

### API信息

#### URL:`/bims/m/memberCards/{id}/registry`    id:会员卡id
#### method:`PUT`

### req
```
{
	"name":"第一个会员",  //会员姓名
	"age":32,   //年龄
	"gender":"FEMALE",   //性别：男MALE, 女FEMALE, 未知UNKNOWN;
	"phone":"131123123123", //电话
	"identity":"22012312312312313213",  //身份证
	"occupation":"谁知道",   //职业
	"fileId":"123123",  //照片id
        "birthday":1542211200   //生日，页面展示****年**月**日
}
```
### resp
```
{
    "status": "success",
    "data": {
        "id": 16,
        "no": "1232",
        "type": null,
        "serviceName": "鸿宾极光",
        "storeName": "加盟店3",
        "name": "第一个会员",
        "age": 32,
        "gender": "FEMALE",
        "phone": "131123123123",
        "designerId": null,
        "designerName": null,
        "identity": "22012312312312313213",
        "occupation": "谁知道",
        "cardStatus": "ONE",
        "fileId": "123123",
        "qrCode": null,
        "active": true,
        "joinActivity": true,
        "storeId": 0,
        "nos": null,
        "teacherName": "张颖",
        "joinDate": 0
    }
}
```