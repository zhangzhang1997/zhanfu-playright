# 站斧 WebDriver API 参考

> 模块固定为 `WebDriverModule`，通过 HTTP 服务调用。本文与官方《站斧 WebDriver 接口文档》对齐。

HTTP 入口：`POST http://127.0.0.1:{api_port}`，Body 为 JSON。

**默认 API 端口**：`12678`。Skill 目录 [`api_port.json`](api_port.json) 记录上次成功端口与安装目录；任务开始**只探测该唯一端口**（用 `GetBrowserList`，**禁止**用 `LoadSuccess` 判断站斧是否已打开），无 HTTP 响应则冷启动 12678 并写回，**禁止**扫描 8081/8082。

**店铺 ID 缓存**：Skill 目录 [`mall_cache.json`](mall_cache.json) 记录 `mall_name` → `mall_id` 映射。需要 `mall_id` 时**先读缓存**，未命中再 `GetMallByName` 并写回；`GetBrowserList` 返回的 `mall_list` 亦应批量写入缓存。

**打开意图配置**：Skill 目录 [`opening_malls.json`](opening_malls.json) 记录客户已下达「打开」指令的店铺名。关店 / 关站斧时清理。OpenBrowser 前用 `GetBrowserWebDriver` **只请求 1 次、超时 5s**；超时仍执行 `OpenBrowser`。

**请求方式**：阶段 A **优先 Python `requests`（`timeout=1.5`）**；**禁止**为同一探测在 PowerShell/curl/Python 间换工具试错；**禁止** Windows `curl` 手工转义 JSON。

## 通用约定

### 请求结构

| 字段 | 说明 |
|------|------|
| `action` | 接口动作名 |
| `module` | 固定为 `WebDriverModule` |
| `args` | JSON 字符串，承载业务参数 |
| `browserId` | 部分接口需要的店铺 ID（与 `mall_id` 相同） |

### 响应结构

| 字段 | 说明 |
|------|------|
| `ret` | HTTP 分发状态码：`200` 表示请求已正常分发处理；`400` / `500` 表示异常请求或框架级错误 |
| `returnObj` | 业务返回值；结构因接口而异 |
| `action` | 回显请求动作 |
| `module` | 回显请求模块 |

框架级错误示例（`ret=500`）：

```json
{
  "ret": 500,
  "error": "未找到方法",
  "action": "XXX",
  "module": "WebDriverModule"
}
```

### 业务成功判断

| 返回类型 | 判断方式 |
|----------|----------|
| `{ success, msg, ... }` | 以 `returnObj.success` 为准（如 `Login`、`GetMallByName`、`GetBrowserWebDriver`） |
| `true` / `false` | 如 `OpenBrowser`：成功 `returnObj === true`，失败 `returnObj === false` |
| `null` | 如 `CloseBrowser`、`ExitClient` 成功时 `returnObj` 为 `null`；`CloseBrowser` 失败时 `returnObj === false` |

### 典型调用流程

```
Login → SetInstallPlugins（可选）→ GetBrowserList / GetMallByName → CreateBrowser（可选）
→ SetDownLoadPath（可选）→ GetWebDriver（Selenium 可选，Playwright 跳过）
→ OpenBrowser → GetBrowserWebDriver → 自动化操作
→ CloseBrowser → ExitClient（结束）
```

## 启动站斧

```
站斧.exe --multip --run_type=web_driver --ipc_type=http --httpport=12678
```

- `run_type` 必须为 `web_driver`
- `ipc_type` 必须为 `http`
- 冷启动固定 `--httpport=12678`；成功后写入 Skill 目录 `api_port.json`（含 `api_port` 与 `install_dir`）

### 查找站斧.exe（冷启动前）

**先读** `api_port.json` 的 `install_dir`，验证 `{install_dir}\站斧.exe` 存在则直接用；无效再按下列顺序尝试，命中即停；**禁止**全盘搜索、**禁止**遍历桌面全部 `.lnk`。

0. **`api_port.json` 的 `install_dir`**（本地缓存，优先）
1. **桌面快捷方式（仅文件名含「站斧」）**：在用户桌面与公共桌面查找 `站斧.lnk`、`站斧浏览器.lnk`、`*站斧*.lnk`；解析 `TargetPath` 所在目录，取该目录下 `站斧.exe`（或目标本身即为 `站斧.exe`）。**不得**解析文件名不含「站斧」的快捷方式。
2. `%LOCALAPPDATA%\Programs\ZhanFu\站斧.exe`
3. `C:\Program Files\ZhanFu\站斧.exe`
4. **向客户索要** `folder_path`：**快捷方式与常见目录均未命中时必须停止询问客户**，禁止猜路径或全盘搜索

