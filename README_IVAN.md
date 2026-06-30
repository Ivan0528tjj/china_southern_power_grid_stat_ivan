# China Southern Power Grid Statistics - Ivan Fix 1.3.2

这是给翡翠苑 Home Assistant 环境准备的南网在线合并修复版。

## 来源

- 底版：`L1yp/china_southern_power_grid_stat`
- 合入修复：`wongshandev/HA-grid-south` 的南网请求压缩修复
- 上游：`CubicPill/china_southern_power_grid_stat`

## 本版改动

- 保留新版 Home Assistant options flow 修复，避免 HA 2025/2026 打开集成设置时报 `config_entry` 500。
- 南网 API 请求头从 `gzip, deflate, br` 改为 `gzip, deflate`，避免部分接口 brotli 响应解析失败。
- 移除不再需要的 `brotli` 依赖。
- 版本号改为 `1.3.2`。
- 南网接口偶发失败时，余额、用电量、电费、阶梯电价等传感器会优先复用上一轮成功数据；首次没有历史数据时才显示不可用。
- 保留 L1yp 版的广东阶梯电价本地估算设置。

## 安装

复制这个目录：

```text
custom_components/china_southern_power_grid_stat
```

到 Home Assistant 配置目录：

```text
/config/custom_components/china_southern_power_grid_stat
```

然后重启 Home Assistant。

## 使用

1. Home Assistant 进入：设置 -> 设备与服务 -> 添加集成。
2. 搜索 `China Southern Power Grid Statistics` 或 `南网`。
3. 推荐先用南网 App / 微信 / 支付宝扫码登录。
4. 登录后进入该集成的“配置/选项”，添加已绑定的缴费号。
5. 需要本地阶梯估算时，在“阶梯电价设置”里确认广东阶梯参数。

## 注意

- 南网官方数据经常延迟 1 到 2 天，本集成无法让官方未结算的数据提前出现。
- 本地阶梯电价是估算；最终账单金额仍以南网官方返回数据为准。
- 如果登录 token 过期，仍需要重新扫码或短信登录。
