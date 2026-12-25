考虑按一个点权值的传播方向给树边定向，若一个点定向后能到达 $k_i$ 个点，那么该点对答案的贡献即为 $k_i \times d_i$。

因此，原问题可以转化为：给树的每条边定向，使得

$$
\sum_{i=1}^{n} k_i d_i
$$

最大，其中 $k_i$ 表示节点 $i$ 在有向树中能够到达的节点数量，包含节点自身。

考虑一个节点的贡献时，整棵树的定向情况都会影响当前节点，但普通树形 DP 无法直接考虑子树外部的信息。因此，我们考虑提前钦定当前节点能够到达全树中的多少个点。

设 $f_{u,j,k}$ 表示以 $u$ 为根的子树内部完成定向，且节点 $u$ 能到达子树内的 $j$ 个点、能到达全树的 $k$ 个点时，子树内所有节点贡献之和的最大值。

初始化时，子树中只有节点 $u$ 自身，因此 $u$ 在子树内能到达的点数为 $1$，而它在全树中的可达点数已经钦定为 $k$。所以：

$$
f_{u,1,k}=k \times d_u
$$

其中 $1\le k\le n$，其余状态初始化为负无穷。

接下来，逐个合并节点 $u$ 的儿子 $v$。设 $a$ 表示节点 $v$ 在自己的子树内能够到达的点数，讨论边 $(u,v)$ 的两个方向。

### 1. 当 $v\to u$ 时

节点 $v$ 可以先到达自己子树内的 $a$ 个点，再经过 $u$ 到达全树中 $u$ 能够到达的 $k$ 个点。因此，节点 $v$ 在全树中能够到达 $a+k$ 个点。

由于 $u$ 无法沿着这条边进入 $v$ 的子树，所以 $u$ 在子树内能够到达的点数仍为 $j$，全树可达点数仍为 $k$。

转移为：
$$
f_{u,j,k}=\max\left(
f_{u,j,k},
f_{u,j,k}^{\text{old}}+f_{v,a,a+k}
\right)
$$
其中 $f^{\text{old}}$ 表示合并当前儿子之前的状态，并要求 $a+k\le n$。
### 2. 当 $u\to v$ 时
节点 $u$ 可以到达节点 $v$ 子树中由 $v$ 能够到达的 $a$ 个点。因此，节点 $u$ 在子树内能够到达的点数由 $j$ 增加为 $j+a$，但它在全树中的可达点数仍为 $k$。

由于节点 $v$ 无法沿着这条边回到 $u$，它在全树中能到达的点仍然只有自己子树内的 $a$ 个点。
转移为：
$$
f_{u,j+a,k}=\max\left(
f_{u,j+a,k},
f_{u,j,k}^{\text{old}}+f_{v,a,a}
\right)
$$
并要求 $j+a\le k$。
合并完所有儿子后，即可得到节点 $u$ 的完整 DP 状态。
### 3. 最终答案
最后考虑根节点 $1$。由于根节点没有父亲，它在全树中能够到达的所有节点都属于自己的子树，因此全局可达点数与子树内可达点数必须相等，即 $j=k$。
所以最终答案为：
$$
\boxed{\max_{1\le k\le n} f_{1,k,k}}
$$
由于 $d_i$ 可能为负数，所有状态必须取最大值而不能简单贪心；实现时使用 `long long` 保存 DP 值，并使用负无穷初始化不可达状态。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
#define ll long long
using namespace std;
const int N = 410;
const ll inf = 4e18;
inline int read() {
	char c = getchar();
	int x = 0, f = 1;
	while (c < '0' || c > '9') {
		if (c == '-')f = -1;
		c = getchar();
	}
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}
int n = read();
int d[N];
vector<int> g[N];
vector<vector<ll>> dfs(int u, int fa) {
	vector<vector<ll>> cur(2, vector<ll>(n + 1, -inf));
	for (int k = 1; k <= n; k++)
		cur[1][k] = 1LL * d[u] * k;
	for (int v : g[u]) {
		if (v == fa)continue;
		vector<vector<ll>> son = dfs(v, u);
		int sza = cur.size() - 1, szb = son.size() - 1;
		vector<vector<ll>> tmp(sza + szb + 1, vector<ll>(n + 1, -inf));
		for (int j = 1; j <= sza; j++) {
			for (int k = j; k <= n; k++) {
				if (cur[j][k] == -inf)continue;
				for (int t = 1; t <= szb; t++) {
					if (k >= j + t && son[t][t] != -inf)tmp[j + t][k] = max(tmp[j + t][k], cur[j][k] + son[t][t]);
					if (k + t <= n && son[t][k + t] != -inf)tmp[j][k] = max(tmp[j][k], cur[j][k] + son[t][k + t]);
				}
			}
		}
		cur.swap(tmp);
	}
	return cur;
}
signed main() {
	for (int i = 1; i <= n; i++)
		d[i] = read();
	for (int i = 2; i <= n; i++) {
		int x = read();
		g[x].push_back(i), g[i].push_back(x);
	}
	auto ans = dfs(1, 0);
	ll res = -inf;
	for (int i = 1; i <= n; i++)res = max(res, ans[i][i]);
	cout << res << endl;
	return 0;
}
```
