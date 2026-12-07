# Chrome Proxy Switcher for Clash Verge Rev

[简体中文](README.md) · [Download v1.0.0 ZIP](https://github.com/xiaohe-cell/chrome-network-egress-toggle/releases/download/v1.0.0/chrome-network-egress-toggle-1.0.0.zip) · [Report an issue](https://github.com/xiaohe-cell/chrome-network-egress-toggle/issues)

Switch Chrome between a direct connection and a Mihomo proxy group while Clash Verge Rev and TUN stay on. Other apps keep their existing routing rules.

![The green button selects Direct on port 7895. The blue button returns to Proxy on port 7896.](docs/toggle-demo.gif)

*Simulated routing responses using the Chinese popup. A selection applies to all regular tabs in the current Chrome profile.*

| Popup button | Local HTTP listener | Route |
| --- | --- | --- |
| 🟢 直连模式 · Direct | `127.0.0.1:7895` | Mihomo routes the connection through `DIRECT` |
| 🔵 代理模式 · Proxy | `127.0.0.1:7896` | Mihomo uses your selected policy group |

With TUN enabled, requests can still pass through Mihomo when Chrome has no proxy set. This Manifest V3 extension selects a local listener with an explicit route. **Keep Mihomo running in both modes.** Chrome restores the last selection on startup.

## Install on Windows

You need Windows 10 or 11, Google Chrome, Clash Verge Rev 2.x with Mihomo 1.19+, and your own working proxy configuration. The extension ships with a Chinese interface and no proxy servers.

1. Extract the ZIP. Check that ports 7895 and 7896 are available. If either is occupied, change the matching port in both [the listener script](clash/chrome-egress-listeners.js) and [the extension](extension/background.js).
2. In `clash/chrome-egress-listeners.js`, replace `SELECT` with the exact name of an existing proxy group. Back up any custom subscription script first.
3. In Clash Verge Rev, associate the edited script with your subscription and reactivate it. **Already using a script?** Copy the three constants and the `installChromeEgressListeners` function into it. Call `installChromeEgressListeners(config);` just before your existing `main` returns the configuration. Keep only one `main` function.
4. Run `netstat -ano -p tcp | findstr ":7895 :7896"` in PowerShell. Confirm that both listeners belong to Mihomo and bind only to `127.0.0.1`. Use your chosen ports if you changed them.
5. Open `chrome://extensions/`, enable **Developer mode**, choose **Load unpacked**, then select the **extension** subfolder containing `manifest.json`. Pin the extension and choose a mode.

## Check the route

Open a fresh connection to a non-sensitive site after each switch. In Mihomo, check the inbound listener and outbound policy. The popup shows the saved choice. An existing connection can outlive a switch, and the proxy group itself may be set to DIRECT, so the public IP alone can be misleading.

- **Pages stop loading:** Disable the extension at `chrome://extensions/` to restore access, then verify that Mihomo is running and the ports match.
- **被其他扩展控制:** Another extension controls Chrome’s proxy setting. Check for competing proxy extensions or a managed browser policy.
- **Uninstall:** Remove the extension first. Restore the previous subscription script or remove the listener setup and its call, then reactivate the subscription.

## Privacy

The extension requests only `proxy` and `storage`. It stores your selected mode locally and requests no site access. When reporting a bug, include versions and steps to reproduce. Remove account details, proxy addresses and tokens from screenshots. Never attach a full subscription file.

[Source](extension/) · [MIT license](LICENSE)
