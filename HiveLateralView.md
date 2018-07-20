# Hive技术LateralView横空出世解救explode

[src_url](https://github.com/huangyuefeng/study/wiki/HiveLateralView)

* UDTF的conjunction

需求场景来自
[Hive技术explode求解救](https://github.com/huangyuefeng/study/wiki/HiveExplode)

Lateral view 其实就是用来和像类似explode这种UDTF函数联用的。lateral view 会将UDTF生成的结果放到一个虚拟表中，然后这个虚拟表会和输入行即每个game_id进行join 来达到连接UDTF外的select字段的目的。

* Lateral View Syntax

```
lateralView: LATERAL VIEW udtf(expression) tableAlias AS columnAlias (',' columnAlias)*
fromClause: FROM baseTable (lateralView)*
```

可以看出，可以在2个地方用Lateral view：
1. 在udtf前面用，比如explode前面

2. 在from baseTable后面用

* 单个Lateral View

我们先解决上一节的问题，这种叫单个Lateral View。

```
select game_id, user_id  
from test_lateral_view_shengli lateral view explode(split(userl_ids,'\\[\\[\\[')) snTable as user_id ;
```

* 多个Lateral View

From语句后可以跟多个Lateral View。

如下输入数据，

Array<int> col1 | Array<string> col2
--|--
[1, 2] |[a", "b", "c"]
[3, 4] | [d", "e", "f"]

ETL目标：
想同时把第一列和第二列拆开，类似做笛卡尔乘积。

int myCol1 | string myCol2
--|--
1 | "a"
1 | "b"
1 | "c"
2 | "a"
2 | "b"
2 | "c"
3 | "d"
3 | "e"
3 | "f"
4 | "d"
4 | "e"
4 | "f"

