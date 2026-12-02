# IDMP 医疗质量指标数据管理平台前端

IDMP Frontend 是医疗质量指标数据管理平台的 Web 前端，用于数据资产配置、因子与指标生命周期管理、场景配置、计算任务跟踪、指标分析和结果下钻。

此目录包含前端开发、自动化测试和静态站点构建所需的代码。要完成业务联调，还需准备与当前前端兼容的后端、授权账号及对应的业务数据。

## 技术栈

- Vue 3.5
- Vue Router 4.6
- Element Plus 2.13
- ECharts 5.6
- GridStack 13.2
- Vite 6.4
- pnpm 11.17.0
- JavaScript 与 Vue 单文件组件

## 远程仓库

主线仓库的远程名为 `origin`。本地 `main` 跟踪 `origin/main`。从本目录执行以下命令可查看远程地址与跟踪关系。

```powershell
git remote get-url origin
git branch -vv
```

首次获取源码时，使用项目维护方提供的仓库地址替换占位值，在准备存放项目的父目录执行克隆。

```powershell
$repoUrl = '<repository-url>'
git clone --branch main $repoUrl IDMP-Frontend
```

在已有克隆中同步主线前，先用 `git status --short` 检查工作区，再执行 `git switch main` 和 `git pull --ff-only`。Git 远程地址用于获取源码，SCP 目标由站点部署配置提供。

## 快速开始

在本目录执行以下命令。Node.js 24 和 pnpm 11.17.0 与当前的 CI 配置一致。命令会保留已有的 `.env.local`。

```powershell
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
pnpm install --frozen-lockfile
pnpm dev
```

开发服务默认监听 `http://localhost:5173/`。

## 测试与构建

```powershell
# 运行 Node 自动化测试
pnpm test

# 验证真实数据边界与页面状态（浏览器用例拦截 API，不写入真实后端）
pnpm run test:real-data
pnpm run test:e2e:real-data

# 生成生产构建
pnpm run build:prod

# 本地预览生产构建
pnpm preview
```

浏览器用例需要 Chrome，可用 `CHROME_PATH` 指定可执行文件。运行面向真实后端的脚本前，按脚本说明核对目标环境、所需权限和数据写入行为。

## API 配置

本地配置从 [.env.example](./.env.example) 开始。以下配置使用同源 API，开发代理地址由开发者按需填写。

```dotenv
VITE_API_BASE_URL=/api/v1
VITE_API_PROXY_TARGET=
VITE_PUBLIC_BASE=/
```

| 变量 | 用途 |
| --- | --- |
| `VITE_API_BASE_URL` | 浏览器请求的 API 前缀，默认 `/api/v1` |
| `VITE_API_PROXY_TARGET` | Vite 开发服务器的代理目标，填写获准访问的后端源地址。代理规则匹配 `/api/v1`，生产站点由 Web 服务转发 |
| `VITE_PUBLIC_BASE` | 前端资源和路由的公开基路径，默认 `/`。部署到子路径时在构建前设置 |

### 看板接口与存量配置

看板目录、定义、查询、编辑保存和发布使用现有服务端接口。目录为空时可以创建服务端看板；接口失败时重试当前请求。旧的预览环境变量和 URL 演示参数不再提供数据，浏览器中保留的演示 Schema 也不会恢复为业务看板。

科室全局筛选通过共享科室字典显示名称，查询与下钻继续使用稳定编码。前端依据已知字段契约及指标版本的组织路径，将筛选映射到各数据源的实际成员字段；候选来源不决定作用范围，组件的忽略或不继承设置继续生效。字典加载失败时显示错误及重试，字典中不存在的历史编码保留原编码，不推测名称。

`pnpm run test:dashboard-department` 验证字段映射与作用范围。真实环境验收脚本及其读写边界应以对应测试文件和受控验收说明为准，不在 README 中固定业务看板或环境对象。

## 当前能力

### 数据资产与标准化

- 来源元数据同步、源表与物理字段查询。
- 数据域、语义表和语义字段配置。
- 默认时间字段及字段业务角色维护。
- 值集、值集版本和值项生命周期管理。
- 语义字段值集绑定、源值画像及转换规则配置。

