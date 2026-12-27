# Luma Orbit

轻量独立小应用与网页游戏集合，托管于 **GitHub Pages**，统一绑定自定义域名 [**https://orbit.limingyue.cloud/**](https://orbit.limingyue.cloud/)（强制 HTTPS）。

## 运行效果

<table>
  <tr>
    <th align="center">桌面端（横屏）</th>
    <th align="center">移动端（竖屏）</th>
  </tr>
  <tr>
    <td align="center" width="72%">
      <img src="./docs/screenshot-desktop.png" alt="Luma Orbit 桌面端主站预览" width="100%" />
    </td>
    <td align="center" width="28%">
      <img src="./docs/screenshot-mobile.png" alt="Luma Orbit 移动端主站预览" width="240" />
    </td>
  </tr>
</table>

## 在线项目

| 项目 | 简介 | 在线地址 | 仓库 |
| --- | --- | --- | --- |
| **中国象棋 · 揭棋** | 零依赖 SVG 木纹揭棋 Web App，含无字木质背面、桌面明暗吃子盘、公平期望值 AI 与双人同屏 | [orbit.limingyue.cloud/jieqi/](https://orbit.limingyue.cloud/jieqi/) | [luma-orbit/jieqi](https://github.com/luma-orbit/jieqi) |

## 新增项目方式（GitHub Pages 多 Path 自动挂载）

1. 在 `luma-orbit` 组织下新建 **Public** 仓库（如 `<repo-name>`），根目录放入静态站点与 `.nojekyll`。
2. 为该仓库开启 GitHub Pages（`main` 分支，`/` 根目录）。
3. 站点会自动挂载到 `https://orbit.limingyue.cloud/<repo-name>/`，无需再修改 DNS 或等待新证书。
4. 在本仓库 `index.html` 中添加一张入口卡片并更新上方表格即可。

## 本地预览

```bash
python3 -m http.server 8000
```

打开 `http://localhost:8000/` 即可预览主站首页。
