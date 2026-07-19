# Cloudflare Workers 后台任务中继

用户把自己的中继部署到 **自己的 Cloudflare 账号**。棉花糖机官方不接收聊天正文与 API Key；数据只经过用户选择的 Cloudflare 与模型服务商。

## 手机能不能操作？

可以。理想流程约 2–3 分钟：

1. 手机打开棉花糖机 → 设置 → 后台任务中继 →「部署到 Cloudflare」
2. 登录 Cloudflare，授权 GitHub（建议勾选 **All repositories**），点 Deploy，填写一串访问令牌（`ADMIN_TOKEN`）
3. 部署成功后打开中继的 `/setup` 页，在页面内输入令牌并点「复制配置」
4. 回到棉花糖机粘贴导入并测试

Cloudflare 授权页在手机浏览器里也能走完，但小屏会挤一些；**有电脑会更顺，不是必须。**

## 一键部署

中继使用独立公开模板仓库，不需要开放棉花糖机主仓库：

```text
https://deploy.workers.cloudflare.com/?url=https://github.com/zznnll588546-wq/marshmallow-cloudflare-relay
```

部署时只会提示填写 `ADMIN_TOKEN`（访问令牌）。**不要**把模型 API Key 写进 Cloudflare Secret——App 会按当前 API 管理里的线路，把完整请求与上游配置加密成任务包后提交。

### 若提示 Failed to get repository contents

常见原因是 Cloudflare ↔ GitHub 授权不完整，而不是模板仓库私有：

1. 打开 [GitHub → Settings → Applications → Cloudflare Workers](https://github.com/settings/installations)，把仓库访问改成 **All repositories**，或至少包含你准备新建的 fork。
2. 先 [Fork 本仓库](https://github.com/zznnll588546-wq/marshmallow-cloudflare-relay/fork) 到自己的 GitHub，再用：

```text
https://deploy.workers.cloudflare.com/?url=https://github.com/<你的用户名>/marshmallow-cloudflare-relay
```

3. 仍失败时，用电脑命令行部署（见下方「本地开发 / 命令行部署」）。

## 费用

个人轻量使用常落在 Workers 免费额度内，但长上下文解析会消耗 CPU。Cloudflare Free 的单次请求 CPU 仅约 10ms，长对话更容易撞限。

建议：

- 先试用 Free；
- 若长回复经常失败，把该账号升级到 Workers Paid（约 $5/月）。

政策与额度以 Cloudflare 当前说明为准。

## 本地开发 / 命令行部署

```bash
git clone https://github.com/zznnll588546-wq/marshmallow-cloudflare-relay.git
cd marshmallow-cloudflare-relay
npm i
cp .dev.vars.example .dev.vars
# 编辑 .dev.vars 填 ADMIN_TOKEN
npx wrangler login
npx wrangler d1 create marshmallow-relay-db
# 把返回的 database_id 填进 wrangler.json
npx wrangler queues create marshmallow-relay-jobs
npm run deploy
```

## 隐私要点

- 中继部署在用户自己的 Cloudflare 账号
- 官方无法查看任务内容与令牌
- D1 与 Queue 只保存 AES-GCM 密文；Worker 调用模型时会在运行内存中短暂解密
- 这不是针对 Cloudflare 运行环境的端到端加密：Worker 执行请求时必须解密，Cloudflare 仍属于用户选择的数据处理方
- `ADMIN_TOKEN` 同时用于访问鉴权与派生密钥；请使用随机长令牌并妥善备份，丢失或轮换后，旧任务密文将无法恢复
- 请求密文在任务结束后清除；结果密文按 TTL（默认 1 小时）删除
- 定时清理过期行
- 切换 App 内 API 线路无需重新部署 Worker
- App 活跃时会把聊天自动推进编译成版本化定时计划；Cron 到点后即使页面已休眠也会执行
