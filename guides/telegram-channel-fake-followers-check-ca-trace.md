# Telegram 频道假粉率（ERR 真实阅读率）体检与币圈合约 CA 首发溯源工具

在 Telegram 投放广告、互推换量或跟踪 Web3 链上聪明钱时，最常踩的两个坑是「几万订阅全是刷量僵尸粉」以及「买老频道改名的杀猪盘」。

## 1. 免费查频道真实阅读率与改名历史（`/check`）

在 **[@souluo1bot](https://t.me/souluo1bot?start=src_gh_check)** 对话框直接发送：
```text
/check @目标频道用户名
```
系统会自动拉取该频道近 30 天帖子的**真实中位阅读量、ERR 渗透率评分及历史标题变更审计记录**，10 秒识别刷粉假群。

## 2. EVM / Solana 链上合约（CA）首发频道时间线溯源

直接将 `0x...`（40位十六进制）或 Solana Base58 合约地址发送给 **[@souluo1bot](https://t.me/souluo1bot?start=src_gh_ca)**，即可按最早发布时间顺序列出全网最先提及该合约的中文公开频道与扩散热度。