**顺序 0～3 任一命中后**：立即写入 `api_port.json` 的 `install_dir`。客户提供路径后验证 `{folder_path}\站斧.exe` 存在再写入。

## 端口探测（阶段 A 第一步）

1. 读 `api_port.json` 的 `api_port`；无文件则用 `12678`
2. 对该端口 POST `GetBrowserList`（正确 JSON，单次）：`{"module":"WebDriverModule","action":"GetBrowserList","args":"{\"page\":1,\"limit\":20}"}`
3. **能取到数据**（`success==true` 且 `mall_list` 可解析）→ **站斧已打开**，复用，刷新 `api_port.json`（保留 `install_dir`）
4. **有 HTTP 响应但取不到 `mall_list`** → 站斧进程在跑但可能未登录；**禁止冷启动**，走登录提示
5. **连接拒绝/超时** → **站斧未打开** → **立刻清空 `opening_malls.json`** → 读 `install_dir` 定位 `站斧.exe`；若快捷方式与常见目录均未命中 → **停止并向客户索要** `folder_path`（禁止全盘搜）→ 命中后写入 `install_dir` → `taskkill` → 冷启动 12678 → 写 `api_port.json`；**禁止**再试其他端口

> **禁止**用 `CheckClientOpen` / `LoadSuccess` / `LoadFailed` 判断站斧是否已打开。

## 打开店铺 / 关闭店铺（HTTP 正常则不重启）

| 客户意图 | `GetBrowserList` 能取到数据 / 有响应 | 动作 |
|----------|--------------------------------------|------|
| 打开店铺 | 是 | **不重启**；写入 `opening_malls.json` → resolve mall_id → `GetBrowserWebDriver` **单次 5s** 判是否已开（超时仍 `OpenBrowser`）→ 已开则询问是否关闭 → 未开则 `OpenBrowser` |
| 关闭店铺 | 是 | **不重启**；resolve mall_id → `CloseBrowser` → 从 `opening_malls.json` 去掉该店；**勿**调用 `ExitClient`（除非客户明确要求退出站斧） |
| 关闭站斧 | — | `ExitClient` → **清空** `opening_malls.json` |
| **打开站斧** | 否（无 HTTP 响应） | **立刻清空 `opening_malls.json`** → 查安装目录（找不到则向客户索要）→ 冷启动 → 站斧就绪后再写店铺名/开店 |
| 打开 / 关闭 | 否（无 HTTP 响应） | **立刻清空 `opening_malls.json`** → 冷启动后再走上述 HTTP 流程 |

**已打开 + 客户要求打开**：询问「是否需要关闭店铺？」；确认关闭 → `CloseBrowser` → 清理配置 → 再视客户意愿 `OpenBrowser`。

**客户明确要求关闭**：直接 `CloseBrowser` 并清理 `opening_malls.json`，无需再问。

## CheckClientOpen（已弃用为运行态判断）

**不再用于判断站斧是否已打开**。流程以 `GetBrowserList` 能取到数据为准。接口仍可能存在于客户端，但 Agent **勿**依赖其 `LoadSuccess` / `LoadFailed`。

```json
{"action": "CheckClientOpen", "module": "WebDriverModule"}
```

## GetBrowserList

**判断站斧是否已打开 + 登录态探测（阶段 A 必调）**：冷启动或复用后**直接**调用；**轮询总计最多 8s**。`returnObj.success == true` 且 `returnObj.data.mall_list` 可解析 → **站斧已打开且已登录**；有 HTTP 响应但取不到数据 → 未登录，**停止**并提示客户提供账号密码（禁止因此冷启动）；无 HTTP 响应 → 站斧未打开，冷启动。

**也可用于客户「查看店铺列表」**：按 `page` / `limit` 分页返回账号下店铺。

请求：

```json
{
  "action": "GetBrowserList",
  "module": "WebDriverModule",
  "args": "{\"page\":1,\"limit\":10}"
}
```

| args 字段 | 说明 |
|-----------|------|
| `page` | 页码，从 1 开始 |
| `limit` | 每页店铺数量 |

响应示例：

```json
{
  "action": "GetBrowserList",
  "ret": 200,
  "returnObj": {
    "success": true,
    "data": {
      "total": 669,
      "page_count": 67,
      "mall_list": [
        {
          "mall_id": 2786463,
          "mall_name": "测试WebDriver随机950317",
          "platform_name": "自定义平台",
          "ip_address": "ip",
          "created_at": "2025-12-25 17:49:55",
          "updated_at": "2025-12-25 17:49:55"
        }
      ]
    },
    "msg": ""
  },
  "module": "WebDriverModule"
}
```

