# 21.47.483 迁移 + 两个真机缺陷修复（2026-12-14）

> 本目录是**我们自己的改动**，基线是上游 `YYDarlinker/morphe-ai-caption-translator`
> 的本地分支 `local/failover-1.6.0`（含已归档的 `patches/endpoint-failover/`），
> 不是重写上游。`caption-fixes.diff` 只包含本轮 9 个文件的增量。

## 1. 本轮产物

| 物 | 文件 | 大小 | SHA-256 |
| --- | --- | --- | --- |
| 补丁源码 diff | `caption-fixes.diff` | 316 行 | `87aca05a1aa3afef99935f77d14f0603e07adff6b0c374bb0963df061ced1fb9` |
| 可安装用 MPP | `patches-1.6.0-2147483.mpp` | 601253 B | `8aaf7bafd35ecace8a5e8c1e7c45a96ffa4044c29501205fdedfae20eddf4580` |
| 真机安装包 | 本机 `~/work/build/ai20.apk` | 239493719 B | `1e419e99c623afa22b0f1044838cf8415231897f5bb71bc7f40a8bb7bdbbbe42` |

装机组合：YouTube `21.47.483`（APKMirror 通用 APK，arm64-v8a 起效）+ 官方 `patches-2.5.0.mpp`
+ 本 MPP，`-e "AI caption translator"` 独占，签名 `morphe-mac.keystore`（别名 `Morphe`）。
同一份 MPP 重新生成会因内嵌清单时间戳而换哈希，但 **APK 输出字节可复现**（重打一次与 `ai20` 完全相同）。

## 2. 迁移到 21.47.483

Morphe Patches 2.5.0 的接口变化，改动落在
`patches/src/main/kotlin/app/yydarlinker/patches/deepseekcaptions/`：

- `FlyoutUtils.getFlyoutMenuInfo(view)` → 单参 `menuInfo(View)`
- `addFlyoutMenuItem` 需传 `VIEW` 常量；divider 构造改为 9 参数
- `Settings` 视频页设置键改名，`CaptionSettingsPatch.VIDEO_PAGE_KEYS` 跟随

踩坑：只打我们自己的 MPP 会失败 `Could not find class: Lapp/morphe/extension/youtube/addon/AddOnApi;`
——`AddOnApi` 在官方 shared-youtube 扩展里，官方 MPP 必须同时打；`--exclusive` 只排除其它补丁。

## 3. 缺陷一：冷启动完全没有字幕

**根因**：所有渲染路径都要求 `ccState == ON`。系统字幕设置或恢复播放以 `origin=DEFAULT`
自动打开 CC 时**不产生 CC 命令**，`ccState` 恒为 `UNKNOWN(-1)`；而 AI 开启后原生字幕被
`suppressNativeDraw()` 压制 → 原生被关、AI 不画，画面空白。

**修复**：

- `application-host/.../CaptionSessionReconciler.java` 新增 `nativeCaptionsVisible()`：
  `ON`→true，`OFF`→false，`UNKNOWN` 时要求「常规播放器 + 非 Shorts + 快照 observed/committed/非 off」
- `displayAllowed()`、`apply()`、`synchronized` 内二次校验、`CaptionOverlayV2.blocked()` 统一切换
- `CaptionPlayerAuthority` 新增只读 `shortsOpen()`
- 附带：播放器自选的原文轨若与 App 语言不同，改用 `appTargetCode()` 当目标语言，不再透传

**放弃的方案**：在 `onNativeSelection` 里对非 explicit 选择强置 `ccState(ON)` —— 破坏
`ShortsCaptionAuthorityTest.aRawRequestedTrackCannotInitializeCc` 等 5 例，已回退。

## 4. 缺陷二：「翻译中……」卡住约 2 分钟

日志（修前）：

```
REBUILD_EVENTS_REJECTED | block=64;reason=source_quote_mismatch … why=g9 start=112 end=158 qlen=46
REBUILD_FAILURE_DECISION | block=64;reason=source_quote_mismatch;…state=WAITING
```

**根因**：source-only 回包要求逐事件引用原文，`RebuildProtocol.alignBySource` 用
`Arrays.binarySearch(starts, …)` 把引用卡在 token 边界上，且 `MAX_HOLE_CHARS = 4`。
模型摘句常在词中间截断（转录里含 `>>`、`Mr.`、数字、缩写），边界匹配失败 → **整块作废** →
同一块重新付费请求 + 退避，`block 64/65` 反复如此，占位符正是「翻译中……」，直到重试/分页修复
偶然通过 ≈2 分钟。

