服务器：ingcar.yunba.io:8082 

## 读取设备信息
```
curl 'http://ingcar.yunba.io:8082/api/devices?uniqueId=030078736212'
[{"id":1,"attributes":{},"groupId":0,"name":"030078736212","uniqueId":"030078736212","status":"online","lastUpdate":"2018-06-16T03:47:36.845+0000","positionId":668,"geofenceIds":[],"phone":null,"model":null,"contact":null,"category":null,"disabled":false,"currentJourneyId":0,"obdId":0,"obdBubiaoId":0,"vin":null}]%
```

* uniqueId: 锁 ID
* 返回值里的 "id"：内部 deviceId

## 读取设备状态

```
curl 'http://ingcar.yunba.io:8082/api/position?deviceId=1'
[{"altitude":31.0,"latitude":22.522105922580742,"accuracy":0.0,"deviceTime":"2018-06-16 11:35:31","journeyId":0,"type":"","deviceId":1,"speed":0.0,"valid":false,"protocol":"huabao","outdated":false,"additionalInfo":{"fuel":0.0,"lockOnTimes":1,"lockPassword":"","electricity":227,"overSpeedAlarm":"","deviceId":1,"runtimeAlarm":"","signalStatus":"","speed":0.0,"voltage":0.0,"areaAlarm":"","lockStatus":"","gnssNumber":6,"communiStatus":0,"wirelessStrength":21,"kilometer":0.0,"ioStatus":"","id":668},"additionalInfoId":668,"course":322.0,"serverTime":"2018-06-16 11:35:34","id":668,"ignition":false,"longitude":113.9281759268882,"address":"","obdId":0,"fixTime":"2018-06-16 11:35:31","obdBubiaoId":0,"feul":0.0,"attributes":{"ignition":false,"distance":0.0,"totalDistance":22.98,"motion":false}}]
```

* ignition: false - 锁关闭; true - 锁打开

## 开锁

```
 curl -H 'Content-type:application/json' -X POST -d '{"deviceId":"19","type":"CarLock_close"}' 'http://ingcar.yunba.io:8082/api/commands/send'

{"id":0,"attributes":{},"deviceId":19,"type":"CarLock_close","textChannel":false,"description":null}
```

成功返回200以及命令内容

## 开锁命令（备用）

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
