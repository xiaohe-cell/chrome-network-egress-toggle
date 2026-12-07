# Chrome 代理切换插件 · Clash 和 TUN 不用关

[English](README.en.md) · [下载 v1.0.0 ZIP](https://github.com/xiaohe-cell/chrome-network-egress-toggle/releases/download/v1.0.0/chrome-network-egress-toggle-1.0.0.zip) · [部署指南](docs/DEPLOYMENT.md) · [反馈问题](https://github.com/xiaohe-cell/chrome-network-egress-toggle/issues)

开着 Clash Verge Rev 工作，临时想让 Chrome 直连？点 **直连模式**。要换回原来的代理组，点 **代理模式**。其他应用继续使用原来的网络规则。

![操作演示：点击绿色直连模式切到 7895，点击蓝色代理模式切回 7896](docs/toggle-demo.gif)

*弹窗操作示意，模拟切换结果。切换影响当前 Chrome 配置文件的所有普通标签页。*

## 第一次使用

需要 Windows 10/11、Chrome、Clash Verge Rev 2.x（Mihomo 1.19+）和已有的代理配置。扩展界面为中文，不提供节点。**先配置 Clash，再加载扩展**，否则浏览器可能无法联网。

1. **解压下载包。** 打开 [监听脚本](clash/chrome-egress-listeners.js)，把 `PROXY_POLICY` 的值 `SELECT` 改成实际代理组名。确认本机端口 7895、7896 未被占用。
2. **添加两个本机入口。** 按[部署步骤](docs/DEPLOYMENT.md)将脚本关联到订阅，已有脚本请合并。重新激活订阅，确认两个端口都只监听 `127.0.0.1`。
3. **加载扩展。** 打开 `chrome://extensions/`，启用「开发者模式」，点「加载已解压的扩展程序」，选择解压后的 **`extension` 子目录**。固定图标，选择模式，再用新连接测试。

## 选哪个模式？

| 工具栏按钮 | 本机 HTTP 入口 | Mihomo 如何处理 |
| --- | --- | --- |
| 🟢 直连模式 | `127.0.0.1:7895` | 走 `DIRECT`，依然需要 Mihomo 运行 |
| 🔵 代理模式 | `127.0.0.1:7896` | 走指定策略组，实际出口取决于该组当前选择 |

开启 TUN 时，单纯关闭 Chrome 的代理设置，流量仍可能被系统接管。插件把浏览器请求交给不同的本机入口，由 Mihomo 决定出口。Chrome 重启后会恢复上次选择。

## 遇到问题

- **切换后打不开网页** → 先在 `chrome://extensions/` 停用本扩展，再检查 Clash 是否运行、脚本是否生效，以及两边的端口是否一致。
- **两个模式的公网 IP 相同** → 查看 Mihomo 连接记录，确认请求进入的端口和实际策略。代理组也可能选中了直连。已有连接可能需要重新建立。
- **显示「被其他扩展控制」** → 检查是否有其他代理扩展或浏览器管理策略。不要同时让多个扩展接管代理。

[详细部署与回滚](docs/DEPLOYMENT.md) · [本机只读检查脚本](scripts/check.ps1)

## 权限与隐私

扩展仅申请 `proxy` 和 `storage`，用于切换代理和记住选择。没有网页访问权限，不读取浏览记录、Cookie 或密码。反馈时请注明版本和出错步骤，勿上传完整订阅、节点、令牌或账号截图。

[安全说明](SECURITY.md) · [MIT 许可证](LICENSE)