| 响应字段 | 说明 |
|----------|------|
| `data.total` | 店铺总数 |
| `data.page_count` | 总页数 |
| `mall_list[].mall_id` | 店铺 ID |
| `mall_list[].mall_name` | 店铺名称 |
| `mall_list[].platform_name` | 平台名称 |
| `mall_list[].ip_address` | 绑定 IP |
| `mall_list[].created_at` / `updated_at` | 创建/更新时间 |

## Login

登录或切换账号。**会关闭所有已打开店铺**；若当前已登录目标账号，无需重复调用。`GetBrowserList` 已成功时勿重复调用。

仅使用**客户提供的**账号密码；`isboss` **固定** `true`（老板账号）。**禁止**在 Skill 或脚本中写入内测/示例账号。

请求：

```json
{
  "action": "Login",
  "module": "WebDriverModule",
  "args": "{\"username\":\"admin\",\"password\":\"***\",\"isboss\":true}"
}
```

响应：`returnObj.success`、`returnObj.msg`

## GetMallByName

按店铺名称查 `mall_id`。**仅在 `mall_cache.json` 未命中时调用**；成功后立即写入缓存。

```json
{
  "action": "GetMallByName",
  "module": "WebDriverModule",
  "args": "{\"mallName\":\"WebDriverTest\"}"
}
```

| args 字段 | 说明 |
|-----------|------|
| `mallName` | 店铺名称（也支持 `mall_name`、`name`） |

响应字段：`returnObj.data.mall_id`、`mall_name`、`platform_name`、`ip_address`、`remark`、`created_at`、`updated_at`。

## CreateBrowser

创建新店铺。`ret=200` 且 `returnObj.success=true` 表示成功；`successCount` 为成功创建数量。

请求：

```json
{
  "action": "CreateBrowser",
  "module": "WebDriverModule",
  "args": "{\"mall_name\":\"测试WebDriver随机950317\",\"mall_account\":\"test_account\",\"mall_password\":\"test_password\",\"platform\":\"自定义平台\",\"platform_url\":\"https://www.baidu.com\",\"mall_address\":\"\",\"tags\":\"\",\"authorizationMember\":\"\",\"ip_content\":\"IP\",\"browser_kernel_version\":0,\"window_ua\":\"\",\"mac_ua\":\"\",\"android_ua\":\"\",\"remark\":\"这是一个用于测试的店铺\"}"
}
```

响应示例：

```json
{
  "action": "CreateBrowser",
  "ret": 200,
  "returnObj": {
    "success": true,
    "data": {
      "errorCount": 0,
      "errorMsgData": null,
      "successCount": 1
    },
    "msg": ""
  },
  "module": "WebDriverModule"
}
```

| args 字段 | 必填 | 说明 |
|-----------|------|------|
| `mall_name` | 是 | 店铺名，**不能重复** |
| `mall_account` | 否 | 店铺账号 |
| `mall_password` | 否 | 店铺密码 |
| `platform` | 是 | 所属平台 |
| `platform_url` | 自定义平台时必填 | 如 `https://www.baidu.com` |
| `mall_address` | 否 | 店铺地址 |
| `tags` | 否 | 标签 |
| `authorizationMember` | 否 | 授权成员 |
| `ip_content` | 否 | 绑定已有设备 IP |
| `browser_kernel_version` | 否 | 不指定内核填 `0` |
| `window_ua` / `mac_ua` / `android_ua` | 否 | UA |
| `remark` | 否 | 备注 |

创建成功后需**等待列表同步**，再 `GetMallByName` 取 `mall_id` 并 `OpenBrowser`。

## OpenBrowser

根据店铺 `mall_id` 打开店铺。

```json
{
  "action": "OpenBrowser",
  "module": "WebDriverModule",
  "browserId": "3061488",
  "args": "{\"isDownLoadConfirm\":false,\"isOpenMallIndex\":true,\"isSwitchDynamicNetwork\":false}"
}
```

| 字段 | 说明 |
|------|------|
| `browserId` | 店铺 `mall_id` |
| `isDownLoadConfirm` | 下载前是否询问每个文件的保存位置 |
| `isOpenMallIndex` | 是否默认打开店铺首页 |
| `isSwitchDynamicNetwork` | 绑定了动态 IP 的店铺，传 `true` 则切换动态网络 |

**成功**：`returnObj === true`（布尔值，非 `{success}` 对象）

**失败**：`returnObj === false`

**打开失败时**：向客户提醒检查店铺是否已**绑定 IP/设备**。

