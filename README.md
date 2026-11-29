# Virtual Chemistry Lab (VCL) — Prototype 1.1

大学级综合化学实验室的跨平台 Web 3D 原型，面向电脑与手机浏览器。

**线上地址**：https://benbenxiong-bule.github.io/virtual-chemistry-lab/

由 GitHub Actions 从 `main` 分支自动部署（工作流：`Deploy VCL to GitHub Pages`），强制 HTTPS。

## 本地运行

需要 Python 3：
```bash
python -m http.server 8000
```
然后访问 http://localhost:8000

也可使用 Node.js：
```bash
npx serve .
```

请通过 HTTP/HTTPS 访问，不要直接双击 HTML。Three.js 从 jsDelivr CDN 加载，首次使用需要联网。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个空仓库，例如 `virtual-chemistry-lab`。
2. 将本项目文件（包括隐藏目录 `.github`）上传到仓库根目录。
3. 进入仓库 Settings → Pages。
4. 在 Build and deployment 中选择 GitHub Actions。
5. 推送到 `main` 分支后，工作流会自动发布。网址通常为：
   `https://你的GitHub用户名.github.io/virtual-chemistry-lab/`

本项目已包含 `.github/workflows/pages.yml`。发布前请确认仓库允许 GitHub Actions 和 Pages。

## 当前功能
- Three.js 3D 实验室场景、OrbitControls 视角旋转与缩放
- 实验台、通风橱、试剂瓶及多种程序化仪器模型
- 设备目录与场景点击查看设备说明
- 响应式电脑/手机布局
- 可安装式 Web App 基础配置（PWA manifest 与 service worker）
- 强酸–强碱滴定理想化教学曲线、体积调节、pH 读数与实验摘要

## 站点图标

根目录下的图标文件与 `manifest.webmanifest` 中的 `icons` 对应：

| 文件 | 尺寸 | 用途 |
|---|---|---|
| `favicon-32.png` | 32×32 | 浏览器标签页图标 |
| `apple-touch-icon.png` | 180×180 | iOS 添加到主屏幕 |
| `icon-192.png` | 192×192 | PWA 安装图标（Android/桌面） |
| `icon-512.png` | 512×512 | PWA 启动图与安装图标，另作 `maskable` 声明 |

图标为 AI 生成的原创插图（深色底 + 青色烧瓶），可按需替换为自有品牌素材；替换时保持文件名与尺寸不变，无需改动 HTML 与 manifest。1024×1024 源图保存在根目录 `icon-source.png`，便于导出其他尺寸。

## 当前限制
- 当前 3D 仪器为程序化几何模型，不是高精度 CAD/扫描模型
- Service worker 缓存应用外壳；Three.js CDN 依赖仍需网络，不能宣称完整离线
- 滴定使用理想强酸–强碱近似，未考虑活度系数、温度变化、液接电势和仪器误差
- 尚未实现用户账户、云端数据、多人协作、PDF 报告和完整实验求解器

## 下一阶段路线
- V1.2：引入许可证明确的高质量 GLB 仪器模型、优化移动端性能和碰撞/拾取交互
- V1.3：建立经过测试的物种、反应、平衡、守恒与误差计算层
- V1.4：扩展分析化学、无机化学、有机化学、物理化学和仪器分析实验
- V2.0：账号、云端实验记录、AI 实验导师与报告系统

## 免责声明与安全边界

这是教学模拟原型，不作为真实实验操作规程、危险化学品制备指南或科研数据来源。真实实验须遵守机构 SOP、SDS 与导师指导。

具体边界：

- **数据性质**：滴定曲线采用理想强酸–强碱近似，忽略活度系数、温度漂移、液接电势与仪器误差，数值不可用于科研、质检或安全评估。
- **场景性质**：3D 仪器为程序化几何模型，尺寸比例与真实器材存在差异，不能作为器材选型或装配依据。
- **使用场景**：面向课堂演示与自学理解，不构成任何实验操作指导；涉及危险化学品时以现场规程与导师指令为准。
- **素材来源**：图标为 AI 生成的原创插图，可按需替换；页面不包含第三方受版权保护的仪器图片。
