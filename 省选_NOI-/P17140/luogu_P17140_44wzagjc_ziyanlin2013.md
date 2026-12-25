# 题解：P17140 [NOI 2026] 线段

[题目传送门](https://www.luogu.com.cn/problem/P17140)

# 题面

给定 $n$ 条值域在 $[1, m]$ 内的线段，对于一个集合 $S$，如果将所有满足 $u \in S, v \in S$ 且存在 $x$ 使得 $l_u \le x \le r_u, l_v \le x \le r_v$ 的 $(u, v)$ 连边之后，恰好是一棵树，那么 $S$ 就是一个好集合。

令大小为 $i$ 的好集合个数为 $ans_i$，求 $ans_1 \sim ans_k$。

$1 \le n \le 3000, 1 \le m \le 1000, 1 \le k \le 200$。

# 解题思路

我们考虑怎样的集合会是“不好的”。

如果存在一个点 $x$ 和三个不同的 $a, b, c$ 满足 $l_a \le x \le r_a$，$l_b \le x \le r_b$，$l_c \le x \le r_c$ 那么我们发现这三个点之间都有边，存在环，不是一棵树。

还有一种情况，就是不连通的时候也不是树。

由于最后求大小恰好是 $i$ 的好集合，很容易想到用 dp 求解。先考虑朴素做法，我们把 $l$ 从大到小排个序，记 $f_{i, k, l1, l2}$ 代表前 $i$ 个区间中选了 $k$ 个，最后选的两个区间左端点分别是 $l1, l2$，其中 $l1 < l2$。

考虑如何转移，不加入 $i$ 的情况是简单的，如果加入第 $i$ 个区间，其左右端点分别是 $l3, r3$，需要满足 $l1 \le r3 < l2$。

1. 如果 $l1 \le l3$，那么 $f_{i + 1, k + 1, l1, l3}$ 加上 $f_{i, k, l1, l2}$。
2. 如果 $l3 < l1$，那么 $f_{i + 1, k + 1, l3, l1}$ 加上 $f_{i, k, l1, l2}$。

现在时间复杂度是 $O(nm^2k)$ 的，考虑优化。

我们发现，当固定了 $l1, l3$ 的时候，$l2$ 的范围是确定的，于是这一维直接用前缀和优化掉。  
此时时间复杂度 $O(nmk)$，但空间复杂度也是 $O(nmk)$ 的，会 MLE。

怎么办呢？接下来是最巧妙的地方：

- 考虑对于一对 $[l1, l2]$ 来说，如果 $l1 = l2$ 那么一定不能继续往后算贡献了（因为不存在合法的 $r3$）
- 那么我们就可以直接把 $i$ 那一维的信息删掉了，用 $f_{k, l1, l2}$ 表示选了 $k$ 个，左端点 $l1, l2$ 的方案数，当如果 dp 时连续选了两个相同的区间，此时 $l1 = l2$ 不会计算更多的贡献。
- 注意 $i = 1, i = 2$ 对应的 $ans_i$ 需要特判。

空间复杂度优化到 $O(mk)$，可以通过！

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 3005, M = 1005, K = 205;
const ll mod = 998244353;
struct T { int l, r; } a[N];
bool cmp(T x, T y) { return x.l > y.l; }
void init(int c, int t) { return; }
ll f[2][M][M], sum[2][M][M], ans[K];
vector<int> segment(int n, int m, int k, vector<int> l, vector<int> r) {
	for (int i = 1; i <= n; i++) a[i] = (T){ l[i - 1], r[i - 1] };
	sort(a + 1, a + n + 1, cmp); memset(ans, 0, sizeof ans);
	for (int i = 0; i <= m; i++) for (int j = 0; j <= m; j++) f[0][i][j] = sum[0][i][j] = 0; 
	for (int i = 1; i <= n; i++)
		for (int j = i + 1; j <= n; j++)
			if(max(a[i].l, a[j].l) <= min(a[i].r, a[j].r)) f[0][min(a[i].l, a[j].l)][max(a[i].l, a[j].l)] ++;
	for (int l1 = 1; l1 <= m; l1++) {
	    sum[0][l1][m - 1] = 0;
		for (int x = m - 1; x >= 0; x--) sum[0][l1][x] = (sum[0][l1][x + 1] + f[0][l1][x + 1]) % mod;
	}
	for (int j = 2; j < k; j++) {
		int id = j & 1, nxt = id ^ 1;
		for (int k1 = 0; k1 <= m; k1++) for (int k2 = 0; k2 <= m; k2++) f[nxt][k1][k2] = sum[nxt][k1][k2] = 0;
		for (int i = 1; i <= n; i++) {
			int l3 = a[i].l, r3 = a[i].r;
			for (int l1 = 1; l1 <= r3; l1++) {
				if(l1 <= l3) f[nxt][l1][l3] = (f[nxt][l1][l3] + sum[id][l1][r3]) % mod;
				else f[nxt][l3][l1] = (f[nxt][l3][l1] + sum[id][l1][r3]) % mod;
			}
		}
		for (int l1 = 1; l1 <= m; l1++) {
			sum[nxt][l1][m - 1] = 0;
			for (int x = m - 1; x >= 0; x--) sum[nxt][l1][x] = (sum[nxt][l1][x + 1] + f[nxt][l1][x + 1]) % mod;
		}
		for (int l1 = 1; l1 <= m; l1++) {
			for (int l2 = l1; l2 <= m; l2++) ans[j + 1] = (ans[j + 1] + f[nxt][l1][l2]) % mod;
		}
	} 
	ans[1] = n;
	for (int i = 1; i <= n; i++) {
		for (int j = i + 1; j <= n; j++) {
			if(max(a[i].l, a[j].l) <= min(a[i].r, a[j].r)) ans[2] ++;
		}
	} ans[2] %= mod;
	vector<int> Ans; Ans.push_back(0);
	for (int i = 1; i <= k; i++) Ans.push_back(ans[i]);
	return Ans;
}
```

# 后记

[做干净的奥赛！](https://www.luogu.com.cn/discuss/1333588)

额其实这两道题还是很不一样的
