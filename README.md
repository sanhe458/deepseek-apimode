# DeepSeek Android API 模式（共存版）

- 包名：`com.deepseek.chat.apimode`（官方为 `com.deepseek.chat`，可同时安装）
- 应用名：DeepSeek API
- 基于：官方 DeepSeek Android 2.8.0（versionCode 297）+ 社区项目 [wbxs2077/deepseek-api-mode-android](https://github.com/wbxs2077/deepseek-api-mode-android) v1.0.0（MIT），改包名并重新签名
- 用法：安装后打开 → 设置 → API 模式 → 填 DeepSeek 开放平台 API Key；聊天页输入框下方工具栏点「API」切换
- 签名与原版不同：微信登录会提示签名不一致，请用手机号/账号密码登录
- 只连接 `api.deepseek.com`；朗读、点赞点踩未适配（上游项目限制）