## GetBrowserWebDriver

获取店铺 CDP 端口；**也用于判断目标店铺是否已打开**（`success=true` 且 `WebDriverPort` 有值 → 已打开）。

- 客户要求**打开**且已开 → 询问是否需要**关闭店铺**；未确认不调用 `OpenBrowser` / `CloseBrowser`
- 客户要求**关闭** → 直接 `CloseBrowser`，并清理 `opening_malls.json`
- **OpenBrowser 前探测**：一律 **只请求 1 次、`timeout=5`**；超时则**仍执行 `OpenBrowser`**，不因此结束流程；禁止二次探测、禁止 15s 长超时

```json
{
  "action": "GetBrowserWebDriver",
  "module": "WebDriverModule",
  "browserId": "2786463"
}
```

需在店铺**已打开**后调用（OpenBrowser 前探测时：未开或超时则视为未确认已开）。

响应：

```json
{
  "action": "GetBrowserWebDriver",
  "ret": 200,
  "returnObj": {
    "success": true,
    "msg": "",
    "WebDriverPort": 12635,
    "MainHandle": "3020652",
    "KernalNumber": 137
  },
  "module": "WebDriverModule"
}
```

| 字段 | 说明 |
|------|------|
| `WebDriverPort` | 外部 WebDriver 开发端口（Playwright CDP 用） |
| `MainHandle` | 主窗口句柄 |
| `KernalNumber` | 内核版本 |

失败示例：`returnObj.success === false`，`msg` 如「浏览器未启动」。

Playwright 使用 `WebDriverPort`：`connect_over_cdp("http://127.0.0.1:{WebDriverPort}")`

## CloseBrowser

关闭指定店铺浏览器。**`api_port` HTTP 正常时直接调用，勿重启站斧。**

```json
{
  "action": "CloseBrowser",
  "module": "WebDriverModule",
  "browserId": "2786463",
  "args": ""
}
```

**成功**：`returnObj === null`  
**失败**：`returnObj === false`

流程：`GetMallByName` 取 `mall_id` → `CloseBrowser`。开/关店铺均**不要**顺带 `ExitClient`。

## ExitClient

关闭站斧客户端。调用后客户端将退出，无额外业务返回值。

```json
{"action": "ExitClient", "module": "WebDriverModule", "args": ""}
```

成功：`returnObj === null`

## SetDownLoadPath

设置站斧浏览器文件下载路径。目录不存在时自动创建，成功后写入全局配置 `BrowserFileDwonPath`。

```json
{
  "action": "SetDownLoadPath",
  "module": "WebDriverModule",
  "args": "{\"FilePath\": \"H:\\\\downloads\"}"
}
```

| args 字段 | 说明 |
|-----------|------|
| `FilePath` | 下载目录路径（不能为空） |

响应：`returnObj.success`、`returnObj.msg`

## ClearCacheFolder

关闭所有店铺后，清除用户数据目录（保留 `Core`、`Down`）及日志目录。不计算缓存大小，不上报进度，直接删除。

```json
{
  "action": "ClearCacheFolder",
  "module": "WebDriverModule",
  "args": "{}"
}
```

响应：`returnObj.success`、`returnObj.msg`

## ClearCache

关闭指定店铺后，删除该店铺的用户数据缓存目录（`RuxWorkbench` 目录跳过）。

```json
{
  "action": "ClearCache",
  "module": "WebDriverModule",
  "browserId": "2786463",
  "args": ""
}
```

响应：`returnObj.success`、`returnObj.msg`；缺少 `browserId` 时 `msg` 如「缺少 browserId」。

## SetInstallPlugins

WebDriver 模式下，设置打开店铺时默认加载的插件列表。成功后写入 `ClientGlobal.Data.InstallPlugins`，在后续 `OpenBrowser` 时生效。

> **须在 `OpenBrowser` 之前调用**；传空数组 `[]` 表示不额外指定插件。

请求：

