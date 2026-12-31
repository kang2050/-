# 仙侣情缘·舞台背景视频

## 启动
- `待补充` — 端口 6250

## 环境一致性
- Web / API / 后台服务 / 全栈 App 项目必须以本地 Docker 为准：`docker compose up --build`
- 宿主机 `npm run dev` / `pnpm dev` / `python main.py` 只能作为临时开发辅助，不算交付验证
- 第一次形成可运行代码时，必须补齐 `Dockerfile`、`docker-compose.yml` 或等价 compose 文件、`.dockerignore`、`.env.example`
- Docker Compose 长挂项目必须在主 `docker-compose.yml` / `compose.yml` 显式写 `name: <runtime-slug>`；`runtime-slug` 要和 `.project.json.runtime.slug`、容器/网络/volume 前缀、VPS 目录保持一致
- 线上部署必须复用同一套 Docker 构建逻辑；`git push` 本身不等于线上容器更新
- 如果本项目属于静态研究页、纯文档、macOS / iOS 原生 App、GPU / GUI / 特殊硬件例外，必须在这里写清原因和实际运行环境

## 部署事实
- 平台：待定
- 发布状态：未部署
- 主站 / 前端：待定
- API / 后端：待定
- 文档 / 解析：待定
- 管理后台：待定

## 快捷登录
- 登录地址：待补充
- 用户名：待补充
- 密码：待补充
- 说明：这里只写项目专属网页登录；数据库密码、API Key、服务器 root 密码不要写这里

## 元数据回写清单（触发器 → 同一次任务内写完，否则任务不算完成）

| 触发动作 | 必须写入 `.project.json` |
|---|---|
| 部署上线 / 绑定域名 / 新增或修改公网地址 | `urls[]` 加/改一条 |
| 设置 basic auth / 创建演示账号、分享账号 | `quick_login` |
| 下线部署 / 换域名 / 改密码 | 同步删/改对应条目 |

格式照抄（字段名不要自创）：

```json
"urls": [
  {"type": "app", "url": "https://xxx.kang-kang.com", "label": "线上"},
  {"type": "docs", "url": "https://xxx-docs.kang-kang.com", "label": "解析"}
],
"quick_login": {"label": "Basic Auth", "url": "https://xxx.kang-kang.com", "username": "kang", "password": "<真实密码>", "note": ""}
```

- 写完自检：`python3 -c "import json;json.load(open('.project.json'))"`
- 看板卡片的链接与「账号」一键复制章全靠这份文件，漏写 = 看板看不到部署、账号密码没法一键分享
- 仓库内存在 App 源码或构建入口时，必须能在看板显示 `App` 标记；自动检测不准时，手动写 `.project.json.app_artifacts`
- 不能入库的敏感登录：写 `.project.json.credentials` 引用，不许伪造 `quick_login`
- 部署完成后，`RULES.md` 和 `.project.json` 必须同一次任务一起更新

## 环境变量
- `.env.example` 必须列出项目运行所需变量名
- 本地 `.env` 可作为部署运行时配置来源，但不得提交进 Git
- 部署时默认可以携带本地测试运行数据和密钥；助手只需先提醒风险，除非用户明确说“不带密钥 / 不带数据”
- 密钥只能进入服务器 env / Coolify 加密变量 / 运行时配置，不得写入 `.project.json.quick_login` 或聊天日志

## 规则
- 全项目规则真源：`/Users/kangwan/Projects/code/20260317-rules-dashboard/RULES.md`
- 版本发布规则：`/Users/kangwan/Projects/code/20260317-rules-dashboard/rules/04-版本发布规则.md`
- 不允许编造不存在的部署域名、账号、密码
- 没有公网地址时，`.project.json.urls` 保持空数组
- 任何部署或域名变化，都要先改元数据，再视为任务完成

## 注意事项
- 待补充
