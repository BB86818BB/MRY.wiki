
***
### 功能描述

会员卡查询

### API信息

#### URL:`/bims/m/memberCards/s?s_orgId=3&s_dispatchType=true&s_type=1688`   
#### method:`POST`

### req
```
s_orgId:登陆后返回的orgid
s_dispatchType: 分配状态（true已分配，false未分配）
s_type: 会员卡类型
```
### resp
```
{
    "status": "success",
    "data": [
        {
            "id": 16,
            "no": "V1.011",
            "type": "1688",
            "serviceName": "服务商1-1",
            "storeName": "服务商1",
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
            "teacherName": null,
            "joinDate": 0
        }
    ],
    "pageable": {
        "totalElements": 1,
        "numberOfElements": 1,
        "totalPages": 1,
        "number": 0,
        "first": true,
        "last": true,
        "size": 20,
        "toNumber": 1,
        "fromNumber": 1
    }
}
```