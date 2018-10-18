
***
### 功能描述

新增服务商接口

### API信息

#### URL:`/bims/m/organizations/{id}`  id：登陆后返回的组织id
#### method:`POST`

### req
```
{
	"name": "服务商名称",    //服务商名称（必填）
	"address": "test地址",  //地址（必填）
	"flag": 1,  //新增服务商写死flag=1 （必填）
	"leader": "ct2123",  //联系人（必填）
	"telephone": "13100001111" //联系电话（必填）
        "title":"11111111111111111111" //简介
}
```
### resp
```
 {
    "status": "success",
    "data": {
        "id": 13,
        "name": "服务商名称",
        "title": "服务商名称",
        "logoStorageRecordId": null,
        "leader": "ct2123",
        "parentId": 9,
        "parentName": "服务商1-1",
        "childrenCount": 0,
        "memberCount": 0,
        "status": null,
        "flag": true,
        "enabled": false,
        "telephone": "13100001111",
        "address": "test地址",
        "teacherId": 0,
        "teacherName": null,
        "master": null,
        "masterPhone": null,
        "introduction": null,
        "fax": null,
        "postcode": null,
        "activitys": []
    }
}
```