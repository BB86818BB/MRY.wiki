
***
### 功能描述

我的加盟商查询接口。

### API信息

#### URL:/bims/m/organizations/{id}/children/page?s_name=宏斌激光&sort=id,desc&page=0&size=10
#### method:`GET`

### req
```
id: 登陆后返回的orgids中的值（目前返回的orgids只会有一个，不会存在多个情况）
page: 0 第几页（必填）
size:10 每页显示条数（必填）
sort：id,desc 默认排序规则（必填）
s_name: //服务商名称
```
### resp
```
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "name": "服务商1",
            "title": "服务商1",
            "logoStorageRecordId": null,
            "leader": "张三",
            "parentId": 1,
            "parentName": "鸿宾极光",
            "childrenCount": 4,
            "memberCount": 0,
            "status": "PASS",
            "flag": true,
            "enabled": true,
            "telephone": "13100001111",
            "address": "北京大前门",
            "teacherId": 0,
            "teacherName": null,
            "master": null,
            "masterPhone": null
        },
        {
            "id": 6,
            "name": "1233333",
            "title": "1233333",
            "logoStorageRecordId": null,
            "leader": "1233333",
            "parentId": 2,
            "parentName": "服务商1",
            "childrenCount": 0,
            "memberCount": 0,
            "status": "WAITING",
            "flag": false,
            "enabled": true,
            "telephone": "13312345678",
            "address": "1233333",
            "teacherId": 0,
            "teacherName": null,
            "master": "123333",
            "masterPhone": "13312345678"
        },
        {
            "id": 5,
            "name": "1234567",
            "title": "1234567",
            "logoStorageRecordId": null,
            "leader": "1234567",
            "parentId": 2,
            "parentName": "服务商1",
            "childrenCount": 0,
            "memberCount": 0,
            "status": "WAITING",
            "flag": true,
            "enabled": true,
            "telephone": "13312345678",
            "address": "1234567",
            "teacherId": 0,
            "teacherName": null,
            "master": null,
            "masterPhone": null
        },
        {
            "id": 4,
            "name": "服务商2",
            "title": "服务商2",
            "logoStorageRecordId": null,
            "leader": "李四",
            "parentId": 2,
            "parentName": "服务商1",
            "childrenCount": 0,
            "memberCount": 0,
            "status": "PASS",
            "flag": true,
            "enabled": true,
            "telephone": "13122223333",
            "address": "三环",
            "teacherId": 0,
            "teacherName": null,
            "master": null,
            "masterPhone": null
        },
        {
            "id": 3,
            "name": "加盟店1-1",
            "title": "加盟店1-1",
            "logoStorageRecordId": null,
            "leader": "大张三",
            "parentId": 2,
            "parentName": "服务商1",
            "childrenCount": 0,
            "memberCount": 0,
            "status": "PASS",
            "flag": false,
            "enabled": true,
            "telephone": "13111111111",
            "address": "北京市",
            "teacherId": 2,
            "teacherName": "咨询师1",
            "master": "张三",
            "masterPhone": "13111111111"
        }
    ],
    "pageable": {
        "totalElements": 5,
        "numberOfElements": 5,
        "totalPages": 1,
        "number": 0,
        "first": true,
        "last": true,
        "size": 10,
        "fromNumber": 1,
        "toNumber": 5
    }
}
```