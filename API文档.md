# API 接口文档

服务器运行在 `http://localhost:18790`，提供以下 REST API：

## 系统信息

```
GET /api/system
```

返回 Mac 实时系统状态：

| 字段 | 类型 | 说明 |
|------|------|------|
| cpu_usage | float | CPU 总使用率 |
| cpu_cores | [float] | 每个核心使用率 |
| memory_usage | float | 内存使用率 |
| memory_used | float | 已用内存(GB) |
| memory_total | float | 总内存(GB) |
| disk_usage | float | 磁盘使用率 |
| disk_used | float | 已用磁盘(GB) |
| disk_total | float | 总磁盘(GB) |
| network_download | float | 下载速度(byte/s) |
| network_upload | float | 上传速度(byte/s) |
| uptime | string | 运行时长 |
| hostname | string | 主机名 |
| os_version | string | 系统版本 |

## 进程列表

```
GET /api/processes
```

返回 CPU 占用 Top 10 的进程列表。

## 网络状态

```
GET /api/network
```

返回网络接口状态、连接数、网关、DNS 等信息。

## 网络历史

```
GET /api/network_history?period=hour
```

参数：
- `period=hour` — 最近1小时，每分钟一条
- `period=day` — 最近24小时，每小时平均
- `period=month` — 最近30天，每天平均