主要入口：

- `/data/sources`
- `/data/domains`
- `/data/value-sets`

### 因子与因子模板

- 因子目录、详情和版本查询。
- 因子 DSL 配置、编译、试算、结果读取和发布。
- 删除影响检查、软删除、回收站和恢复。
- 因子模板目录、版本、校验、发布和模板实例化。

主要入口：

- `/factor`
- `/factor/templates`
- `/factor/recycle-bin`

### 指标管理

- 指标目录、筛选、表格与卡片视图。
- 指标、指标版本及公式生命周期。
- 公式编译、试算、发布和正式计算入口。
- SQL 指标导入、指标映射以及指标版本关联政策文件。
- 下钻能力预检、路径和最大层级配置。
- 删除影响检查、软删除、回收站和恢复。
- 指标目录和详情中的已发布场景引用统计。

主要入口：

- `/indicator`
- `/indicator/edit/:id?`
- `/indicator/view/:id`
- `/indicator/recycle-bin`
- `/indicator/import/sql`
- `/mapping`
- `/policies`

### 场景管理

- 场景及场景版本管理。
- 关联已发布指标版本，保存草稿、校验与发布。
- 已发布版本只读、创建新草稿及版本冲突处理。

主要入口：

- `/scenarios`
- `/scenarios/:scenarioId/edit`

### 计算、分析与下钻

- 计算批次创建、异步任务查询和批次详情。
- 批次取消，以及失败、跳过和取消节点的恢复入口；具体可重试状态以服务端返回为准。
- 本地布局草稿与服务端看板的管理、查询、保存和发布。
- 月度、季度、年度及自定义月份区间看板查询；指标趋势、维度结果和正式结果入口。
- 指标分析 PDF 导出。
- 组织、病种等路径下钻以及因子结果追溯。

主要入口：

- `/calc`
- `/dashboard`
- `/dashboard/manage`
- `/analysis`
- `/analysis/drill`

### 认证与系统管理

- `/login` 提供工号、密码登录，`/system` 提供会话与用户角色管理。
- Bearer Access Token 请求认证。
- 现有会话模块支持当前用户读取、Refresh Cookie 与 CSRF Token 刷新，以及并发 401 后的单次刷新和原请求重试。
- 当前会话退出和全部会话退出。
- 用户列表及角色管理入口。

集成版本启用统一登录与路由授权，支持密码登录、会话恢复、平台单点登录和科室受限看板入口。菜单、路由和按钮依据后端返回的授权展示，数据范围仍由后端校验。医疗看板通过独立受限接口查询，不回退到管理接口。

主要入口：

- `/system`
- `/auto-login`
- `/medical-dashboard`

### 预警中心

- 基于正式指标结果创建阈值、趋势和波动预警规则，支持嵌套条件与总体或分组结果范围。
- 规则经草稿、发布、启用后参与评估；查看事件详情、分组成员、统计周期和站内投递记录。
- 当前界面只提供站内通知，其他通知渠道及目标环境的权限、调度和端到端行为需分别验收。

主要入口：`/alerts`。

## 数据来源与页面状态

业务数据来自真实接口。加载中、空结果和失败状态分别展示，失败时提供重试；缺失字段显示未知或占位符，不补造业务记录、版本、周期或计算数值。顶部仅在看板页面保留真实看板选择器，通用页面不再展示没有筛选作用的固定全局场景。

历史固定数据移到 `test/fixtures/frontend/`，供图表、计算和适配器测试使用。正常枚举、布局配置、样式示意和测试夹具保留；旧演示页面已从源码删除。新增页面回归命令为 `pnpm run test:e2e:real-data`，验证 API 失败、重试、空结果、真实结果和旧配置处理；依赖历史演示入口的旧浏览器脚本不再适用于当前业务入口。

正式验收仍需针对实际部署的后端验证；测试中注入的接口响应不代表真实后端已经通过验收。

### 看板环形图下钻

看板中有同源组织下钻上下文的饼图支持原地展开和面包屑返回，路径遵循结果快照配置，最多到医师；没有上下文的构成图不补造入口。图表与数据表共用当前层数据，绘图度量遵循组件绑定；分子值和指标值保持各自业务含义。刷新、筛选或编辑切换会重置临时下钻状态。

