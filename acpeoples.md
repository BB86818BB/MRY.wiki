##  查询指定加盟店的指定的活动参加过的人员


### 接口描述 

![复诊待处理记录](https://github.com/BB86818BB/MRY/blob/master/%E5%8A%A0%E7%9B%9F%E5%BA%97%E6%8C%87%E5%AE%9A%E6%B4%BB%E5%8A%A8%E5%8F%82%E5%8A%A0%E4%BA%BA.png)

### 接口URL
http://127.0.0.1:5841/bims/m/activitys/acpeoples/{orgId}/{activityId}      如果是type0 活动
http://127.0.0.1:5841/bims/m/activitys/treatPeoples/{orgId}/{activityId}     如果是type1 首诊
http://127.0.0.1:5841/bims/m/activitys/sectreatPeoples/{orgId}/{activityId}   如果是type2 复诊

### get
### 数据参数

```json
{
		"orgId": 1,
		"activityId": "1"
		
	}
```

|字段        | 区分 | 类型  | 说明|
|:-- | :-- | :-- | :--|
|orgId     | 必选| 字符串  | 加盟店id|    
|activityId     | 必选| 字符串  | 活动id|    


### 返回成功参数

```json
{
	"status": "success",
	"data": [{
		"id": 1,
		"no": "999",
		"type": null,
		"name": "www",
		"serviceName": "鸿宾极光",
		"organizationName": null,
		"gender": "MALE",
		"cardStatus": null,
		"year": null,
		"activityId": null,
		"activityName": "大连活动2",
		"checker": null,
		"checkState": null,
		"refuseReason": null,
		"checkTime": null,
		"signInState": null,
		"signInTime": null
	}]
}
```

### 返回参数
|字段        | 类型  | 说明|
|:-- | :--  | :--|  
|no     | 字符串  | 卡号|      
|name     | 字符串  | 姓名|    
|gender     | 字符串  | 性别|    
|cardStatus     | 字符串  | 卡状态|    
 


