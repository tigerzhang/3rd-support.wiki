
## 开锁命令

**POST请求：** 

- ` api/commands/send `

**参数：** 

|参数|必须|类型|描述|
|:-------|:---|:-------|:-------|
| deviceId | 是 |string| Id Int |
| type | 是 |string| 命令，"CarLock_open" |

 **请求数据示例**

``` 
  {
	"deviceId":5,
	"type":"CarLock_open",
	}
```

**返回**

成功下发返回HTTP 200状态；服务器成功接收但未能下发返回HTTP 202状态（可能设备未上线）设备连接后服务器自动补发。

命令判断成功后返回200，超时返回408，超时时间和判断刷新间隔在配置文件 `setup/default.xml`

```
    <entry key="Command.refreshInterval">200</entry> 
    <entry key="Command.timeout">2000</entry>
```
