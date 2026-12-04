# 青龙面板

青龙版本入口为 `qinglong/lynkco_ql.py`，核心逻辑复用仓库根目录脚本。

作者：小八  
抖音：小八的03  
官网：https://xbcars.cn

## 订阅

在青龙「订阅管理」中新建或编辑订阅，填写以下配置：

| 字段 | 值 |
| --- | --- |
| 类型 | 公开仓库 |
| 链接 | `https://github.com/MrJref/lynkco-daily.git` |
| 分支 | `main` |
| 白名单 | `lynkco_ql.py` |
| 依赖文件 | `lynkco_daily.py\|lynkco_auto.py\|lynkco_paths.py` |
| 自动添加任务 | 开启 |

也可以在新建订阅窗口中粘贴以下命令，导入仓库参数：

```bash
ql repo https://github.com/MrJref/lynkco-daily.git "lynkco_ql.py" "" "lynkco_daily.py|lynkco_auto.py|lynkco_paths.py" "main"
```

导入后填写订阅名称和定时规则，并确认「自动添加任务」已开启。在青龙容器终端执行该命令只会拉取一次仓库，不会创建定时更新的订阅。

依赖文件用于运行每日任务，不需要为它们单独创建定时任务。保存后手动运行一次订阅，应自动添加「领克每日任务」，默认每天 10:00 运行。订阅自身的定时规则控制仓库更新，和每日任务的运行时间分别设置。

对于已经添加的订阅，需要在面板中修改白名单和依赖文件，然后在「定时任务」中删除此前误添加的其他任务；更新订阅配置不会自动清理已创建的任务。保留一个「领克每日任务」即可。

也可以手动添加任务，命令为 `python3 qinglong/lynkco_ql.py`，定时规则为 `0 10 * * *`，并确保命令的工作目录为仓库根目录。

安装依赖：

```bash
cd /ql/data/repo/<仓库目录>
pip3 install -r requirements.txt
```

## 单账号

在青龙“环境变量”中添加：

```env
LYNKCO_REFRESH_TOKEN=bearer...
LYNKCO_DEVICE_ID=your_device_id
LYNKCO_DEVICE_TYPE=IOS
LYNKCO_APP_VERSION=4.1.4
```

签名配置可使用环境变量：

```env
LYNKCO_APP_CODE=
LYNKCO_CA_KEY=
LYNKCO_CA_SECRET=
```

也可在仓库根目录放置 `lynkco_private.py`。不要把真实配置提交到公开仓库。

## 多账号

使用 `LYNKCO_CONFIG`，值为 JSON。`name` 会作为推送显示名称。

```json
[
  {
    "name": "account1",
    "refreshToken": "bearer...",
    "deviceId": "device_id_1",
    "deviceType": "IOS",
    "appVersion": "4.1.4"
  },
  {
    "name": "account2",
    "refreshToken": "bearer...",
    "deviceId": "device_id_2",
    "deviceType": "ANDROID",
    "appVersion": "4.1.4"
  }
]
```

如需为单个账号指定签名配置：

```json
{
  "appCode": "",
  "caKey": "",
  "caSecret": ""
}
```

## 通知

默认优先调用青龙自带 `notify.py`。青龙通知正常时，脚本会推送任务结果。

常用变量：

```env
LYNKCO_ACCOUNT_NAME=
LYNKCO_FETCH_ACCOUNT_NAME=1
LYNKCO_SHARE_DELAY_SECONDS=60
LYNKCO_QL_ARGS=
LYNKCO_QL_TIMEOUT=180
LYNKCO_QL_NOTIFY=1
LYNKCO_NOTIFY_ON_SUCCESS=1
LYNKCO_QL_NOTIFY_LIMIT=6000
LYNKCO_QL_RAW_LOG=0
LYNKCO_HITOKOTO=1
```

默认日志显示用户摘要。排错时打开原始接口输出：

```env
LYNKCO_QL_RAW_LOG=1
```

追加底层脚本参数：

```env
LYNKCO_QL_ARGS=--status
```

## 缓存

青龙入口会把 token/device 缓存在：

```text
qinglong/.runtime/
```
