#### login

| 功能说明 | 账户登录操作                                   |
| ---- | ---------------------------------------- |
| 方法定义 | void login(String account, String password, Object tag, FutureListener listener) |
| 参数说明 | account :账户名称; password:账户密码; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | UserResponse                             |
| 返回类型 | UserBean(包含在FutureResult的Attach对象中)      |



#### getCurrentUserInfo

| 功能说明 | 获取当前的用户信息                                |
| ---- | ---------------------------------------- |
| 方法定义 | void getCurrentUserInfo(Object tag, FutureListener listener) |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | UserResponse                             |
| 返回类型 | UserBean(包含在FutureResult的Attach对象中)      |



#### modifyUserInfo

| 功能说明 | 修改用户信息                                   |
| ---- | ---------------------------------------- |
| 方法定义 | void modifyUserInfo(long userId, String loginName, String userName,<br> String officePhone, Object tag, FutureListener listener); |
| 参数说明 | userId:用户ID; loginName:用户登录名称; userName:用户显示名称; officePhone:办公电话;<br>tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | UserResponse                             |
| 返回类型 | UserBean(包含在FutureResult的Attach对象中)      |





#### getAlertByPage

| 功能说明 | 获取不同级别的警告数据                              |
| ---- | ---------------------------------------- |
| 方法定义 | void getAlertByPage(int start, int pageSize, String severities, String states, Object tag, FutureListener listener); |
| 参数说明 | start:分页的起始位置; pageSize:分页的大小;severities:告警的严重性(1:警告;2:次要;3:重要;4:严重);<br>states:告警的状态(0:新产生;5:已确认;10:处理中;20:已解决;30:已忽略);tag:网络请求TAG标记; listener:回调操作; |
| 举例说明 | severities="1,2,3,4";states= "0,5,10,20" |
| 解析对象 | AlertListResponse                        |
| 返回类型 | AlertListBean(包含在FutureResult的Attach对象中) |



#### getDevicesByConditionWithPage

| 功能说明 | 获取设备信息(分页)                               |
| ---- | ---------------------------------------- |
| 方法定义 | void getDevicesByConditionWithPage(int start, int pageSize, Object tag, FutureListener listener); |
| 参数说明 | start:分页的起始位置; pageSize:分页的大小; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | AlertListResponse                        |
| 返回类型 | AlertListBean(包含在FutureResult的Attach对象中) |



#### getAllDevicesByCondition

| 功能说明 | 通过条件筛选获取所有的设备信息                          |
| ---- | ---------------------------------------- |
| 方法定义 | getAllDevicesByCondition(BaseParams params, Object tag, FutureListener listener); |
| 参数说明 | params:开放式参数配置; tag:网络请求TAG标记; listener:回调操作; |
| 举例说明 | params.toJson()= [{},{"start":0,"length":10,"sort":"createTime","sortType":"desc","statCount":true}] |
| 解析对象 | AlertListResponse                        |
| 返回类型 | AlertListBean(包含在FutureResult的Attach对象中) |



#### getAllDevices

| 功能说明 | 获取所有的设备信息                                |
| ---- | ---------------------------------------- |
| 方法定义 | getAllDevices(String domainPath, Object tag,FutureListener listener); |
| 参数说明 | domainPath;域路径; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | AlertListResponse                        |
| 返回类型 | AlertListBean(包含在FutureResult的Attach对象中) |



#### getCustomerById

| 功能说明 | 通过id来获取客户的信息                             |
| ---- | ---------------------------------------- |
| 方法定义 | getCustomerById(String customerId, Object tag, FutureListener listener); |
| 参数说明 | customerId:客户ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | CustomerReponse                          |
| 返回类型 | CustomerBean(包含在FutureResult的Attach对象中)  |



#### getAllCustomerInfoList

| 功能说明 | 获取所有的客户信息                                |
| ---- | ---------------------------------------- |
| 方法定义 | getAllCustomerInfoList(Object tag,FutureListener listener); |
| 参数说明 | alertId:告警ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | CustomerListResponse                     |
| 返回类型 | List<CustomerBean>(包含在FutureResult的Attach对象中) |