下钻使用在线详细设计的 `POST /api/v1/analysis/results/{resultId}/drill/search`，携带同源快照，区别于离线 DOCX 中的 GET 示例。每页不超过 200 条，整层最多收集 500 条；超限、缺失分子、重复组织或不完整分页仅显示带原因的分页表格。上下文冲突及接口错误不回退为演示成功。

真实联调需要看板提供同源 `drillTarget`，下钻响应提供根结果、快照、指标版本、当前层、父组织上下文、分子和可靠分页信息。只有 `value` 的排名不能替代分子；缺失这些字段属于后端依赖。旧 `source=mock` 下钻链接已停用，需要从真实计算结果重新进入。

## 项目结构

```text
src/
├─ idmp/
│  ├─ api/          API 请求、业务模块和数据适配器
│  ├─ auth/         登录、会话恢复与权限
│  ├─ charts/       图表主题及展示辅助
│  ├─ components/   通用业务组件
│  ├─ features/     分析、看板和数据资产能力
│  ├─ layout/       应用布局与导航
│  ├─ styles/       全局样式
│  ├─ utils/        校验、DSL 与错误处理工具
│  └─ views/        业务页面
├─ router/          路由定义
├─ App.vue
└─ main.js
public/             静态资源
test/               单元、组件与浏览器测试
docs/               设计、操作与验收资料
tools/              本地联调辅助工具
```

## 安全与脱敏要求

仓库及其文档不得包含以下内容：

- 内网或公网真实 IP、域名、端口和服务拓扑。
- 本机绝对目录、服务器目录、共享盘路径和部署账号。
- 用户名、密码、Access Token、Refresh Token、Cookie、密钥或连接串。
- 患者、医务人员或其他自然人的身份信息和业务明细。
- 可定位真实联调环境的资源 ID、批次 ID、对象数量、日志或截图。
- 未经脱敏的数据库表样例、请求响应、错误堆栈和追踪信息。

提交日志、Issue、演示截图和测试附件也应遵守同一规则。示例统一使用语义化占位符或本地同源地址；敏感配置通过受控环境变量或密钥管理服务提供。

## 当前边界

- 公式编辑器已支持嵌套结构、函数与统计量；具体公式仍须通过服务端校验、编译和真实结果核对。
- 场景批量计算、场景结果和跨场景对比尚未形成完整闭环。
- 数据采集、完整清洗转换和独立数据质量模块尚未完整交付。
- 浏览器本地布局与服务端看板并存；本地草稿不会自动成为已发布服务端看板。
- 指标分析支持 PDF 导出，预警支持站内通知；其他导出格式和外部通知渠道需按各自接口验收。
- 统一登录、菜单、路由和按钮授权已接入；目标环境的字段及数据范围权限仍需专项验收。
- 患者或记录级下钻仍需完善访问目的、脱敏、数据范围和审计控制。
- 仓库包含单元、组件、浏览器及真实环境验收脚本；已有验收记录不能替代目标部署的回归、性能、安全和权限验证。

## 构建与部署原则

在受控环境执行测试和生产构建，整套交付同一次构建生成的静态资源。部署前核对前端提交、后端版本、数据库迁移和运行配置。公开访问路径由 `VITE_PUBLIC_BASE` 决定，后端地址由网关或 Web 服务提供。

### 前端打包交付

工作区 `releases/frontend/` 中有两种现成格式。

| 形式 | 包内结构和配套文件 |
| --- | --- |
| 静态制品 ZIP | 参考 `releases/frontend/2026-11-11/`。ZIP 根目录直接包含 `index.html`、`assets/` 和 `dashboard-backgrounds/`。同名 `.sha256` 保存校验和，`.build-info.json` 记录构建信息 |
| 完整前端交付 ZIP | 参考 `releases/frontend/2026-11-13/`。ZIP 含版本目录，其下的 `frontend/web/` 存放静态文件，`frontend/nginx/` 存放服务器示例配置，`frontend/README.md` 记录部署说明 |

