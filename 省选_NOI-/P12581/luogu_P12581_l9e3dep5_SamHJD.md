将军刀按纵坐标排序，从下往上进行 dp：记 $f_i$ 为钦定第 $i$ 把军刀必选，能赚取的最大收益。注意到选取的军刀不存在包含关系，于是有转移：
$$
f_i=\max\limits_{y_j<y_i,x_j>x_i} \{f_j+w(1,y_j,x_i,x_j)-cost_i\}
$$
其中 $w(x_1,y_1,x_2,y_2)$ 表示 $\sum\limits_{x_i\in[x_1,x_2],y_i\in[y_1,y_2]} profit_i$​。

考虑优化，观察到 $w(1,y_j,x_i,x_j)$ 与 $x_j$ 无关，于是进一步设 $g_i$ 为 $\max\limits_{y_j=i}{f_j}$，有：
$$
g_i=\max\limits_{j<i} \{g_j+w(1,j,x_i,x_j)-cost_i\}
$$
使用扫描线，维护 $p_i$ 表示 $\max\limits_j\{g_j+\sum\limits_{x_i\in[1,i],y_i>j} profit_i\}$，即某行的 $g$ 值加上上方前 $i$ 列的 $profit$，转移可写为：
$$
g_i=p_i-cost_i
$$
考虑如何维护 $p_i$，对于纵坐标相同的敌人和军刀，先处理敌人。对于敌人 $(x,y)$ ，将 $i\ge x$ 的 $p_i$ 加上击杀奖励；对于这一行的所有军刀，按上式计算完 dp 值后，计算最大 dp 值，将 $p$ 的每一位和该值取 max。于是实现一个支持区间加、全局取 max、单点查询的数据结构即可。
