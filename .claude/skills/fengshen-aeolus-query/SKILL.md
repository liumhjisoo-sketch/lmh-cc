---
name: fengshen-aeolus-query
description: Use this skill when the user asks to query, inspect, validate access to, sample, or analyze a 风神/Aeolus dataset or shares a data.bytedance.net/aeolus dataQuery or dashboard URL. Handles dataset resolution, permission checks, field inspection, liveness checks, sample data pulls, visual aggregation queries, and common Aeolus query pitfalls.
version: 1.0.0
---

# 风神 / Aeolus 数据集查询

这个 skill 用于通过 `bytedcli aeolus` 打通风神（Aeolus）数据集查询的常见场景，包括：

- 用户给一个 `data.bytedance.net/aeolus/...` 链接，想知道背后对应哪个数据集
- 判断当前账号能不能访问某个数据集
- 查看数据集字段、指标、分区字段
- 拉一小段真实样例数据
- 做简单聚合分析（按维度看消耗、订单、GMV 等）
- 遇到 Aeolus SQL / VizQuery 报错时快速切换方案

## 适用触发词

当用户提到以下内容时，应优先使用本 skill：

- “风神数据集” / “Aeolus 数据集” / “dataQuery 链接”
- `https://data.bytedance.net/aeolus/...`
- “帮我看这个数据集能不能查”
- “帮我拉几行样例数据”
- “帮我看字段 / 指标 / 维度”
- “帮我按素材来源 / 素材类型 / 日期聚合一下”
- “request-access / resolve-report / viz-query / dataset-fields”

## 工作原则

1. **先识别数据集，再做查询**
   - 如果用户给的是 Aeolus URL，不要直接猜 datasetId。
   - 先用 `resolve-report` 拿到 `datasetId`、`appId`、`region`。

2. **先验证权限，再承诺能查到数据**
   - 用 `request-access` 看 `authorized`。
   - 即使有 datasetId，也不代表当前账号就能实际查询。

3. **先看字段，再写查询**
   - 用 `dataset-fields` 识别维度、指标、分区字段。
   - 不要盲写字段名；Aeolus 里字段展示名、表达式、底层 SQL 字段不总是一致。

4. **样例数据优先小范围、低风险**
   - 先做探活，再拉样例。
   - 优先限制行数、限定最近日期，避免重查询。

5. **SQL 不通时，优先切 `viz-query`**
   - 某些风神数据集更适合 `viz-query`，特别是：
     - 指标需要聚合时
     - 底层物理字段不可直接 SELECT 时
     - Aeolus SQL 报 `unknown field` / `nonAggregateField` 时

## 标准操作链路

### 场景 A：用户给了 dataQuery / dashboard 链接

先执行：

```bash
bytedcli aeolus resolve-report --url '<aeolus_url>' -j
```

目标是拿到：

- `region`
- `appId`
- `reportId`
- `datasetId`

然后检查权限：

```bash
bytedcli aeolus request-access --dataset-id <datasetId> -r <region> -j
```

如果 `authorized: true`，继续查看字段：

```bash
bytedcli aeolus dataset-fields <datasetId> -r <region> -j
```

---

### 场景 B：用户只给了 datasetId，想知道能不能查

按顺序：

```bash
bytedcli aeolus request-access --dataset-id <datasetId> -r <region> -j
bytedcli aeolus dataset-fields <datasetId> -r <region> -j
```

关注：

- 数据集名称
- `dimensions`
- `metrics`
- 分区字段（常见是 `p_date`）

---

### 场景 C：做一个最小探活查询

先跑最小 SQL：

```bash
bytedcli aeolus query <datasetId> 'select * limit 1' -r <region> -j
```

解释规则：

- 如果能成功返回，说明**查询链路可用**。
- 但如果返回的是类似 `dummy` 列或占位值，只能说明“能查”，**不能说明已经拿到真实业务样例数据**。
- 真正要验证业务数据，必须继续做字段级查询或 `viz-query`。

---

### 场景 D：拉几行真实样例数据

先从 `dataset-fields` 中选：

- 1~4 个维度字段
- 1 个指标字段
- 最好带上分区日期字段

#### 优先方案 1：直接 SQL（当字段表达式明确且可直接查询时）

```bash
bytedcli aeolus query <datasetId> 'select `p_date`, `field_a`, `field_b` limit 5' -r <region> -j
```

#### 备选方案 2：VizQuery（更稳，适合风神聚合指标）

```bash
bytedcli aeolus viz-query \
  --app-id <appId> \
  --dataset-id <datasetId> \
  --dim-met '{"dimMetId":<date_id>,"name":"p_date","expr":"`p_date`","roleType":0}' \
  --dim-met '{"dimMetId":<dim_id>,"name":"field_a","expr":"`field_a`","roleType":0}' \
  --dim-met '{"dimMetId":<metric_id>,"name":"metric_x","expr":"metric_expr","roleType":1,"aggregation":"sum("}' \
  --where '{"dimMetId":<date_id>,"name":"p_date","op":"lastSync","val":[1],"valOption":{"datetimeUnit":"day","anchorOffset":0}}' \
  --limit 5 \
  -r <region> -j
```

