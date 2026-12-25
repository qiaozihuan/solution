比较板的四维偏序。

根据题目，不难推出以下 $dp$ 转移式：

$$
dp_i = \max \limits_{l_j \le l_i,a_j \le s_i,w_j\le a_i} dp_j + 1
$$

先按照第一维排序，剩下的做一个三维偏序即可。

可以使用 K_D Tree 维护。

主要思考的地方在于查询。

如果 $x$ 整颗子树内的 $\max \limits_{y=son_x} a_y \le s_i$ 且 $\max \limits_{y=son_x} w_y \le a_i$，那么说明子树内的点都**可以**被选到，直接更新最大值即可返回。

如果 $x$ 整颗子树内的 $\min \limits_{y=son_x} a_y > s_i$ 或 $\min \limits_{y=son_x} w_y > a_i$，那么说明子树内的点都**不能**被选到，直接返回即可。

代码如下：

```c++
inline i64 in (i64* A, i64* B) noexcept { return A[3] <= B[1] && A[2] <= B[3];}

void query (i64 x, i64 v) noexcept {
    /*mdp 是子树内 dp 最大值，d[1]是s, d[2]是w, d[3]是a*/
	if (!x || tree[x].mdp <= ans || !in (tree[x].mn, s[v].d)) return;
		
	if (in (tree[x].ma, s[v].d)) {
		ans = tree[x].mdp;
		return;
	}
		
	if (tree[x].d[3] <= s[v].d[1] && tree[x].d[2] <= s[v].d[3])
		ans = std::max (ans, tree[x].dp);
		
	query (ls, v), query (rs, v);
}
```

Finish.

[Code](https://www.luogu.com.cn/record/196675439)
