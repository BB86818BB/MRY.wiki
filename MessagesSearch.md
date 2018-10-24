
***
### 功能描述

登陆APP后首先刷新消息接口，有未读消息强制弹出，阅读后才能进入首页

### API信息

#### URL:`/bims/m/systemMessages/s?page=0&size=10&sort=id,desc&s_userId=?&s_flag=0&s_type=BUSINESS`
#### method:`POST`

### req
```
s_flag:登陆后首页弹的未读消息，默认传0
s_userId：登陆后返回的的id（必填）
s_type:消息类型（系统消息（SYSTEM），业务消息（BUSINESS））
page: 0 第几页（必填）
size:10 每页显示条数（必填）
sort：id,desc 默认排序规则（必填）
```
### resp
```
{
    "status": "success",
    "data": [
        {
            "id": 2,  //主键id
            "clientUserName": "123123", //
            "title": "test123123",  //标题
            "content": "afadfafadfadfadfadfa", //内容
            "flag": true,  //已读标识true已读/false未读
            "messageType": null,
            "organizationName": "服务商1",  //组织名称
            "sendDate": 1539761465000,  //发送时间
            "sendUser": "平台超级管理员"  //发送人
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
        "fromNumber": 1,
        "toNumber": 1
    }
}
```