整套系统交付包位于工作区 `releases/full/`，其中还可能包含后端和数据库备份，按对应版本的交付说明处理。只发布前端页面时使用静态制品或完整前端交付包里的 Web 文件。

以下 PowerShell 示例在主线前端目录执行，生成静态制品 ZIP 和两个配套文件。根路径部署使用 `/`，子路径部署时在构建前将 `VITE_PUBLIC_BASE` 改成浏览器访问的路径，例如 `/idmp/`。

```powershell
$env:VITE_PUBLIC_BASE = '/'
$env:VITE_API_BASE_URL = '/api/v1'

pnpm install --frozen-lockfile
if ($LASTEXITCODE -ne 0) { throw '依赖安装失败' }
pnpm test
if ($LASTEXITCODE -ne 0) { throw '前端测试失败' }
pnpm run build:prod
if ($LASTEXITCODE -ne 0) { throw '生产构建失败' }

$commit = (git rev-parse --short HEAD).Trim()
$dirty = @(git status --porcelain).Count -gt 0
$releaseName = "idmp-frontend-$(Get-Date -Format yyyyMMdd)-$commit"
if ($dirty) { $releaseName += '-dirty' }
$output = Join-Path (Get-Location).Path ".tmp\release-packages\$releaseName"
New-Item -ItemType Directory -Path $output -Force | Out-Null
$zipName = "$releaseName.zip"
$zip = Join-Path $output $zipName

Compress-Archive -Path .\dist\* -DestinationPath $zip -ErrorAction Stop
$digest = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant()
[IO.File]::WriteAllText((Join-Path $output "$releaseName.sha256"), "$digest  $zipName`n")

[ordered]@{
  commit     = $commit
  dirty      = $dirty
  publicBase = $env:VITE_PUBLIC_BASE
  apiBase    = $env:VITE_API_BASE_URL
  zip        = $zipName
  bytes      = (Get-Item -LiteralPath $zip).Length
  sha256     = $digest
  build      = 'pnpm run build:prod'
  tests      = 'pnpm test'
} | ConvertTo-Json | Set-Content -LiteralPath (Join-Path $output "$releaseName.build-info.json") -Encoding utf8
```

交付时将三个同名文件一同保存到工作区 `releases/frontend/` 的对应日期目录。接收后用 `Get-FileHash -Algorithm SHA256` 计算 ZIP 的摘要，与 `.sha256` 第一列核对。需要完整前端交付包时，将同一批 `dist/` 文件放入 `frontend/web/`，再附上脱密的 Nginx 示例配置和本次部署说明。

### 静态站点部署

在主线前端目录运行 `pnpm run build:prod`。构建成功后，在 PowerShell 中执行以下命令。将占位值替换为本次部署使用的 SSH 账号、主机和服务器上的现有站点目录。

```powershell
$deployUser = '<ssh-user>'
$deployHost = '<ssh-host>'
$webRoot = '<remote-web-root>/'
scp -r .\dist\* "${deployUser}@${deployHost}:$webRoot"
if ($LASTEXITCODE -ne 0) { throw '前端文件上传失败' }
```

`dist\*` 上传的是 `dist/` 里面的文件。上传完成后，远程站点目录应直接包含 `index.html`、`assets/` 等静态资源。通过 ZIP 交付时，将 ZIP 根目录或 `frontend/web/` 下的内容部署到同一层级。直接 SCP 属于原地覆盖，上传期间入口文件和资源可能处于不同版本，适合在维护窗口执行。若站点采用版本目录切换，先上传到新目录并验证，再由部署方切换站点指向。

Nginx 需将应用路由回退到站点的 `index.html`，并代理后端接口。下面是子路径部署示例，按实际站点配置替换占位值。根路径站点对应的 `VITE_PUBLIC_BASE` 为 `/`。

```nginx
location /<public-path>/ {
  alias <frontend-root>/;
  try_files $uri $uri/ /<public-path>/index.html;
}

location /api/v1/ {
  proxy_pass <backend-upstream>/api/v1/;
}
```

发布后打开站点并刷新一个应用内部路由，确认页面、哈希静态资源和 `/api/v1` 均可访问，再验证登录、看板列表和正式结果查询。

## 许可证

前端许可证见 [LICENSE](./LICENSE)。
