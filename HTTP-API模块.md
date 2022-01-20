# 认证方式
对外API接口，HTTP API 使用 Basic 认证 (opens new window)方式，id 和 password 须分别填写 AppID 和 AppSecret。 默认的 AppID 和 AppSecret 是：mmq/aaaaaa。使用需要在【模块】菜单中找到HTTP API模块，启用即可，如需修改 AppID 和 AppSecret，点击编辑修改即可。

# 返回响应码
| 响应码 | 说明 | 
| ------ | ------ | 
| 102 | 未知错误 |
| 200 | 正常 |
| 401 | 没有权限 |

# 获得在线客户端接口
## GET /v1/api/clients
返回集群下所有客户端的信息，支持分页
**查询参数**
| 名称 | 类型 | 是否必填 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ | ------ | 
| pageNo | int | 是 | 无 | 页码 |
| pageSize | int | 是 | 无 | 数据条数 |
# 踢出客户端接口