```json
{
  "action": "SetInstallPlugins",
  "module": "WebDriverModule",
  "args": "{\"installPlugins\":[{\"plugin_name\":\"RXMallHelper\",\"chrome_id\":\"abcdefghijklmnop\"}]}"
}
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `installPlugins` | array | 是 | 插件列表 |
| `installPlugins[].plugin_name` | string | 是 | 插件名称，非空字符串 |
| `installPlugins[].chrome_id` | string | 否 | 插件 ID；可省略或传空字符串 `""` |

**`chrome_id` 省略示例**：

```json
{
  "action": "SetInstallPlugins",
  "module": "WebDriverModule",
  "args": "{\"installPlugins\":[{\"plugin_name\":\"RXMallHelper\"}]}"
}
```

**`chrome_id` 传空字符串示例**：

```json
{
  "action": "SetInstallPlugins",
  "module": "WebDriverModule",
  "args": "{\"installPlugins\":[{\"plugin_name\":\"RXMallHelper\",\"chrome_id\":\"\"}]}"
}
```

**清空插件列表示例**：

> **备注**：通过自动化安装的插件，清空列表之后需要**清除店铺本地缓存**（`ClearCache`）才能生效。

```json
{
  "action": "SetInstallPlugins",
  "module": "WebDriverModule",
  "args": "{\"installPlugins\":[]}"
}
```

**清空插件并使其生效的推荐流程**（针对目标店铺）：

```
SetInstallPlugins([]) → ClearCache（browserId=mall_id）→ OpenBrowser
```

若店铺已打开，须先 `CloseBrowser` 或依赖 `ClearCache` 自动关店后再 `OpenBrowser`。

响应：`returnObj.success`、`returnObj.msg`

| 常见失败 `msg` | 说明 |
|----------------|------|
| `args 必须为 JSON 对象` | `args` 格式不正确 |
| `缺少 installPlugins 参数` | 未传 `installPlugins` 字段 |
| `installPlugins 必须为数组` | `installPlugins` 不是数组 |
| `installPlugins[n].plugin_name 必须为非空字符串` | 第 n 项插件名无效 |
| `installPlugins[n].chrome_id 必须为字符串` | 第 n 项 `chrome_id` 类型无效（传了非字符串且非空值） |

## GetWebDriver（仅 Selenium）

仅 **Selenium API** 自动化需要；Playwright / CDP **跳过**此接口。

将内核目录中的 `webdriver` 文件复制到指定目录（**不可为磁盘根目录**）。

```json
{
  "action": "GetWebDriver",
  "module": "WebDriverModule",
  "args": "{\"FilePath\": \"H:\\\\webdrivers\"}"
}
```

| args 字段 | 说明 |
|-----------|------|
| `FilePath` | 目标 webdriver 存放目录，不可为根目录 |

响应：`returnObj.success`、`returnObj.msg`

## 注意事项（文档 5.x）

1. 客户端版本须 **≥ 5.2.11**（WebDriver 版）；安装技能时向客户说明「客户使用指南」（见 `SKILL.md`）。
2. **首次**打开店铺会下载内核，建议客户先在站斧客户端手动打开一次；不同内核的店铺需分别手动打开一次后再自动化。
3. 同时安装普通版与 WebDriver 版时，需使用 WebDriver 版。
4. 用 `GetBrowserList` **能取到数据**判断站斧已打开；**禁止**用 `LoadSuccess` 判断。HTTP API 已可达时**勿杀进程重启**；打开/关闭店铺均继续 HTTP；仅目标端口无 HTTP 响应或客户明确要求时才冷启动（固定 12678）。**打开站斧且探测未打开时，立刻清空 `opening_malls.json`**；安装目录须按快捷方式/常见目录查找，找不到则向客户索要。
5. 访问本地 HTTP 服务：单次探测 `timeout=1.5`；冷启动后**立刻轮询** `GetBrowserList`（间隔 0.5s，最多 8s），勿固定干等。打开店铺后仍需延时等待内核启动。
6. 自动创建店铺后再打开，中间需**等待**列表同步。
7. 客户要求**打开**但目标店铺已打开时，须询问是否需要**关闭店铺**；客户明确要求**关闭**时直接 `CloseBrowser` 并清理 `opening_malls.json`。
8. 打开店铺指令（**站斧已打开后**）写入 `opening_malls.json`；OpenBrowser 前 `GetBrowserWebDriver` **单次 5s**，超时仍 `OpenBrowser`。关店 / 关站斧 / **探测站斧未打开**时清理该配置。
9. `OpenBrowser` / OpenBrowser 后 `GetBrowserWebDriver` 失败时，提醒客户确认店铺是否已绑定 IP/设备，以及是否已手动打开过该店铺下载内核。
10. 需默认加载插件时，在 `OpenBrowser` **之前**调用 `SetInstallPlugins`；`chrome_id` 可省略或传 `""`；传 `[]` 可清空插件列表。
11. **清空插件列表**（`installPlugins: []`）后，若插件曾通过自动化安装，须再对该店铺调用 **`ClearCache`** 清除本地缓存后重新 `OpenBrowser`，清空才生效。
12. Agent 阶段 A **只用 Python requests**，禁止为通断探测切换 PowerShell/curl；`taskkill` 后最多等 1s，勿固定等 3s。
