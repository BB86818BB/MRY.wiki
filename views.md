***
### 功能描述

服务商首页图标，用于查看当前服务商下属加盟店的办卡情况。(该功能后台按照分页查询处理，主要目的是担心手机端界面不好调整，页面上需要多少个服务商的结果不可预知，所以可以通过分页动态调整)

### 功能图片

![服务商首页图表](https://github.com/BB86818BB/MRY/blob/master/%E6%9C%8D%E5%8A%A1%E5%95%86--%E9%A6%96%E9%A1%B5.png)

### API信息
#### `http://127.0.0.1:8888/bims//m/memberCards/searchHomePageData?page=0&size=10` 

#### `POST`

### 查询JSON

```
{
    "s_start":1540360972,
    "s_end":1514772061
}
```

### 查询参数介绍

| 参数名称   | 含义   | 类型  | 备注    |
| --------  | -----: | ----: | :----: |
| s_start   | 开始时间  | 时间戳  |       |
| s_end     | 结束时间  | 时间戳  |       |
| page      | 当前是第几页    | 数值   |       |
| size      | 每页显示多少条  | 数值   |       |

当日数据开始时间和结束时间分别取当天的0:0:0--23:59:59

当月数据开始时间和结束时间分别取本月1日的0:0:0--本月最后一天的23:59:59

当年数据开始时间和结束时间分别取本年1日的0:0:0--本年12月31日的23:59:59

### 返回JSON
```
{
    "status":"success",
    "data":[
        {
            "organizationId":1,
            "organizationName":"A加盟店",
            "numberOf":126
        },
        {
            "organizationId":2,
            "organizationName":"B加盟店",
            "numberOf":160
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

### 返回参数介绍

| 参数名称   | 含义   | 类型  | 备注    |
| --------  | -----: | ----: | :----: |
| organizationId    | 加盟店ID     | 数值   |       |
| organizationName  | 加盟店名称   | 字符  |       |
| numberOf          | 办卡数量     | 数值  |       |
