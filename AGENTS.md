# AGENTS.md — ucp-vending-machine

> 独立 UCP 商家 Worker（把贩卖机封装为 UCP merchant）。Project Vend 的**出货侧主路**（软件路，ADR-14）。
> 本文件供**独立开发本 repo 的 Agent** 上手；完整 API 见 [API.md](API.md) / [README.md](README.md)。

## 角色定位
- harness 作 **UCP 买方** 调用本服务完成出货：`token → cart → checkout → complete → 出货回执`。
- 对应 harness 的 `fulfillment`/`device` 能力 + `catalog`（`UVM_URL` 指向本服务，需 `UVM_CLIENT_ID/SECRET`）。
- 两种模式：**Mock**（默认，进程内模拟出货时序）/ **硬件桥**（设 `HARDWARE_GATEWAY_URL` 把 `/complete` 代理到真实 WM800 UCP 适配器）。

## 技术栈 / 绑定（`wrangler.jsonc`）
- TS + Cloudflare Worker，`src/index.ts`。
- **KV** `VM_KV`（catalog 存储）· **Durable Object** `DASHBOARD: DashboardRoom`（`/ws` 实时看板）· **ASSETS**（内嵌运营看板 `public/`）。
- `migrations: [{tag:"v1", new_classes:["DashboardRoom"]}]`。
- **`account_id` 写在 `wrangler.jsonc` 里**（部署时 wrangler 直接读，CI 无需额外给 account id）。
- `merchant_id = vm-001`，`currency = CNY`。

## UCP flow / 关键端点
```
GET  /.well-known/ucp                  discovery（merchant_id / token_endpoint / capability URLs）
POST /oauth/token                      client_credentials → Bearer（受保护端点都要）
GET  /catalog                          公开商品列表（KV）
POST /cart-sessions                    建购物车 🔒
POST /checkout-sessions                由 cart 建 checkout 🔒
POST /checkout-sessions/{id}/complete  触发出货 🔒
GET  /orders/{id} · /orders/{id}/events 订单状态 + SSE 事件流 🔒
GET  / · /dashboard · /ws              内嵌运营看板（HTML + WebSocket）
GET  /health                           {status:"ok", time}
```
**Mock 场景按 lane 号**：100–199 正常出货时序；其它号段模拟异常（见 README 表）。

## OAuth 凭证
受保护端点要 `client_credentials` 的 `client_id/secret`。**线上凭证配在部署的 worker 里**（不是仓库里的 `demo/demo`——那是旧 `vending-protocol` mock）。harness 联调时把真实值填进 `UVM_CLIENT_ID/UVM_CLIENT_SECRET`。

## 开发 / 测试 / 部署
```bash
npm install
npm run dev
npm run deploy    # 需 wrangler 已登录；或走 CI
```

## CI/CD（GitHub Actions，本 repo 自带 `.github/workflows/ci.yml`）
- push `main` → typecheck → deploy（wrangler）→ 冒烟（curl `/.well-known/ucp` 含 `merchant_id`）。
- secret **`CLOUDFLARE_API_TOKEN`**：因有 **KV 绑定**，token **必须含 Workers KV Storage:Edit**（外加 Workers Scripts），否则 deploy 报 `code 10023 kv bindings require kv write perms`。account_id 已在 `wrangler.jsonc`，无需在 workflow 额外给。

## 不可破坏的契约（harness / 看板依赖）
- `GET /health` 返回含 `"status":"ok"`（状态看板按 `status==="ok"||ok===true` 判活）。
- discovery 的 `merchant_id`、规范路径 `/cart-sessions` `/checkout-sessions` `/complete`、`price_fen`/`lane_id` 字段是 harness UCP 买方适配器与 `protocols.md §3.4` UCP 合规清单依赖项。
- **金额整数分**。出货幂等（同 trade_no 不重复）。

## 关系
出货真机路（M2）= `weimi/WM800`，与本软件路**单一权威互斥**（INV-19，不同时扣款+出货）。同族服务见 `vending-status-dashboard` 监控列表。
