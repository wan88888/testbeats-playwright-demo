# testbeats-playwright-demo

基于 Playwright 的端到端测试示例项目，集成 [TestBeats](https://testbeats.com) 用于测试结果上报与通知。

## 技术栈

- **Playwright**：浏览器自动化测试
- **TestBeats**：测试结果发布到 Portal，可选推送 Slack/Teams 等
- **Node.js**：LTS
- **GitHub Actions**：CI 运行测试并发布结果

## 项目结构

```
.
├── .github/workflows/playwright.yml   # CI 工作流
├── playwright.config.ts              # Playwright 配置（含 JUnit 报告）
├── testbeats.config.json             # TestBeats 发布配置
├── tests/
│   └── example.spec.ts               # 示例用例
├── test-results/                     # 测试结果（含 junit.xml，gitignore）
└── package.json
```

## 环境要求

- Node.js 18+（推荐 LTS）
- npm

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 安装浏览器（首次或升级后）

```bash
npx playwright install --with-deps
```

### 3. 运行测试

```bash
npx playwright test
```

### 4. 查看报告（可选）

```bash
npx playwright show-report
```

（报告目录为 `playwright-report/`，需先跑过测试生成。）

## TestBeats 集成

测试会生成 JUnit 报告 `test-results/junit.xml`，可通过 TestBeats 发布到 Portal 或通知渠道。

### 配置文件

`testbeats.config.json` 中已配置：

- **项目**：`test1`（需与 TestBeats Portal 中项目名一致）
- **Run 名称**：`playwright-demo`（可在命令行用 `--run` 覆盖）
- **结果来源**：`test-results/junit.xml`
- **API Key**：通过环境变量 `TEST_BEATS_API_KEY` 传入，不要写进配置文件

### 本地发布到 TestBeats

```bash
export TEST_BEATS_API_KEY='你的 API Key'
npx testbeats@latest publish -c testbeats.config.json
```

按时间区分每次运行：

```bash
export TEST_BEATS_API_KEY='你的 API Key'
npx testbeats@latest publish -c testbeats.config.json --run "playwright-$(date +%Y%m%d-%H%M%S)"
```

### 在 Portal 查看

在 [TestBeats Portal](https://app.testbeats.com) 中打开项目 **test1**，即可看到对应 Run 的测试结果。

## CI/CD（GitHub Actions）

工作流文件：`.github/workflows/playwright.yml`。

### 触发方式

- 推送到 `main` / `master`
- 针对 `main` / `master` 的 Pull Request
- 手动触发：Actions 页选择 “Playwright Tests” → “Run workflow”

### 流程概要

1. 使用 Node.js LTS，安装依赖并安装 Playwright 浏览器
2. 运行 `npx playwright test`
3. **无论成功失败**都会执行 TestBeats 发布（`if: always()`）
4. 上传 `playwright-report` 为 Artifact，保留 30 天

### 所需 Secrets

在仓库 **Settings → Secrets and variables → Actions** 中配置：

| Secret 名称             | 说明                    |
|-------------------------|-------------------------|
| `TEST_BEATS_API_KEY`    | TestBeats API Key（必填）|
| `SLACK_MVP_URL`         | 若在 TestBeats 中配置了 Slack 目标且使用该变量则必填 |

未配置 `TEST_BEATS_API_KEY` 时，TestBeats 发布步骤会失败；未用 Slack 则可只配 API Key。

## 配置说明

### Playwright（`playwright.config.ts`）

- 测试目录：`./tests`
- 报告：控制台 `list` + JUnit 输出到 `test-results/junit.xml`
- CI 下：禁止 `test.only`、失败重试 2 次、单 worker
- 当前仅启用 Chromium；可取消注释以启用 Firefox、WebKit 等

### TestBeats（`testbeats.config.json`）

- 通过 `targets` 可增加 Slack、Teams 等，详见 [TestBeats 文档](https://docs.testbeats.com)。
- 命令行参数会覆盖配置文件中的同名字段（如 `--project`、`--run`）。

## 添加与维护用例

- 在 `tests/` 下新增或修改 `*.spec.ts`。
- 使用 `test()` 与 `expect()` 编写用例，参考 `tests/example.spec.ts`。
- 本地开发时可使用 `npx playwright test --ui` 打开 UI 模式调试。

## 许可证

ISC
