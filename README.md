# agentdesk-dist

AgentDesk 的**发版产物中转仓库**，不是源码仓库。

## 这里面有什么

- macOS / Windows 安装包（`.dmg` / `*-setup.exe`）
- 自动更新用的 `latest.json` 与签名文件（`*.app.tar.gz.sig` 等）

## 这里面没有什么

- **没有任何源码。** 源码在作者自己的私有仓库里，这里只放打包产物。
- 没有 issue 跟踪、没有支持承诺。

## 用途声明

本仓库由作者**自用**，同时作为个人学习 Tauri 应用分发与自动更新的实践产物。
不提供任何形式的担保、技术支持或商用授权；从其他渠道拿到这里文件的人请自行判断风险。

## 自动更新端点

```
https://github.com/MuCoreBenC/agentdesk-dist/releases/latest/download/latest.json
```

客户端会用内置的 minisign 公钥校验下载到的安装包，签名不匹配的包一律拒绝安装。
