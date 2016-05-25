# Welcome to the microduino_IoT_sandbox wiki!

we are going to implement some simple IoT senarios.

## Tasks 

* [] 智能车位 
* [] 智能车位 
* [] 智能车位 
* [] 智能车位 
* [] 智能车位 
* [] 智能车位 
* [] 智能车位 

## Server 与 Device 的通讯协议

Device 接收到 Server 发来的控制消息，产生相应的反馈：

### Device 状态上传

* 设备端状态上传：每隔1s检查一次，如果发生状态变化，及时向Server发送数据状态JSON消息 ｛device_id="%device_id%"， using:"％status％"｝；如果发生状态无变化，每 60s 向Server发送JSON消息。

### Server 端控制下行

与 Server 通讯可以使用 MQTT 或 WebSocket 实现。
* 控制命令查询：Server 向 设备发送 JSON 消息 ｛cmd:"cq"｝, 设备端向Server发送JSON消息 ｛device_id="%device_id%", controls: [{ name:"％control_name％", type:"%control_data_type%"}，｛。。。｝] ｝。 control_data_type 如： “String”，“Number” 等。
* 设备数据状态查询：Server 向 设备发送 JSON 消息 ｛cmd:"cs"｝, 强制设备端向Server发送数据状态JSON消息 ｛device_id="%device_id%"， using:"％status％"｝。
* 控制命令查询：Server 向 设备发送 JSON 消息 ｛cmd:"cm", "％control_name％": "%control_value%", ...｝

缩略语

* cq 是 Command Query 的简写。
* cs 是 Current Status 的简写。
* cm 是 Control Message 的简写。

## Details Requirements

### 智能车位 

采用光纤传感器、wifi模块实现。

* 当车位被占用时（光线值小于阈值），状态： using = true。
* 当车位被空出时（光线值大于阈值），状态： using = false。

Wifi网络连接

* 支持 SmartConfig 设置 Wifi 连接方式，断电重启此参数不受影响。
* 

与 Serve 的交互协议，接收到 Server 发来的控制消息，产生相应的反馈：

* 设备端状态上传：每隔1s检查一次，如果发生状态变化，及时向Server发送数据状态JSON消息 ｛device_id="%device_id%"， using:"％status％"｝；如果发生状态无变化，每 60s 向Server发送JSON消息。
* 控制命令查询：Server 向 设备发送 JSON 消息 ｛cmd:"cq"｝, 设备端向Server发送JSON消息 ｛device_id="%device_id%", controls: [{ name:"％control_name％", type:"%control_data_type%"}，｛。。。｝] ｝。 control_data_type 如： “String”，“Number”等。
* 设备数据状态查询：Server 向 设备发送 JSON 消息 ｛cmd:"cs"｝, 强制设备端向Server发送数据状态JSON消息 ｛device_id="%device_id%"， using:"％status％"｝。
* 控制命令查询：Server 向 设备发送 JSON 消息 ｛cmd:"cm", "％control_name％": "%control_value%", ...｝