#### VizQuery 参数要点

- `roleType: 0` = 维度
- `roleType: 1` = 指标
- 指标经常要显式补 `aggregation`，例如：`"sum("`
- 常见先加一个最近日期过滤，避免数据量过大

---

### 场景 E：做简单聚合分析

适合的典型问题：

- 按素材来源聚合消耗
- 按素材类型看订单量 / GMV
- 按日期看趋势
- 交叉维度分析：素材来源 × 素材类型

优先用 `viz-query`，因为它天然适合：

- 维度 + 指标组合
- 聚合指标
- 最近 N 天筛选
- 小表输出

建议模式：

1. 先取 1~2 个维度
2. 再加 1~2 个核心指标
3. 先限定时间范围
4. 先看小表，再决定是否继续扩展

## 实战命令模板

### 1）URL 转 dataset

```bash
bytedcli aeolus resolve-report --url '<url>' -j
```

### 2）检查权限

```bash
bytedcli aeolus request-access --dataset-id <datasetId> -r cn -j
```

### 3）查看字段

```bash
bytedcli aeolus dataset-fields <datasetId> -r cn -j
```

### 4）压缩展示前几个字段

```bash
bytedcli aeolus dataset-fields <datasetId> -r cn -j | jq '{
  datasetName: .data.datasetName,
  dimensions: (.data.dimensions[:8] | map({id, name, expr, dataTypeName, isPartitionField})),
  metrics: (.data.metrics[:8] | map({id, name, expr, dataTypeName}))
}'
```

### 5）最小探活

```bash
bytedcli aeolus query <datasetId> 'select * limit 1' -r cn -j
```

### 6）拉样例行（优先尝试，失败就切 viz-query）

```bash
bytedcli aeolus query <datasetId> 'select `p_date`, `field_a`, `field_b` limit 5' -r cn -j
```

### 7）拉样例行（viz-query 稳定版）

```bash
bytedcli aeolus viz-query \
  --app-id <appId> \
  --dataset-id <datasetId> \
  --dim-met '<维度 JSON>' \
  --dim-met '<维度 JSON>' \
  --dim-met '<指标 JSON，含 aggregation>' \
  --where '<日期过滤 JSON>' \
  --limit 5 \
  -r cn -j
```

## 常见报错与处理

### 1）`未知字段 xxx` / `unknownIdentiferExplict`

含义：
- `dataset-fields` 里看到的展示字段，不一定能直接按底层物理字段名 SELECT。
- 指标表达式可能只能在 VizQuery 场景里用，不能直接裸写 SQL。

处理：
- 先看 `dataset-fields` 的 `expr`
- 如果 SQL 仍报未知字段，切到 `viz-query`

---

### 2）`指标内含有非聚合字段`

含义：
- 你在 VizQuery 里把一个指标当成了非聚合表达式使用

处理：
- 给指标补 `aggregation`，如：

```json
{"aggregation":"sum("}
```

---

### 3）`select * limit 1` 成功，但只返回 `dummy`

含义：
- 查询链路是通的
- 但这不是业务样例数据

处理：
- 继续做显式字段查询
- 或直接切 `viz-query` 拉真实样例

---

### 4）输出太大

处理：
- 用 `jq` 压缩字段展示
- 只取前几个维度 / 指标
- 优先总结，不要把 100KB 原始 JSON 全量贴给用户

## 推荐的回答结构

当完成一次风神/Aeolus 查询任务后，尽量按下面结构回复用户：

1. **先给结论**
   - 能不能查
   - 有没有权限
   - 是否拿到真实数据

2. **再给关键元信息**
   - datasetId
   - datasetName
   - region
   - appId（如果有）

3. **再给样例或聚合结果**
   - 用表格展示 3~10 行即可
   - 不要无脑贴原始 JSON

4. **最后给下一步建议**
   - 继续拉更多字段
   - 做聚合分析
   - 写入飞书 Doc

## 经验规则（非常重要）

- 风神链接优先 `resolve-report`
- 权限优先 `request-access`
- 字段优先 `dataset-fields`
- 探活可以用 `query`
- 真正拉样例或做聚合，**优先考虑 `viz-query`**
- 指标一旦遇到 SQL 语义问题，不要硬扛，直接切 `viz-query`
- 先小范围验证，再扩大查询范围
- 默认只做只读查询，不执行任何提交、写回、申请动作，除非用户明确要求

## 当前已验证过的真实案例

已验证过一个 dataQuery 链接：

- appId: `1002195`
- reportId: `13016981`
- datasetId: `4780640`
- datasetName: `全域乘方素材*商品分析数据集`

在该案例中：

- `resolve-report` 可成功解析
- `request-access` 返回 `authorized: true`
- `dataset-fields` 可读取维度与指标
- `query 'select * limit 1'` 可做探活
- 真实样例数据最终通过 `viz-query` 成功拉取

这说明本 skill 的链路已经过实战验证，可作为后续同类问题的标准处理方式。
