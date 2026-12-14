# iot-final-group-2

WS63 小机房温湿度监测系统 · 物联网期末项目第二组

## 一、项目场景
在小型机房放置监测板，实时显示温湿度；温度偏高时按键点亮告警灯；
温湿度每 5 秒上传华为云 IoTDA 留痕。做到"读得到、按得动、传得上"。

## 二、三人分工与对应文件
| 成员 | 负责内容 | 上传文件 |
|---|---|---|
| 成员A（组长） | 温湿度采集与 OLED 显示 | sensor_oled.c |
| 成员B | 按键控制告警灯 | key_led.c |
| 成员C | 数据上云 | cloud_mqtt.c |
| 公共材料 | 方案、PPT、答辩问答 | 方案说明.pptx、答辩问答准备.docx |

## 三、硬件与平台
- 开发板：WS63 星闪开发板（LiteOS / fbb_ws63 SDK）
- 传感器：AHT20（I2C，地址 0x38）
- 显示屏：SSD1306 OLED（I2C，地址 0x3C）
- 云平台：华为云 IoTDA（MQTT）

## 四、三项功能与验收
1. **读得到**：AHT20 温湿度每 2 秒刷新显示在 OLED 上，超 28℃ 显示 ALARM；手捂传感器 5 秒内数字变化。
2. **按得动**：按一次 S1 告警灯亮、再按一次灭，20ms 消抖不误触，超温自动亮灯（加分项）。
3. **传得上**：WiFi + MQTT 每 5 秒上报 IoTDA，控制台"最新上报数据"与屏幕一致，断网自动重连。

## 五、上报报文格式
- 主题：`$oc/devices/{设备ID}/sys/properties/report`（平台固定）
- 服务与属性：service_id=Environment，temperature / humidity（与云端模型逐字一致）
- 报文示例：
  `{"services":[{"service_id":"Environment","properties":{"temperature":26.60,"humidity":45.90}}]}`
