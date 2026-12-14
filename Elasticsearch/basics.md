# 概念
ES中的 **index 索引** 是文档的集合，类似mysql中的表。mysql中也有索引，两者虽然都叫“索引”，但是完全不同

**mapping，映射**： Mapping 不只是“*这个字段能装什么”，还决定“这个字段怎样被搜索”*，例如：
```json
{
  "title": {
    "type": "text",
    "analyzer": "ik_max_word",
    "search_analyzer": "ik_smart"
  },
  "category": {
    "type": "keyword"
  }
}
```

**倒排索引**：词项 → 哪些文档包含它

## 集群
- **Cluster，集群**：一起工作的节点集合，只有一个节点也成立。
- **Node，节点**：一个运行中的 Elasticsearch 实例。一台机器也可以运行多个实例。
- **Primary shard(主分片) + Replica(副本分片)**

```json
"number_of_shards": 3,   # 把索引的所有数据划分为 3 个主分片。
"number_of_replicas": 2  # 给每个主分片配置 2 个副本
```

主分片：
假设一个图书索引里有 6 篇文档，我们可以把它分成 3 个主分片，**每个分片存部分数据**：
| 主分片 | 存放的文档 |
|---|---|
| 分片 0 | 图书 1、图书 2 |
| 分片 1 | 图书 3、图书 4 |
| 分片 2 | 图书 5、图书 6 |

2个副分片：
| 数据组 | 节点 A | 节点 B | 节点 C |
|---|---|---|---|
| 分片 0 的数据 | 主分片 | 副本 | 副本 |
| 分片 1 的数据 | 副本 | 主分片 | 副本 |
| 分片 2 的数据 | 副本 | 副本 | 主分片 |


# 查询
## DSL
### match, term
- term：不对查询输入分词，直接**拿完整查询值匹配已有词项(精确匹配)**。
- match：先使用字段的搜索分析器**处理查询输入**，再拿得到的词项去匹配；多个词项默认按 OR 组合，也可以指定 AND。

例如，name字段中有：
`蓝牙、无线耳机、无线、耳机`

使用 `term`：
```json
{
  "term": {
    "name": "无线 耳机"
  }
}
```

它直接寻找一个完全等于 "无线 耳机" 的词项：
```js
"无线 耳机" === "蓝牙"     → false
"无线 耳机" === "无线耳机" → false
"无线 耳机" === "无线"     → false
"无线 耳机" === "耳机"     → false
```


使用 `match`：

它先用我们配置的搜索分析器 ik_smart 处理输入
```
"无线 耳机"
     ↓ 分析
["无线", "耳机"]
```

然后，默认按 OR 组合这些词项：
```
存在词项「无线」 OR 存在词项「耳机」
```


### bool
- `must`：必须匹配且参加评分
- `should`：可以匹配且参加评分
- `must_not`：必须不匹配且不参加评分
- `filter`：必须匹配但不参加评分


### 全文检索
- `match_all`：匹配所有文档
- `match`：单字段全文检索
- `multi_match`：多字段全文检索
```json
"query": {
  "multi_match": {
    "query": "耳机",
    "fields": ["name^3", "description"],
    "type": "best_fields"
  }
}

- name^3 将名称字段的匹配分数乘以 3。
- best_fields 是默认类型；在默认配置下，采用匹配得分最高的字段的分数。  
```
- `match_phrase`：短语匹配, slop 表示允许中间有几个词（默认为0）
```json
"query": {
  "match_phrase": {
    "name_en": {
      "query": "wireless headphones",
      "slop": 2
    }
  }
}
```
- `match_phrase_prefix`：短语前缀匹配, `max_expansions`限制最后一个词项最多展开多少个候选词。 

### 过滤查询
filter context 的查询结果会被缓存，性能更好，适合精确匹配
query context 的查询结果会参加评分，适合全文检索。


# 聚合

| 聚合类型 | 英文 | 作用 | MySQL 类比 |
|---|---|---|---|
| 指标聚合 | Metrics | 对数据进行计算 | AVG、SUM、MAX |
| 桶聚合 | Bucket | 对文档进行分组 | GROUP BY |
| 管道聚合 | Pipeline | 对已有聚合结果再次计算 | 子查询后再聚合 |


## 桶聚合 Bucket
| 聚合类型 | 如何分桶 | 应用场景 |
|---|---|---|
| `terms` | 按字段的不同值 | 品牌、分类、城市 |
| `range` | 按自定义范围 | 价格区间、年龄段 |
| `histogram` | 按固定数值间隔 | 每 100 元一档 |
| `date_histogram` | 按时间间隔 | 每天、每周、每月 |

terms 默认按照文档数量降序排列，默认只返回前 10 个桶。