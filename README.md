# 基于Python的校园网络流量监控与异常检测系统设计与实现

> 毕业设计项目 · 26 毕设 · 编号 —

针对中小学校园网流量监控滞后、异常行为识别困难的问题，设计并实现了一个基于Python的网络流量监控与异常检测系统。系统以Scapy进行流量采集与解析，通过Socket.IO实现前后端实时交互，利用Pandas完成数据处理，并采用随机森林模型对离线样本进行异常识别。系统实现了流量监控、协议分析、数据看板、异常检测、告警响应、入侵防御和参数配置等功能。测试结果表明，系统运行稳定，能较好地满足校园网络流量监测与异常识别的需求。

## 功能概览

| 模块 | 主要内容 |
| --- | --- |
| 用户端（Web 页面） | 数据展示、查询检索、图表可视化与业务交互等 |
| 服务端 | 业务接口、登录鉴权与数据持久化 |
| 配套资料 | 毕业论文、开题报告、答辩 PPT、源码、数据库脚本与演示视频（本地保存） |

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 / 数据处理 | Python |

## 界面截图

| 界面截图 01 | contact | frame 000 home |
| :---: | :---: | :---: |
| ![界面截图 01](screenshots/01.jpg) | ![contact](screenshots/02.jpg) | ![frame 000 home](screenshots/03.jpg) |

| frame 008 dashbo | frame 024 unknow | frame 032 monito |
| :---: | :---: | :---: |
| ![frame 008 dashbo](screenshots/04.jpg) | ![frame 024 unknow](screenshots/05.jpg) | ![frame 032 monito](screenshots/06.jpg) |

| 界面截图 07 | frame 048 unknow | frame 056 logs |
| :---: | :---: | :---: |
| ![界面截图 07](screenshots/07.jpg) | ![frame 048 unknow](screenshots/08.jpg) | ![frame 056 logs](screenshots/09.jpg) |

## 目录结构

```text
26bishe-x-ji-yu-python-de-xiao-yuan-wang-luo-liu-liang/
├── README.md                # 项目说明文档
└── screenshots/             # 系统运行截图（9 张）
    ├── 01.jpg               # 界面截图 01
    ├── 02.jpg               # contact
    ├── 03.jpg               # frame 000 home
    ├── 04.jpg               # frame 008 dashbo
    ├── 05.jpg               # frame 024 unknow
    ├── 06.jpg               # frame 032 monito
    ├── 07.jpg               # 界面截图 07
    ├── 08.jpg               # frame 048 unknow
    └── 09.jpg               # frame 056 logs
```

## 联系与咨询

需要完整毕业设计资料（源码、论文、答辩 PPT、演示视频）或相关定制开发，欢迎联系微信：**ykw5771323**（添加请备注「毕设」）。

## 说明

- 本仓库仅用于展示项目说明与界面截图，完整的源码、论文、PPT 与演示视频保存在本地资料中，未在此公开。
- 项目资料包括：毕业论文、开题报告、答辩 PPT、项目源码、数据库脚本与演示视频。