**修复**（只动 source-only 路径，`RebuildProtocol.java`）：

```java
if (quotesOnly && (first < 0 || last < 0)) {
    if (first < 0) first = Math.max(0, -first - 2);   // 引用起点所在 token
    if (last  < 0) last  = -last - 1;                 // 引用终点所在 token
    if (last <= first) return 0;
    if (starts[last] - start > quote.length() + 12) return 0;  // 吸附不得超过 12 字符
}
```

ID 格式路径、覆盖率检查与空洞限制均未放宽。

**效果（同一视频冷启动）**：

| | 修前 | 修后 |
| --- | --- | --- |
| `REBUILD_EVENTS_REJECTED` | 连续 9+ 次，≈2 分钟 | 0 |
| 源轨出现 → 首帧译文 | — | 76 ms |
| 冷启动到可用中文字幕 | 2 分钟 | ≤3 秒 |

## 5. 测试

- `:translation-core:testDebugUnitTest` 400 例 4 失败
- `:extensions:extension:testDebugUnitTest` 552 例 2 失败
- `git stash` 回到干净基线重跑，失败集合完全一致（`PlannerGoldenTest`、`StreamingDisplayTest`、
  `N52DisplayRepair…`、`NetworkFailure…`、`M6aConfigurationMechanismTest`×2），本轮零回归

## 6. 构建链路

```sh
cd ~/work/ai-caption
GITHUB_ACTOR=flyhigao GITHUB_TOKEN=$(gh auth token) \
  JAVA_HOME=~/tools/jdk-17.0.21.1+2/Contents/Home \
  ANDROID_HOME=~/Library/Android/sdk MORPHE_TASK_PYTHON=python3 \
  ./gradlew :patches:generatePatchesList -x verifyIntegrationSources

~/tools/jdk-21.0.13.1+2/Contents/Home/bin/java -jar ~/work/tools/morphe-desktop-2.7.0-all.jar patch \
  --patches=$HOME/work/apks/v2.5.0__patches-2.5.0.mpp \
  --patches=$HOME/work/ai-caption/build/n39/gradle/patches/libs/patches-1.6.0.mpp \
  -e "AI caption translator" --force --unsigned \
  -o ~/work/build/aiN.apk ~/work/apks/yt-21.47.483-universal.apk

~/tools/jdk-21.0.13.1+2/Contents/Home/bin/java -jar ~/Library/Android/sdk/build-tools/36.0.0/lib/apksigner.jar \
  sign --ks ~/work/morphe-data/morphe-mac.keystore --ks-pass pass:morphe-mac-2026 \
  --ks-key-alias Morphe ~/work/build/aiN.apk

~/tools/platform-tools/adb install -r ~/work/build/aiN.apk
```

注意：

- `-x verifyIntegrationSources` 必需（`verify_integration.py --source-only` 会把本地的
  `RebuildApi/RebuildStream` 与提示词字面量当成“未记录的 core 适配”而失败）
- 测试任务失败会中断同一命令行里的 `generatePatchesList`，导致装上旧 MPP；两者分开跑，
  用 `unzip -p <mpp> classes.dex | strings | grep <新串>` 确认 MPP 真的更新
- 这些 Java 文件是 CRLF；用脚本改写后必须按二进制写回 CRLF，否则 `git diff` 出现全文件改动

## 7. 设备侧复现

```sh
adb shell settings put secure accessibility_captioning_enabled 1   # 让 CC 默认开
adb shell input tap 700 700                                        # 显示控制栏
adb shell am start -a android.intent.action.VIEW \
  -d "https://www.youtube.com/watch?v=JjJrzcIfs4w" app.morphe.android.youtube
adb logcat -s CAPDIAG:I                                            # REBUILD_* 全量诊断
```

## 8. 待观察

- 引用吸附上限 12 字符是经验值，长复合词（德语等）中途截断仍可能被拒
- AI 覆盖层下方仍会短暂显示原生英文行，未处理重叠观感
- 真机只覆盖英语新闻/发布会类视频；直播（ASR 延迟）未做等价评估
