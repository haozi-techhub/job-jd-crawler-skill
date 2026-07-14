# Job JD Crawler Skill

一个同时兼容 **Codex** 与 **Claude Code** 的招聘 JD 自动抓取 Skill。

只需要提供：

- 目标城市
- 目标月薪区间
- 目标岗位

Skill 会自动完成能力选择、搜索词扩展、招聘网站读取、断点续跑、限速保护、去重补齐、相关性审核和结果导出。

## 使用示例

```text
使用 job-jd-crawler，抓取上海、杭州，月薪 30–50K 的 AI 产品经理，目标 200 条。
```

也可以省略目标数量：

```text
帮我抓深圳、广州，40–70K 的大模型算法工程师 JD。
```

默认目标为 200 条，单次运行最长 3 小时，数据源为 BOSS 直聘和 51job。

## 核心能力

- 输入城市、薪资和岗位后自动生成抓取配置。
- 自动扩展岗位搜索词与相关性证据词。
- 优先使用 Codex / Claude Code 已有的安全浏览能力。
- 宿主能力不足时降级到 [`opencli`](https://github.com/jackwener/opencli)。
- 缺少 `opencli` 时先请求用户授权，再执行安装。
- 所有网站请求全局串行，每次请求完成后等待 30–33 秒。
- 遇到验证码、登录失效、403、429 或风控提示立即保存断点并停止。
- 支持中断后从最近断点继续。
- 支持同站、跨站和匿名公司重复 JD 合并。
- 删除重复记录后自动补抓，确保目标数量是去重后的数量。
- 将证据不足的结果标为“邻近方向—人工复核”。
- 通用输出为 JSONL 和 CSV；Codex 可进一步生成并验证 Excel。

## 工作流程

```mermaid
flowchart LR
    A[输入城市、薪资、岗位] --> B[生成搜索配置]
    B --> C{宿主原生能力可用?}
    C -- 是 --> D[使用 Codex / Claude 浏览能力]
    C -- 否 --> E[检查或安装 opencli]
    D --> F[串行抓取并保存断点]
    E --> F
    F --> G[去重与相关性审核]
    G --> H{唯一岗位达到目标?}
    H -- 否 --> F
    H -- 是 --> I[JSONL / CSV / Excel]
```

## 安装

### 共享安装，同时供 Codex 与 Claude Code 使用

```bash
git clone https://github.com/haozi-techhub/job-jd-crawler-skill.git
mkdir -p ~/.agents/skills ~/.codex/skills ~/.claude/skills
cp -R job-jd-crawler-skill/job-jd-crawler ~/.agents/skills/job-jd-crawler
ln -s ../../.agents/skills/job-jd-crawler ~/.codex/skills/job-jd-crawler
ln -s ../../.agents/skills/job-jd-crawler ~/.claude/skills/job-jd-crawler
```

如果目标软链接已经存在，不要重复创建。

### 仅安装到 Codex

```bash
cp -R job-jd-crawler ~/.codex/skills/job-jd-crawler
```

### 仅安装到 Claude Code

```bash
cp -R job-jd-crawler ~/.claude/skills/job-jd-crawler
```

## opencli 降级能力

当 Codex 或 Claude Code 的原生浏览能力无法稳定获取完整 JD 时，Skill 会检查 `opencli`：

```bash
opencli doctor
```

如果尚未安装，在用户确认后使用：

```bash
npm install -g @jackwener/opencli
```

安装后需要连接 Browser Bridge，并由用户在浏览器中完成招聘网站登录。Skill 不读取或索取账号密码。

允许的招聘操作只有：

- `boss whoami`
- `boss search`
- `boss detail`
- `51job search`
- `51job detail`

禁止投递、打招呼、聊天、交换联系方式或其他账号写操作。

## 输出文件

每次任务会生成独立输出目录：

```text
outputs/job-jd-<timestamp>/
├── crawl-state.json   # 断点、请求日志、候选与拒绝原因
├── jobs.jsonl         # 去重后的完整机器可读岗位
├── jobs.csv           # UTF-8 BOM 表格文件
└── *.xlsx             # 宿主具备可靠表格能力时生成
```

Excel 建议包含：

1. 分类汇总
2. 岗位总表
3. JD 详情
4. 运行说明

## Skill 结构

```text
job-jd-crawler/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── scripts/
│   ├── preflight.mjs
│   ├── configure-run.mjs
│   ├── crawl-jobs.mjs
│   ├── job-tools.mjs
│   ├── checkpoint.mjs
│   └── export-csv.mjs
└── references/
    ├── provider-routing.md
    └── output-schema.md
```

## 脚本职责

| 脚本 | 作用 |
| --- | --- |
| `preflight.mjs` | 检查 `opencli`、Browser Bridge 和招聘适配器 |
| `configure-run.mjs` | 把城市、薪资和岗位转换为抓取配置 |
| `crawl-jobs.mjs` | 搜索、读取完整 JD、限速、断点续跑和去重 |
| `job-tools.mjs` | 薪资解析、筛选、分类、文本相似度和重复判断 |
| `checkpoint.mjs` | 原子保存 JSON 状态与 JSONL |
| `export-csv.mjs` | 将最终结果导出为通用 CSV |

## 安全原则

- 只读，不执行任何招聘账号写操作。
- 不并行访问招聘网站。
- 不绕过验证码、登录验证或风控机制。
- 普通临时错误采用 2/5/15 分钟退避。
- 每条详情完成后立即保存断点。
- 全程监督进程，不把长时间抓取任务无人值守地留在后台。

## 验证状态

该 Skill 已完成：

- Codex 官方 Skill 结构校验
- 全部 Node.js 脚本语法检查
- AI 产品经理配置 dry-run
- 大模型算法工程师配置 dry-run
- 200 条岗位 CSV 导出测试
- `opencli`、Browser Bridge、BOSS 和 51job 适配器预检