#### sendAlertRecoverAction

| 功能说明 | 关闭告警                                     |
| ---- | ---------------------------------------- |
| 方法定义 | sendAlertRecoverAction(String alertId, Object tag, FutureListener listener); |
| 参数说明 | alertId:告警ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | AlertActionResponse                      |
| 返回类型 | AlertActionBean(包含在FutureResult的Attach对象中) |



#### sendAlertClaimAction

| 功能说明 | 确认警告                                     |
| ---- | ---------------------------------------- |
| 方法定义 | sendAlertClaimAction(String alertId, Object tag, FutureListener listener); |
| 参数说明 | alertId:告警ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | AlertActionResponse                      |
| 返回类型 | AlertActionBean(包含在FutureResult的Attach对象中) |



#### deviceActivateGateway

| 功能说明 | 启用设备                                     |
| ---- | ---------------------------------------- |
| 方法定义 | deviceActivateGateway(String deviceId, Object tag, FutureListener listener); |
| 参数说明 | deviceId:设备ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | DeviceResponse                           |
| 返回类型 | DeviceBean(包含在FutureResult的Attach对象中)    |



#### deviceDeactivateGateway

| 功能说明 | 停用设备                                     |
| ---- | ---------------------------------------- |
| 方法定义 | deviceDeactivateGateway(String deviceId, Object tag, FutureListener listener); |
| 参数说明 | deviceId:设备ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | DeviceResponse                           |
| 返回类型 | DeviceBean(包含在FutureResult的Attach对象中)    |



#### findProjectsByCondition

| 功能说明 | 通过条件配置查找项目信息                             |
| ---- | ---------------------------------------- |
| 方法定义 | findProjectsByCondition(BaseParams params, Object tag, FutureListener listener); |
| 参数说明 | params:开放式的请求参数配置;tag:网络请求TAG标记; listener:回调操作; |
| 举例说明 | params.toJson()="{\"customerId\":\"45845255441\"}" |
| 解析对象 | ProjectListBean                          |
| 返回类型 | List<ProjectBean>(包含在FutureResult的Attach对象中) |



#### findProjectsByCustomerId

| 功能说明 | 通过客户ID查找项目信息                             |
| ---- | ---------------------------------------- |
| 方法定义 | findProjectsByCustomerId(String customerId, Object tag, FutureListener listener); |
| 参数说明 | customerId:客户ID; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | ProjectListResponse                      |
| 返回类型 | List<ProjectBean>(包含在FutureResult的Attach对象中) |



#### findTicketsByCondition

