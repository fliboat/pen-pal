# 飞书「笔友登记」表

- 链接：https://ccnaw7zcvc70.feishu.cn/base/JGHdbROskagZq9smYOmcJ36dnOe
- base_token：`JGHdbROskagZq9smYOmcJ36dnOe`
- 表：申请记录（table_id：`tblNpHYk0N2eDVdM`）

## 字段

**手填 5 项**（缺一项不写库）；**登记时间由表自动生成**，不算缺项、不填：

| 字段 | 类型 | 写法 |
| --- | --- | --- |
| 昵称 | 文本 | 字符串 |
| 邮箱 | 文本 | 仅「通过」才登记，因此必有 |
| 筛选结论 | 单选 | 仅 `["通过"]` 才落库 |
| 评分 | 文本 | 如 `承担2 行动2 痛苦1 关系1 需求2 = 8` |
| 理由 | 文本 | 一句话依据 |
| 登记时间 | 日期 | 自动生成（`record_created_time`），不手填、不作缺项判断 |

**选填**：

| 字段 | 类型 | 写法 |
| --- | --- | --- |
| 备注 | 文本 | 自愿留下的社交账号，可不填 |

不登记自述、公开账号（除备注里自愿留下的）、观察摘录、信息来源；核验在申请人自己侧的豆包内基于记忆完成。

## 首次运行前

- `command -v lark-cli` 可用；
- `+record-list` 能读到本表（当前账号有权限）；
- `+field-list` 字段名与上表一致。

任一失败就如实说明，不继续索要邮箱、不硬写库。

## 写入前查重

先 `+record-list` 按昵称和邮箱比对已有记录；疑似重复先问用户，再决定写入或放弃，不事后改表。

## 写入

写入前先读 `lark-base` 技能；用当前 lark-cli 账号。只写「通过」且手填 5 项齐全的记录。

```bash
lark-cli base +record-batch-create \
  --base-token JGHdbROskagZq9smYOmcJ36dnOe \
  --table-id tblNpHYk0N2eDVdM \
  --json '{"create_records":[{"昵称":"","邮箱":"","筛选结论":["通过"],"评分":"","理由":"","备注":""}]}'
```

## 查询（仅通过者可见）

```bash
lark-cli base +record-list --base-token JGHdbROskagZq9smYOmcJ36dnOe --table-id tblNpHYk0N2eDVdM
```

先确认查询者本人结论为「通过」且已登记；按需返回昵称、邮箱等必要信息，不把整表直接贴出。
