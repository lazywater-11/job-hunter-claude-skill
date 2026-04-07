# job-hunter — Claude Code Skill

> 自动化求职工具：通过真实浏览器控制抓取 Boss直聘 岗位数据，每日定时保存到 Obsidian。

## 功能特点

- **反爬绕过**：控制本机真实 Chrome 浏览器，以用户身份发出请求，对服务器无异于手动操作
- **薪资明文**：拦截 Boss直聘内部 API 响应，获取未混淆的明文薪资（如 `25-40K·13薪`）
- **每日自动化**：配置 cron 任务，指定时间自动运行并存档
- **Obsidian 集成**：结果以 Markdown 表格形式存入 Obsidian vault，支持多设备同步

## 工作原理

```
DrissionPage 控制 Chrome → 拦截 /wapi/zpgeek/search/joblist.json → 解析 JSON → 写入 Obsidian
```

**为什么用 API 拦截而非 DOM 爬取？**
Boss直聘 在页面 DOM 中对薪资字段使用私用区 Unicode 字体混淆，但 API 响应的 JSON 里 `salaryDesc` 是明文，所以必须走 API 拦截路径。

## 安装与使用

### 1. 安装依赖

```bash
pip3 install DrissionPage pyyaml
```

### 2. 安装 Skill

```bash
git clone https://github.com/lazywater-11/job-hunter-claude-skill.git ~/.claude/skills/job-hunter
```

### 3. 启动 Skill

在 Claude Code 中说：

```
帮我找深圳 AI产品经理 的工作
设置每天自动抓取 Boss直聘
```

Skill 会引导你配置目标岗位、城市、薪资门槛、公司偏好和运行时间。

### 4. 首次运行

首次需扫描二维码登录 Boss直聘，之后 Chrome profile 保存 session，后续全自动。

## 输出格式

结果保存为 Obsidian Markdown 表格：

```markdown
# 深圳 AI产品经理 职位 · 2026-04-07

> 共 38 条（月薪上限 >= 25K）

| 职位 | 公司 | 薪资 | 经验 | 规模/阶段 | 区域 | 链接 |
|------|------|------|------|-----------|------|------|
| AI产品经理 | 字节跳动 | 35-60K·15薪 | 3-5年·本科 | 10000+/D轮 | 南山区 | 查看 |
```

## 支持城市

深圳 / 北京 / 上海 / 广州 / 杭州 / 成都

## 常见问题

**薪资显示异常** → 确认使用 API 拦截方式，而非 DOM 爬取

**登录失效** → 删除 `~/.job-hunter-chrome/Default/Cookies` 后重新扫码

## License

MIT
