
***
### 功能描述

返回当前咨询师，待审核的活动、首诊、复诊报名记录数汇总

### 功能图片

![复诊待处理记录](https://github.com/BB86818BB/MRY/blob/master/%E5%92%A8%E8%AF%A2%E5%B8%88--%E5%A4%8D%E8%AF%8A%E5%BE%85%E5%A4%84%E7%90%86%E8%AE%B0%E5%BD%95.png)

### API信息
#### `http://127.0.0.1:8888/bims/m/activitys/s/count`     活动
#### `http://127.0.0.1:8888/bims/m/treatReports/s/count`     首诊
#### `http://127.0.0.1:8888/bims/m/secTreatReports/s/count`   复诊
#### `GET`

### 返回JSON
{

    "status": "success",

    "data": 0

}
### 返回参数介绍

| 参数名称   | 含义   | 类型  | 备注    |
| --------  | -----: | ----: | :----: |
| status    | 状态    | 字符   |       |
| data      | 返回结果 | 数值  |       |