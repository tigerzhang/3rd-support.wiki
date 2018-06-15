服务器：ingcar.yunba.io:8082 

## 开锁命令

**GET请求：** 

- ` api/commands/sendto `

**参数：** 

|参数|必须|类型|描述|
|:-------|:---|:-------|:-------|
| deviceId | 是 |string| uniqueId String |
| type | 是 |string| 命令，"CarLock_open" |

 **请求数据示例**

``` 
ingcar.yunba.io:8082/api/commands/sendto?deviceId=000020180614&type=CarLock_open
```

**返回**

成功下发返回HTTP 200状态；服务器成功接收但未能下发返回HTTP 202状态（可能设备未上线）设备连接后服务器自动补发。

命令判断成功后返回200，超时返回408。
