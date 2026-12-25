### P9624 [ICPC 2020 Nanjing R] Certain Scientific Railgun

首先可以想到在 $x$ 轴上经过 $[a,b]$ 区间，在 $y$ 轴上经过 $[c,d]$ 区间，且可以覆盖所有点，距离为 $a+b+c+d+\min(a,b)+\min(c,d)$。

把 $\min$ 拆成 $4$ 种情况即可计算。现在只需要解决最小的 $a+b+c+d$ 使得 $[a,b]$ 和 $[c,d]$ 可以覆盖所有点。发现你确定 $a,b$ 之后可以唯一确定 $c,d$，那么直接对 $b$ 这一维度扫描线，先让 $b$ 设置为正无穷算一遍，让 $b$ 减小，同时去更新 $c,d$。

线段树操作归为一类：

* 对 $a_i$ 取 $a_i\leftarrow \max(a_i,v)$。
* 对 $b_i$ 取 $b_i\leftarrow \max(b_i,v)$。
* 求 $\min(x_i+a_i+b_i)$。

事实上我们因为 $a_i,b_i$ 递增，取 $\max$ 操作变成赋值操作。同时线段树还要维护 $\min(x_i+a_i)$ 和 $\min(x_i+b_i)$ 方便 push_down。
