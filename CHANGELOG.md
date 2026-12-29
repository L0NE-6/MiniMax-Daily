# Changelog

## v1.2.0 - 2026-12-29

- 签到状态与领取请求补上必填的 `timezone_id=Asia/Shanghai` 查询参数（可用
  `MINIMAX_TIMEZONE_ID` 覆盖）：缺少时服务端会在 HTTP 200 下返回
  `base_resp.status_code=1406010011 invalid timezone_id`。
- 国际站签到受限回执归类为 `INACTIVE`：`1406011050`（需有效付费套餐）与
  `1406010471`（账号当前不可领取），不再当作状态接口异常。
- 领取 / 已签后通过 `credit/details` 回读当前积分余额并写入报告。
- 新增 `MINIMAX_TIMEZONE_ID` 环境变量说明与离线测试（时区参数、国际站受限码、余额回读）。

## v1.1.0 - 2026-11-24

- Added `MINIMAX_SITE=global` for the international MiniMax Code site
  (`agent.minimax.io` / `account.minimax.io`).
- Scoped OAuth credential discovery to the selected site region (`cn` or `en`).
- Added realUserID resolution from `MINIMAX_REAL_USER_ID`, desktop config, or
  the account identity API.
- Updated device-flow credential storage and state generation for the selected
  region.
- Added tests for site profiles and identity fallback.

## v1.0.0 - 2026-11-23

- Introduced the MiniMax Code sign-in implementation as an original L0NE-6
  project.
- Kept the original six sign-in tests and added the independent repository
  structure, Chinese and multilingual documentation, MIT licensing, third-party
  notices, donation assets, and GitHub Actions workflow.
- Added `MINIMAX_AUTH_JSON` handling for manual GitHub Actions runs. The secret
  is written only to `RUNNER_TEMP/auth.json`; public repositories do not persist
  rotated tokens.
