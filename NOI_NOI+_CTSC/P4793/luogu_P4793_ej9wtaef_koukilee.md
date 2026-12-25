## 题意

有多少个矩阵可以被除它以外的任意一个矩阵完全覆盖。

## 思路

直接看不好入手，我们尝试将关系拆开。

钦定当前点为 $i$。我们想要找到一个点 $j$ 能完全覆盖它，需要满足：

$$
X_{1_j} \le X_{1_i}, Y_{1_j} \le Y_{1_i}, X_{2_i} \le X_{2_j}, Y_{2_i} \le Y_{2_j}
$$

明显地，这是一个四维偏序，我们考虑使用 K-D Tree 维护。

首先先将 $X_1$ 的维度排序，问题转化为三维偏序，我们只需要按照顺序动态加点即可。此处可以采用替罪羊树的方法。

对于每一个节点存储的信息，我们需要 `push_up`。但是此处我们发现，对于 $Y_1$ 我们需要取最小值，对于 $X_2,Y_2$ 我们需要取最大值，以此来表示一个节点框出的最大矩阵。

故代码如下：

```c++
inline void push_up (i64 x) noexcept {
	tree[x].size = tree[ls].size + tree[rs].size + 1;
	for (i32 i = 1; i <= 3; i++){ 
        /*s[x].d[1], s[x].d[2], s[x].d[3]
         分别表示 Y_1, X_2, Y_2*/
		tree[x].mn[i] = tree[x].ma[i] = s[x].d[i];
		
		if (ls)
			tree[x].mn[i] = std::min (tree[x].mn[i], tree[ls].mn[i]),
			tree[x].ma[i] = std::max (tree[x].ma[i], tree[ls].ma[i]);
		if (rs)
			tree[x].mn[i] = std::min (tree[x].mn[i], tree[rs].mn[i]),
			tree[x].ma[i] = std::max (tree[x].ma[i], tree[rs].ma[i]);
		tree[x].d[i] = i == 1 ? tree[x].mn[i] : tree[x].ma[i]; /*最后d[i] 才是最大区间*/
	}
}
```

紧接着，我们来思考查询。

如果当前节点可以覆盖 $i$ 那么直接返回即可。

估价函数为：

如果当前节点的子节点所能表示的**最大矩阵**（即 `tree[x].d`）都无法覆盖矩阵 $i$，那么直接返回。

代码如下：

```c++
inline i64 check (i64* A, i64* B) noexcept {
	return A[1] <= B[1] && B[3] <= A[3] && B[2] <= A[2]; /*判断是否满足条件*/
}
	
void query (i64 x, i64 v) noexcept {
	if (!x || ans || !check (tree[x].d, s[v].d)) return; /*剪枝 & 估价*/
		
	if (check (s[x].d, s[v].d)) {ans = 1; return;}
	if (ls) query (ls, v);
	if (rs) query (rs, v);
}
```

Finish.

[Code](https://www.luogu.com.cn/record/196304293)