| 功能说明 | 通过条件筛选查找工单列表                             |
| ---- | ---------------------------------------- |
| 方法定义 | findTicketsByCondition(BaseParams params, Object tag, FutureListener listener); |
| 参数说明 | params:开放式的请求参数配置; tag:网络请求TAG标记; listener:回调操作; |
| 举例说明 | params.toJson()=“[{\"status\": 100}]”    |
| 解析对象 | ProjectListResponse                      |
| 返回类型 | List<ProjectBean>(包含在FutureResult的Attach对象中) |



| 功能说明 | 通过工单状态查找工单列表                             |
| ---- | ---------------------------------------- |
| 方法定义 | findTicketsByCondition(int status, Object tag, FutureListener listener); |
| 参数说明 | status:工单状态; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | ProjectListResponse                      |
| 返回类型 | List<ProjectBean>(包含在FutureResult的Attach对象中) |



#### getTicketCategorys

| 功能说明 | 获取到工单流程                                  |
| ---- | ---------------------------------------- |
| 方法定义 | getTicketCategorys(Object tag, FutureListener listener); |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | TicketCategoryReponse                    |
| 返回类型 | List<TicketCategoryBean>(包含在FutureResult的Attach对象中) |



#### getByTicketNo

| 功能说明 | 获取工单详情                                   |
| ---- | ---------------------------------------- |
| 方法定义 | getByTicketNo(long ticketNo, Object tag, FutureListener listener); |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | TicketDetailResponse                     |
| 返回类型 | List<TicketDetailBean>(包含在FutureResult的Attach对象中) |



#### getKpiValueList

| 功能说明 | 获取系统各级别KPI/KQI数据                         |
| ---- | ---------------------------------------- |
| 方法定义 | getKpiValueList(BaseParams kpiQueryModel, Object tag,FutureListener listener); |
| 参数说明 | kpiQueryModel:开放式的请求参数配置;tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | KpiValueListResponse                     |
| 返回类型 | List<KpiValueBean>(包含在FutureResult的Attach对象中) |



#### getModelByIds

| 功能说明 | 通过模型IDS列表获取模型                            |
| ---- | ---------------------------------------- |
| 方法定义 | getModelByIds(List<String> ids, Object tag,FutureListener listener); |
| 参数说明 | ids:模型id列表; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | ModelListResponse                        |
| 返回类型 | List<ModelBean>(包含在FutureResult的Attach对象中) |



#### getKpisByModelId

| 功能说明 | 通过模型ID列表获取模型KPIS                         |
| ---- | ---------------------------------------- |
| 方法定义 | void getKpisByModelId(String modeId, Object tag, FutureListener listener); |
| 参数说明 | modeId:模型id; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | KpiListResponse                          |
| 返回类型 | KpiBean(包含在FutureResult的Attach对象中)       |



#### getAttrsByModelId

| 功能说明 | 通过模型ID列表获取模型属性定义                         |
| ---- | ---------------------------------------- |
| 方法定义 | void getAttrsByModelId(String modeId, Object tag, FutureListener listener); |
| 参数说明 | modeId:模型id; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | AttrListResponse                         |
| 返回类型 | List<AttrBean>(包含在FutureResult的Attach对象中) |



#### getAllUnits

| 功能说明 | 获得系统内单位的定义                               |
| ---- | ---------------------------------------- |
| 方法定义 | void getAllUnits(Object tag, FutureListener listener); |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | UnitListResponse                         |
| 返回类型 | List<UnitBean>(包含在FutureResult的Attach对象中) |



#### getConfigsByGroupName

| 功能说明 | 根据配置组名获得配置信息                             |
| ---- | ---------------------------------------- |
| 方法定义 | getConfigsByGroupName(String groupName, Object tag, FutureListener listener); |
| 参数说明 | groupName:配置组名; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | ConfigurationListResponse                |
| 返回类型 | List<ConfigurationBean>(包含在FutureResult的Attach对象中) |



#### getDomainsByFilter

| 功能说明 | 获取资源域                                    |
| ---- | ---------------------------------------- |
| 方法定义 | void getDomainsByFilter(BaseParams params, Object tag, FutureListener listener); |
| 参数说明 | params:请求参数配置; tag:网络请求TAG标记; listener:回调操作; |
| 解析对象 | DomainListResponse                       |
| 返回类型 | List<DomainBean>(包含在FutureResult的Attach对象中) |



#### getLatestMessage

| 功能说明 | 获取最新的未读消息                                |
| ---- | ---------------------------------------- |
| 方法定义 | getLatestMessage(Object tag, FutureListener listener); |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | MessageListResponse                      |
| 返回类型 | List<MessageWrapperBean>(包含在FutureResult的Attach对象中) |



#### getAllMessageList

| 功能说明 | 获取全部消息列表                                 |
| ---- | ---------------------------------------- |
| 方法定义 | getAllMessageList(Object tag, FutureListener listener); |
| 参数说明 | tag:网络请求TAG标记; listener:回调操作;            |
| 解析对象 | MessageListResponse                      |
| 返回类型 | List&lt;MessageWrapperBean&gt;(包含在FutureResult的Attach对象中) |



### 错误异常处理

1、Session过期，需要重新登录错误

当请求返回的code=10020时，SDK会进行 错误处理，会发出Action=com.yuplus.cloudsdk.future.Action.LOGIN_AGAIN_ACTION的广播，需要重新登录的话，可在广播中接收这个Action或者在FutureListener的onFailure()中进行处理。