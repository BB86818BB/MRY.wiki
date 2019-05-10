### 功能描述

查询当前加盟店下，参加过的复诊的活动信息。点击活动信息进入活动详情页，进入活动详情页API请参照
[加盟店复诊详情](https://github.com/BB86818BB/MRY/wiki/%E5%8A%A0%E7%9B%9F%E5%BA%97-%E5%A4%8D%E8%AF%8A%E8%AF%A6%E6%83%85)

### 功能图片

![我的查询复诊信息](https://github.com/BB86818BB/MRY/blob/master/%E5%8A%A0%E7%9B%9F%E5%BA%97App-%E6%9F%A5%E8%AF%A2%E6%88%91%E7%9A%84%E6%B4%BB%E5%8A%A8%E9%A6%96%E8%AF%8A%E5%A4%8D%E8%AF%8A.png)

### API信息

#### `http://127.0.0.1:5841/bims/m/secTreatReports/s/organization/bySecTreat`
 
### `post`

### 过滤条件 放在url上
|字段        | 区分 | 类型  | 说明|
|:-- | :-- | :-- | :--|
|isClose     | 非必选| 布尔值  | 结束标志 true查询已结束的活动 false查询未结束的活动|
|designerId     | 非必选| long  | 下拉框选择的设计师id|

### 返回JSON

```
{
    "status":"success",
    "data":[
        {
            "secTreatId":1,
            "title":"复诊会",
            "content":"大叔大婶大所",
            "start":1537194994000,
            "end":1537194994000,
            "appointmentTime":1537194994000,
            "address":"大连",
            "peopleNum":111,
             "designerName":"新增的设计师名称",
             "time":"新增的预约就诊时间",
              "checkState":"新增的审核状态"
        }
    ],
    "pageable":{
        "totalElements":1,
        "numberOfElements":1,
        "totalPages":1,
        "number":0,
        "first":true,
        "last":true,
        "size":20,
        "toNumber":1,
        "fromNumber":1
    }
}
```

### 返回参数
|字段        | 类型  | 说明|
|:-- | :--  | :--|
|secTreatId     | 字符串  | 复诊记录ID |    
|title     | 字符串  | 名称|    
|content     | 字符串  | 简介|    
|start     | 字符串  | 开始时间|     
|appointmentTime     | 字符串  | 开始预约时间|    
|address     | 字符串  | 地址|    
|peopleNum     | 字符串  | 报名人数|    
|designerName      | 设计师名称  |字符串 |  新增
|time     | 预约就诊时间  | 字符串 |  新增    
|checkState      | 审核状态  |字符串 | 新增     
 
