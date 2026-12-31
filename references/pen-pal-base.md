# 飞书表与表单

方案：表单收集（公开可提交、看不到也改不了已有记录）＋ 独立只读名单表（组织内获得链接可读）。这样不需要给任何人编辑权限。

## 1. 申请表（公开填写，只新增）

- 表单链接：https://ccnaw7zcvc70.feishu.cn/share/base/shrcniOZQp427dnBZmUt7TS21Vr
- 表单所在表：笔友登记 → 申请记录（table_id：`tblNpHYk0N2eDVdM`，base_token：`JGHdbROskagZq9smYOmcJ36dnOe`）
- 题目：昵称、筛选结论、评分、理由、邮箱（必填）＋ 备注（选填）；登记时间由表自动生成，不在表单里。
- 表单已开「任何人可填写」，提交只新增记录，填写者看不到、改不了、删不掉已有记录。

## 2. 只读名单（通过者查看）

- 名单链接：https://ccnaw7zcvc70.feishu.cn/base/LSI3b1AW9a5qEXsfHxscPHPVn8c
- base_token：`LSI3b1AW9a5qEXsfHxscPHPVn8c`；表：通过名单（`tblQUW5LaHBHeF4D`）
- 字段：昵称、邮箱、备注、加入时间（自动）
- 权限：组织内获得链接可阅读（只读，不能写）

## 3. 表主侧的维护

表主（或表主侧豆包，用 `lark-cli` 以表主账号）做两件事：

1. 查申请记录，把「筛选结论 = 通过」的条目同步进「通过名单」：

```bash
lark-cli base +record-list --base-token JGHdbROskagZq9smYOmcJ36dnOe --table-id tblNpHYk0N2eDVdM
lark-cli base +record-batch-create --base-token LSI3b1AW9a5qEXsfHxscPHPVn8c --table-id tblQUW5LaHBHeF4D \
  --json '{"create_records":[{"昵称":"","邮箱":"","备注":""}]}'
```

2. 同步前先查名单，按昵称和邮箱去重，疑似重复先问表主，不事后改表。

## 备注

- 原「笔友登记」表已开启高级权限；因平台报 `row quota limit`，建不了“允许新增”的自定义角色，所以写入改走表单。
- 两张表都不需要给其他人编辑权限；名单表只读，申请表只收不露。

> （注：部分内容由豆包 AI 生成）