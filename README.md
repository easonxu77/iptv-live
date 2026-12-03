# iptv-live

基于 [Guovin/iptv-api](https://github.com/Guovin/iptv-api) + GitHub Actions 的每日直播源自动生成仓库。

## 订阅地址（填进电视 IPTV 播放器）

- 主地址：`https://raw.githubusercontent.com/easonxu77/iptv-live/main/output/result.m3u`
- 国内加速：`https://gh-proxy.com/raw.githubusercontent.com/easonxu77/iptv-live/main/output/result.m3u`

## 运行方式

- 每天北京时间 06:00 自动运行（cron: UTC 22:00）
- 可在 Actions 页面手动触发（Run workflow）
- 流程：克隆上游 iptv-api → 叠加本仓库 `config/` 自定义配置 → 采集测速 → 生成结果提交到 `output/`

## 自定义

想改配置，把要覆盖的文件（如 `config.ini`）放进本仓库 `config/` 目录，工作流会自动叠加到上游默认配置之上。
