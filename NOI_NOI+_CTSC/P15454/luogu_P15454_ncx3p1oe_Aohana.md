**update on 2026.9.3：修正了评论区指出的一处笔误**

## P15454 题解

### Subtask 1 ( $N \leq 8$ )

一般来说，当 $N$ 如此小的时候，就是一个暴搜了。

但这里并不是单纯的一个暴搜，需要注意到以下两点：

- 最多进行 $N$ 次顺流而下（因为这样根节点的亮度就足以覆盖全部其他节点了）。

- 操作的顺序不重要（我们可以只搜索在每个节点结束多少次）。

这样一来，判断是否全点亮的时间复杂度是 $O(N^2)$ 的。

总方案数隔板法简单求解可以得到是 $O(C_{2N}^{N})$ 的。

总的时间复杂度是 $O(C_{2N}^N N^2)$，期望得分 $13$ 分。

### Subtask 3（菊花图）

这种情况下，我们只需要点亮任一一个点两次即可。

我们取 $\min\limits_i 2 * c_i$ 即可。

另外需要特判一下 $N = 2$ 的情况，因为这种情况我们可以只在 $2$ 节点结束一次。

总时间复杂度 $O(N)$, 期望得分 $7$ 分。

### Subtask 4（链）

注意到，每次操作结束后，覆盖的节点一定是一个前缀。

那么，只要最后一个点被覆盖，整个链就被覆盖了。

因此，我们取 $\min\limits_i c_i (n - i + 1)$ 即可。

总时间复杂度 $O(N)$, 期望得分 $11$ 分。

### Subtask 2 （$N \leq 100$）

我们发现，某个节点如果被覆盖了，那一定是被祖先节点覆盖了,否则易证它也可以被两个节点的 lca 覆盖。

考虑树形 DP ，我们把所有需要的信息都暴力设出来。

设 $f_{u, j, k}$ 表示在 $u$ 的子树内，进行了 $j$ 次顺流而下，离 $u$ 最远的没被覆盖的点距离 $u$ 为 $k$。

转移方程如下（类似于树形背包）：

$$
f(u, j_1 + j_2, \max\{k_1, k_2 + 1\}) \overset{\min}{\leftarrow} f(u, j_1, k_1) + f(v, j_2, k_2)
$$

然后不要忘记特殊处理一下 $k = 0$ 的情况：

$$
f(u, k, 0) \leftarrow \min\limits_k f(u, j, k) + (k - j) m_{u}
$$

其中 $m_{u}$ 表示 $u$ 子树内结束的最小值，可以 dfs 预处理，时间复杂度 $O(N)$。

就是去不断地覆盖 $u$ 使得 $u$ 能覆盖所有子树节点。

其实这里为什么必须覆盖 $u$, 然后让它去覆盖其他点，我们直接覆盖其他点会不会更优呢？

其实是会的，但是这种情况已经在子树内递归进行了处理了，所以可以直接转移。

然后不难发现前两维就是树形背包，加上一个 size 优化，时间复杂度就是 $O(N^2)$。

后面的两个 $k$ 都需要枚举，时间复杂度也是 $O(N^2)$。

总时间复杂度 $O(N^4)$，期望得分 $25$ 分。

### 正解

我们发现前两维都是树形背包复杂度了，无法优化，我们考虑从第三维下手。

我们发现，第三维烦人的地方就在于更新的时候需要求 $\max$，所以必须要枚举。

那么我们考虑换状态设计，令第三维改成最远没被 $u$ 覆盖的点和 $u$ 的距离 $\leq k$。

这样我们的转移就是：

$$
f(u,j_1+j_2,k)\overset{\min}{\leftarrow} f(u,j_1,k)+f(v,j_2,k-1)
$$

那我们该如何去体现出来这里是小于等于呢？

其实只需要对 $k$ 这一维做前缀 $\min$ 即可。

总时间复杂度 $O(n^3)$，期望得分 $100$ 分。

但值得注意的是，直接开数组空间会炸掉，因此我们可以用 vector 动态开数组，详见代码。

```
#include <cstring>
#include <iostream>
#include <algorithm>
#include <vector>

using namespace std;

typedef long long LL;

const int N = 710;
const LL INF = 1e18;

int n;
int p[N], c[N];
int h[N], e[N << 1], ne[N << 1], idx;
int sz[N], minc[N];

void add(int a, int b)
{
	e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs1(int u, int fa)
{
	sz[u] = 1, minc[u] = c[u];
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		if (j == fa) continue;
		
		dfs1(j, u);
		
		sz[u] += sz[j], minc[u] = min(minc[u], minc[j]);
	}
}

vector<vector<LL>> dfs2(int u, int fa)
{
	vector<vector<LL>> f(2, vector<LL>(2, INF));
	f[0][1] = 0;
	
	int siz = 1;
	for (int i = h[u]; ~i; i = ne[i])
	{
		int v = e[i];
		if (v == fa) continue;
		auto g = dfs2(v, u); 
		
		vector<vector<LL>> tmp(siz + sz[v] + 1, vector<LL>(siz + sz[v] + 1, INF));
		for (int i = 0; i <= siz; i ++ )
			for (int j = 0; j <= sz[v]; j ++ )
				for (int k = 1; k <= siz + sz[v]; k ++ )
				{
					int dk = min(k, siz), gk = min(k - 1, sz[v]);
					tmp[i + j][k] = min(tmp[i + j][k], f[i][dk] + g[j][gk]);
				}
		
		siz += sz[v];
		f = tmp;
	}
	
	for (int i = 0; i <= siz; i ++ )
		for (int j = 1; j <= siz; j ++ )
			f[j][0] = min(f[j][0], f[i][j] + (LL)max(j - i, 0) * minc[u]);
	
	for (int i = 0; i <= siz; i ++ )
		for (int j = 1; j <= siz; j ++ )
			f[i][j] = min(f[i][j], f[i][j - 1]);
	
	return f;
}

int main()
{	
	cin >> n;
	
	memset(h, -1, sizeof h);
	for (int i = 2; i <= n; i ++ )
	{
		cin >> p[i];
		add(p[i], i), add(i, p[i]);
	}
	for (int i = 1; i <= n; i ++ ) cin >> c[i];
	
	memset(minc, 0x3f, sizeof minc);
	dfs1(1, -1);
	
	auto f = dfs2(1, -1);
	
	LL res = INF;
	for (int i = 0; i <= n; i ++ ) res = min(res, f[i][0]);
	
	cout << res << endl;
	return 0;
}
```
