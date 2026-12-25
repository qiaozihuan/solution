[题目传送门](https://www.luogu.com.cn/problem/P17307)
## 思路
首先，从一个点出发向它的子树内跳，如果能在一步内向下跳到一个白点，那么一定不会更劣。所以考虑预处理出每一个点 $u$ 子树内离它最近的白点 $f_u$。

接着考虑将一次 $k$ 步转化为 $k$ 次一步。那么我们在向下走的过程中，如果能跳一个更优的白点，那就肯定要跳，注意不用真的跳，因为我们是通过这个白点获得更多的操作次数而已。如果当前这 $k$ 次已经用完了，那就说明这里一定会到达一个黑点。那么重置 $k$ 次，答案加一即可。如果没有可以跳的白点，那这个 $k$ 次肯定是走满再被贡献，否则一定可以继续向下走到更深的黑点再停下来。注意我们向下跳时，如果这 $k$ 次操作用了但没有用完，那就说明这个点是一个黑点，且它的贡献没有被算进答案，需要特殊处理。

由于是 dfs，每个点只会被访问一次，所以时间复杂度为 $\mathcal{O}(n)$。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

int t, n, k;
int s[N], f[N], ans[N];
vector<int> tr[N];

void dfs(int u, int fa)
{
	if (!s[u]) f[u] = 0;
	else f[u] = 1e9;
	for (int v : tr[u])
	{
		if (v == fa) continue;
		dfs(v, u);
		f[u] = min(f[u], f[v] + 1);
	}
}

void dfs2(int u, int fa, int cnt, int res)
{
	if (f[u] <= cnt) cnt = max(cnt, k - f[u]);
	if (!cnt) cnt = k, res++;
	ans[u] = res + (cnt < k);
	for (int v : tr[u])
	{
		if (v == fa) continue;
		dfs2(v, u, cnt - 1, res);
	}
}

void solve()
{
	scanf("%d%d", &n, &k);
	for (int i = 1; i <= n; i++)
		scanf("%1d", &s[i]), s[i] = !s[i];
	for (int i = 1, u, v; i < n; i++)
	{
		scanf("%d%d", &u, &v);
		tr[u].push_back(v);
		tr[v].push_back(u);
	}
	dfs(1, 0);
	dfs2(1, 0, k, 0);
	for (int i = 2; i <= n; i++)
		printf("%d ", ans[i]);
	printf("\n");
	for (int i = 1; i <= n; i++)
		tr[i].clear();
}

int main()
{
	scanf("%d", &t);
	while (t--) solve();
	return 0;
}
```
