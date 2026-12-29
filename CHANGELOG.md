# 排班更新日志

按澳门时间倒序记录。可搜索排班日期（如 `2027-01-18`）或人员编号。编号按该次提交中 `index.html` 的数组顺序从 01 起算，P 对应 PEOPLE，R 对应 ROSTER。查旧记录时以当时版本为准。

[查看所有更新及逐行差异](https://github.com/CAOPEILIN/shift-calculator/commits/main/index.html) · [查看每条日志对应的提交](https://github.com/CAOPEILIN/shift-calculator/blame/main/CHANGELOG.md)

## 2026-12-29 · 2027 年 1 月修订版（29/12）

与[上一版](https://github.com/CAOPEILIN/shift-calculator/commit/61f2d3e11d8d3403e02e5b60e212ffb56af8ba15)相比，3 人、3 个日期，共 6 格调整。两个个人日历、12 月班表、界面和闹钟均未变。

| 排班日期 | 编号 | 原班次 | 新班次 |
| --- | --- | --- | --- |
| 2027-01-05 | R04 | J1 | DO |
| 2027-01-05 | R08 | DO | J1 |
| 2027-01-18 | R04 | DO | J1 |
| 2027-01-18 | R08 | G | C1 |
| 2027-01-26 | R03 | C | G |
| 2027-01-26 | R08 | ALG（半天年假、半天 G） | DO |

核对了 11 人 × 31 天，共 341 格。用脚本模拟两个个人页面逐日选取日期，62 次名单核对均通过。1 月 26 日保留 K 半天班和公司年会提示。

## 之前的更新

| 更新时间 | 变更 | 提交 |
| --- | --- | --- |
| 2026-12-29 01:35 | 同步夜班状态和小组件，分开统计年假与无薪假 | [61f2d3e](https://github.com/CAOPEILIN/shift-calculator/commit/61f2d3e11d8d3403e02e5b60e212ffb56af8ba15) |
| 2026-12-29 01:19 | 修正 1 月班表、半天班和跨日状态 | [3a8853a](https://github.com/CAOPEILIN/shift-calculator/commit/3a8853a736a651317adc8e00779241902b347f5b) |
| 2026-12-29 00:13 | 修正 1 月数据格式 | [c9f4082](https://github.com/CAOPEILIN/shift-calculator/commit/c9f408263ed4e1f639f069b2104532a6023cbf9d) |
| 2026-12-29 00:08 | 录入 2027 年 1 月排班和 26 日公司年会 | [3cdc324](https://github.com/CAOPEILIN/shift-calculator/commit/3cdc32412895c303f677441db9204a2f22bb14c3) |
| 2026-12-16 03:08 | 半天假按 0.5 天计入月统计 | [5f4e175](https://github.com/CAOPEILIN/shift-calculator/commit/5f4e1752f4802378a7a93cfcb5436d03e3da67c5) |
| 2026-12-16 03:02 | 修正小组件选人逻辑，清理样式 | [99e086c](https://github.com/CAOPEILIN/shift-calculator/commit/99e086cf57be2bd1f6d9589178a56f51167a9fbe) |
| 2026-12-13 16:18 | 按 12 月 13 日修订表更新 12 月排班 | [a8ad434](https://github.com/CAOPEILIN/shift-calculator/commit/a8ad434f4256a0878e2083ee78829106b46787e0) |

[更早的完整提交历史](https://github.com/CAOPEILIN/shift-calculator/commits/main/)
