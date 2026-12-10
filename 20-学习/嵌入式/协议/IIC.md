# 性质
IIC是半双工通信
同步通信

一般IIC设备使用4个引脚
SDA:数据线
SCL:时钟线
GND:地线
VCC:电源线

设备空闲时输出高阻态,防止对I2C总线干扰
高电平用高阻态表示
![[Pasted image 20261208223044.png]]

主从模式

总线协议
每个从机设备都有设备地址
多设备通信

需要将GPIO置为开漏输出




# 协议层

写:6

**数据读取**
当SCL线高电平时,SDA的数据有效
当SCL线低电平时,SDA的数据无效,此时SDA数据变化

**地址及数据方向**
地址一般7个位表示地址,加一个方向位刚好8位一个字节
0写
1读


# 标志位和函数
**EV事件**
`2C_IT_EVT` 是**事件中断总开关（ITEVTEN）**，区分于 ERR 错误中断、BUF 缓冲中断。同时库里面定义了一系列 `EVx` 作为通信状态码：

- EV5：起始信号已经发出（SB 置 1）
- EV6：地址发送成功、从机应答（ADDR）
- EV7：主机收到数据（RXNE）
- EV8 / EV8_2：主机发送数据寄存器空 / 数据移位完成（TXE / BTF）
- EV1～EV4：从机模式的地址匹配、收字节、发字节、检测到停止等

**公共基础函数：**

- `I2C_CheckEvent(I2Cx, EV)`：轮询等待该事件（返回 SUCCESS / ERROR）
- `I2C_SendData(I2Cx, val)`：写 DR 发送字节
- `I2C_ReceiveData(I2Cx)`：读 DR 取收到字节
- `I2C_Send7bitAddress(I2Cx, addr, dir)`：发送 7 位从地址 + R/W
- `I2C_GenerateSTART / I2C_GenerateSTOP`：产生起始、停止
- `I2C_AcknowledgeConfig`：开启 / 关闭 ACK
- `I2C_ITConfig`：开启 `ITEVTEN` 事件中断，在中断回调里判断 EV