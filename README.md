# Android YouTube 中文字幕：自建 LLM 翻译方案

> **2026-11-01 已完成迁移**：翻译网关在 `172.20.16.249:/opt/immersive-translator-gateway`
> （systemd `immersive-translator`，端口 8787），上游 `http://172.20.16.90:8012/v1`。
> 公网 `airoute.codet.net` 的 FRP 已切到 249；2.97 旧网关已停止并禁用，保留作回退。
> 迁移与验收记录见 `docs/12-migrate-gateway-to-249.md`。

把「YouTube App 自带的机翻字幕（慢、质量一般）」替换成「本机/局域网 7B 模型的 AI 翻译」，
不需要 root，RVX 与官方 YouTube 可共存。

## 现状（已落地）

| 环节 | 位置 | 状态 |
|---|---|---|
| 翻译网关 | `172.20.16.249:/opt/immersive-translator-gateway`（systemd: `immersive-translator`）<br>`192.168.2.97` 旧机已停止/禁用，保留回退 | 249 已部署并验证；公网反代已切到 249 |
| 上游模型 | `http://172.20.16.90:8012/v1`（GPUStack/llama.cpp，`hy7b` 是 `hy1.8b` 的别名，7.5B） | 可用；249 到上游约 1ms |
| 手机端 | OnePlus PJZ110 / Android 17，Morphe 补丁 `AI caption translator` | 已安装 `app.morphe.android.youtube` **21.47.483**（Morphe 2.5.0 + 本站补丁 `patches/2147483-caption-fixes/`）；API 地址为 249，WiFi/5G 双线路已实测 |
| 原桌面链路 | Firefox + 沉浸式翻译 + 油猴脚本 | 未改动，继续可用 |

网关对外地址（带 `PATH_PREFIX`）：

```
http://192.168.2.97:8787/a2bxj5/v1/plain/chat/completions
```

> 手机端**不要**用 `adb reverse` + `127.0.0.1`，改用上面的局域网地址即可（同一 Wi-Fi，任意设备通用）。

## 方案拓扑

```
        ┌────────────────────────────┐
        │ 官方 YouTube 21.47.483      │  ← Morphe + AI caption translator 补丁
        │ (com.google.android.youtube)│     每句字幕 → OpenAI 兼容请求
        └──────────────┬─────────────┘
                       │ http (YouTube 自带 NSC 已允许 cleartext)
                       ▼
        ┌────────────────────────────┐
        │ 192.168.2.97:8787          │
        │ gateway /v1/plain/…        │──── 无注入直通 ────► GPUStack hy7b
        │ （JSON Schema 客户端专用）  │
        └────────────────────────────┘

        RVX (app.rvx.android.youtube, 20.05.46) 不受影响，独立包名，继续可看
```

## 为什么需要 `/v1/plain` 直通入口

手机端补丁会发 `response_format`（JSON Schema）并要求模型只输出 JSON。
原网关会往 system prompt 追加「语义词表 + 只输出中文译文」，会破坏 schema 解析。
因此新增直通模式：**跳过语境/术语/人名规则注入与翻译缓存**，只转发。
带 `response_format` 的请求自动进入该模式，也可以显式用 `/v1/plain/chat/completions`。

同时上游 4xx/5xx 现在**原样透传**（不再包成 502），因为补丁靠错误文本判断
「response_format 不支持」并自动降级。

## 快速开始

```bash
# 0) 网关（2.97 上已由 systemd 托管）
ssh root@192.168.2.97 'systemctl status immersive-translator --no-pager'

# 1) 健康检查
curl -s http://192.168.2.97:8787/a2bxj5/v1/models

# 2) 手机：App 内配置（补丁包已装好）
#    设置 → Morphe → 视频 → AI 字幕翻译
#    API 地址 http://192.168.2.97:8787/a2bxj5/v1/plain/chat/completions
#    API Key  任意非空字符串；模型 hy7b

# 3) 需要重建补丁包时
bash scripts/build-patched-apk.sh c784f5f4
```

## A / B 路线

- **A（已实现）**：逐句翻译。补丁包已构建安装（109 个补丁，含 `AI caption translator`），
  见 `docs/05-plan-a-b.md` 的构建记录与验收清单。
- **B（待实现）**：整轨道翻译（`/yt/timedtext` 一次翻完 + 按 video_id 缓存 + 自带语境），
  里程碑 M1–M5 见同一文档。

## 目录

```
docs/01-morphe-app-patch.md     手机 App 内补丁的完整步骤与踩坑
docs/02-gateway-plain-mode.md   网关改动的设计、代码位置、验证方法
docs/03-deploy-297.md           2.97 部署与回滚
docs/04-openwrt-redirect.md     路由层重定向 YouTube 字幕请求的可行性分析（结论：TLS 拦截走不通）
docs/05-plan-a-b.md             A（逐句，已实现）/ B（整轨道，待实现）的计划与验收
docs/11-endpoint-failover-and-404.md 404 反复出现根因 + 内网/公网自动切换补丁
docs/12-migrate-gateway-to-249.md 翻译平台迁移到 172.20.16.249 的部署与切换
docs/13-api-access.md          接口地址、认证、端点、curl 与 App 配置速查
docs/14-resource-audit.md      循环/CPU/内存/磁盘资源审计与优化建议
docs/15-direct-hy7b-evaluation.md 直连 HY7B 公网的可行性与延迟/有效性评估
docs/16-morphe-patch-model.md   Morphe 补丁模式：APK 二进制补丁，不是编译 YouTube
docs/17-youtube-2147483-and-caption-fixes.md 21.47.483 迁移；冷启动无字幕与「翻译中…」卡死的根因与修复
patches/                        对 immersive-context-booster 的补丁（server.py / run.sh）
patches/endpoint-failover/      AI 字幕 App 的线路自动切换补丁（diff / mpp / 测试）
scripts/build-patched-apk.sh    一键：拉分卷 → 合并 → 打补丁 → 安装
scripts/verify-plain.sh         4 项断言验证网关直通模式
scripts/adb-reverse.sh          仅调试用：USB 隧道（生产走局域网，不需要）
```

## 待办

- [x] 网关 `/v1/plain` 直通 + 上游错误透传（已部署 2.97）
- [x] 补丁 APK 构建 + 安装（`app.morphe.android.youtube`）
- [ ] 机主在 App 内填 API 地址/Key/模型并「测试 API」，做播放实测
- [ ] 术语以 JSON-safe 方式注入（不破坏 schema）
- [ ] B：`/yt/timedtext` 整轨道翻译 + 缓存
- [ ] 网关入站鉴权（当前无鉴权，局域网内任何人可用你的显卡）

## 字幕 429 / 代理（2026-10 结论）

- 429 来自 **自动翻译轨 `en`**，不是 IP 整体被封；改抓原始轨 **`en-orig`** 即可。
- 2.97 通过 SSH 隧道使用路由器 PassWall 的 SOCKS：`127.0.0.1:11070 → 192.168.2.1:1070`，
  网关侧只配置 `YT_PROXY=socks5h://127.0.0.1:11070`。
- 一键重建：`bash scripts/setup-yt-proxy.sh`
- 细节见 `docs/08-whole-track.md` 末两节。

## 仓库与相关文档

- 本仓库：<https://github.com/flyhigao/androidyoutube_translate>
- 网关本体：<https://github.com/flyhigao/immersive-context-booster>
  - 字幕链路四种实现的对比与当前选择：`docs/subtitle-pipeline.md`
- 客户端配置路径与 Cookie 生命周期：`docs/10-client-config-and-cookies.md`
