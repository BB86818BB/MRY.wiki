
***
### 功能描述

返回当前加盟店参加的活动列表

### 功能图片

![复诊待处理记录](https://github.com/BB86818BB/MRY/blob/master/%E6%9F%A5%E8%AF%A2%E5%8A%A0%E7%9B%9F%E5%BA%97%E6%B4%BB%E5%8A%A8%E4%BF%A1%E6%81%AF.png)

### API信息

#### `http://127.0.0.1:8888/bims/m/activitys/org/{orgId}`
#### `GET`

### 传入参数介绍

| 参数名称   | 含义   | 类型  | 备注    |
| --------  | -----: | ----: | :----: |
| orgId    | 加盟店id    | 字符   |       |

### 返回JSON
{

    "status": "success",

    "data": [
        {
            "id": 1,
            "title": "大连活动2",
            "type": "0",
            "start": 1537194994000,
            "end": 1537194994000,
            "appointmentTime": 1537194994000,
            "address": "大连",
            "content": "大声道撒多撒大所撒多",
            "peoples": 1,
           "activityId": 1,
            "orgId": 1,
            "orgName": "鸿宾极光",
            "orgAdress": null,
            "orgDescription": null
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
### 返回参数介绍

| 参数名称   | 含义   | 类型  | 备注    |
| --------  | -----: | ----: | :----: |
| status    | 状态    | 字符   |       |
| title      | 活动名称 | 字符  |       |
| type      | 活动类型 | 字符  |  0活动1首诊2复诊     |
| start      | 活动开始时间 | 字符  |       |
| content      | 活动详情 | 字符  |       |
| peoples      | 活动人数 | 字符  |       |
| orgName      | 加盟店名称 | 字符  |   为了页面头显示取list（0）就可以了    |
| orgAdress      | 加盟店地址 | 字符  |       |
| orgDescription      | 加盟店简介 | 字符  |       |
