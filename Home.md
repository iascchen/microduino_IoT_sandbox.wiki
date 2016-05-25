# Welcome to the microduino_IoT_sandbox wiki!

我们打算实现一个 Microduino IoT 沙盘。

## Wifi网络连接

* 支持 SmartConfig 设置 Wifi 连接方式
* 断电重启后参数不受影响。

### SmartConfig状态进入

长按触碰开关 5s ，可以进入 Device Reset 过程，执行 SmartConfig。

SmartConfig 配置完成之后能够获得以下信息：

* wifi_ssid
* wifi_password
* device_id （Server端创建） 
* device_secret_token（Server端创建） 

## Server 与 Device 的通讯协议

Device 接收到 Server 发来的控制消息，产生相应的反馈。与 Server 通讯可以使用 MQTT 或 WebSocket 实现。

### Device 状态上传

* 设备端状态上传：向Server发送数据状态JSON消息 ｛device_id："%device_id%"， ％data_name％:"％data_value％"｝。

** 注意：** 由于是Demo，每隔1s检查一次。如果发生状态变化，及时向Server发送数据状态；如果状态无变化，每 10s 向Server发送JSON消息。

### Server 端控制下行

所有下行指令均需要带token，供 Device 端比对确认。

* 设备数据状态查询：Server 向 设备发送 JSON 消息 ｛cmd:"cs"，token:"%device_secret_token%"｝, 强制设备端向Server发起一次设备端状态上传。

* 控制命令：Server 向 设备发送 JSON 消息 ｛cmd:"cm", token:"%device_secret_token%"， "％control_name％": "%control_value%", ...｝

* 控制命令查询：Server 向 设备发送 JSON 消息 ｛cmd:"cq"，token:"%device_secret_token%"｝, 设备端向Server发送JSON消息 ｛device_id："%device_id%", cmd:"cq"，controls: [{ name:"％control_name％", type:"%control_data_type%"}，｛。。。｝] ｝。 control_data_type 如： “String”，“Number” 等。

* 更新 device_secret_token ：Server 向 设备发送 JSON 消息 ｛cmd:"rt", token:"%device_secret_token%"，new_tokenew_device_secret_token%"｝，Device 收到后，需要 Server 回复 ｛device_id："%device_id%"，cmd:"rt"，tokenew_device_secret_token%"｝。

缩略语

* cq 是 Command Query 的简写。
* cs 是 Current Status 的简写。
* cm 是 Control Message 的简写。
* rt 是 Reset Token 的简写。

## Details Requirements

### Tasks 

* [ ] 智能车位 
* [ ] 智能门锁 
* [ ] 智能窗户 
* [ ] 智能安防报警器
* [ ] 智能遥控器 
* [ ] 智能插座 

* [ ] 智能车位 

### 智能车位 

采用 光线传感器 实现。

* 当车位被占用时（光线值小于阈值），状态： using = true。
* 当车位被空出时（光线值大于阈值），状态： using = false。

每隔1s检查一次。如果发生状态变化，及时向Server发送数据状态；如果状态无变化，每 10s 向Server发送JSON消息。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， using:"true"｝

此设备不需支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： ｛device_id："%device_id%", cmd:"cq"，controls: [] ｝ 即可。

### 智能门锁

使用 NFC 传感器、舵机、霍尔传感器、磁铁 实现。

* 当 nfc 靠近时，驱动舵机开门。10s之后自动关门。
* 利用霍尔传感器和磁铁感应门窗的关闭与否，修改状态： opening = false 或 opening = true。

每隔1s检查一次。如果 open 发生状态变化，及时向Server发送数据状态；如果状态无变化，每 10s 向Server发送JSON消息。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， opening:"true／false"｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 

        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"open", type:"boolean"}
            ] ｝ 。

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， open: "true／false" ｝, 根据 Device 状态，确定是否驱动舵机开关门。

### 智能窗户

使用 舵机、霍尔传感器、磁铁 实现。行为与智能门锁基本一致。

* 利用霍尔传感器和磁铁感应门窗的关闭与否，修改状态： opening = false 或 opening = true。

每隔1s检查一次。如果 open 发生状态变化，及时向Server发送数据状态；如果状态无变化，每 10s 向Server发送JSON消息。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， opening:"true／false"｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"open", type:"boolean"}
            ] ｝

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， open: "true／false" ｝, 根据 Device 当前状态，确定是否驱动舵机开关窗。

### 智能安防报警器

使用 PIR 传感器、蜂鸣器 实现。

* 安防设备，每隔10s向云端报告当前安防状态。

        ｛device_id："%device_id%"，enabled:"true／false"｝

* 云端控制安防启停。例如，当智能车位为空时，自动认为处于主人离家状态、云端自动启动安防。

    * 安防启动时，PIR 发现有红外运动时，蜂鸣器鸣响告警10s。向 Server 告警。Server向手机告警。
    * 安防启动时，智能门锁发现门开时，Server 驱动 蜂鸣器 鸣响告警10s。Server向手机告警。
    * 安防启动时，智能窗户发现窗开时，Server 驱动 蜂鸣器 鸣响告警10s。Server向手机告警。

    设备端报警上传目前仅有 PIR ：

        ｛device_id："%device_id%"，warning:"PIR"｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"enable", type:"boolean"}， 
            { name:"warn", type:"boolean"}
            ] ｝

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， enable: "true／false" ｝, 根据 enable 值，启停安防。

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， warn: "true／false" ｝, 根据 warn 值，驱动 蜂鸣器 鸣响告警10s。

### 智能红外遥控器

使用 红外发射 实现。模拟与老旧设备操控场景。打开一个小冰箱。

可以接受云端控制。
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"send", type:"number"}
            ] ｝
            
* 此设备无本地状态数据上传云端。接收到｛cmd:"cs"，token:"%device_secret_token%"｝时，不回应即可

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， send: "1/2/3/4／。。。" ｝, 根据 send 值，发射对应编号的红外信号。

### 智能插座

使用 继电器 实现。模拟与老旧设备操控场景。打开一个小风扇。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， powered:"true／false"｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"power", type:"boolean"}
            ] ｝

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， power: "true／false" ｝, 根据 power 值，通断继电器。

### 智能彩虹灯

使用 彩色LED、声音传感器（Mic）、光线传感器 实现。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， mode:"MO/MF/MR/MV#ffffff/MC#ffffff／ML#ffffff"｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"mode", type:"String"}
            ] ｝

* 当收到 ｛cmd:"cm", token:"%device_secret_token%"， mode: "MO/MF/MR/MV#ffffff/MC#ffffff／ML#ffffff#threadhold" ｝, 根据 mode 值，设置颜色。MO：OFF，MF：Flash，MR：MRainbow，MV：Voice＃颜色值，MC：Color＃颜色值，ML：Light#颜色值#光强阈值。

### 室内气象站

使用 温湿度、光线、气压、雾霾、有害气体、GPS 传感器实现。

设备端状态上传的例子 ：

    ｛device_id："%device_id%"， temperature：“”，humity:"", lightness:"", pm:"" , posion："" ，gps：“” ｝
    
此设备支持 Server 端控制。

* 接收到｛cmd:"cq"，token:"%device_secret_token%"｝时，返回： 
    
        ｛device_id："%device_id%", cmd:"cq"，controls: [
            { name:"setting", type:"Json"}
            ] ｝
