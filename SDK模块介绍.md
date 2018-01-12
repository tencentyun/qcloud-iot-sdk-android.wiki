# 设备端SDK模块详解

## 基础模块
- iot_core

## service（跨进程）模块
- iot_service，依赖基础模块 iot_core
- TXMqqtClient   ：Mqtt 远程客户端
- TXShadowClient ：Shadow 远程客户端

## 通信功能组件
- iot_core : com/qcloud/iot/mqtt

## 服务功能组件
- iot_core : com/qcloud/iot/shadow

## 示例程序
- app，依赖 iot_core、iot_service