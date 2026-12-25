题意：

给定 $n$ 和 $m$ 条限制，每条限制给定限制类型以及参数 $u,v$，要求 $u$ 是 $v$ 的祖先或者 $u$ 不是 $v$ 的祖先，试构造一棵 $n$ 个点有根树符合此要求，你可以自行确定根节点的位置。

$1 \leq n \leq 10^3$，$0 \leq m \leq 10^4$。

解法：

首先我们可以确定每个点是否可以成为根。如果所有点都不能称为根显然无解，否则随便选一个点为根均可。

我们称限制类型 $1$ 是 $u$ 是 $v$ 的祖先，限制类型 $2$ 是 $u$ 不为 $v$ 祖先。首先对类型 $1$，连边 $u \rightarrow v$，则有解必要条件是这个图为一个 DAG，我们考虑对着这个图构造。

假设我们确定了树根为 $r$，我们预先连边 $r \rightarrow i(i \neq r)$，然后递归构造，每次从当前根节点所在的弱连通块中选一个入度为 $0$ 的点，如果有多个入度为 $0$ 的点我们应该选择一个不存在不满足 $2$ 类型的限制的点。若不存在这样的点显然无解，否则找到这个点后挂在当前根的儿子中，将当前根删去并递归构造即可。

时间复杂度 $O(nm)$。

代码：

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <queue>
#include <set>
#include <array>
using namespace std;

constexpr int N = 1e3 + 5;

array<vector<int>, N> G1, G2, G;
int n, m;
array<int, N> fa;
array<bool, N> del;
array<int, N> bel, in;
int idx;

void dfs(int u)
{
	if (bel[u] || del[u]) return;
	bel[u] = idx;
	for (auto& j : G[u])
	{
		dfs(j);
	}
}
array<int, N> cnt;
array<array<bool, N>, N> vs;
array<bool, N> vv;

void solve(int u, int f)
{
	if (del[u]) return;
	idx = 0;
	for (int i = 1; i <= n; i++)
	{
		bel[i] = 0;
	}
	for (int i = 1; i <= n; i++)
	{
		if (bel[i]) continue;
		idx++;
		dfs(i);
	}
	int c = count(bel.begin() + 1, bel.begin() + n + 1, bel[u]);
	if (c == 1)
	{
		fa[u] = f;
		del[u] = 1;
		return;
	}
	else
	{
		vv.fill(0);
		vector<int> pos;
		for (int i = 1; i <= n; i++)
		{
			if (bel[i] == bel[u] && in[i] == 0) pos.emplace_back(i);
			if (bel[i] == bel[u])
			{
				for (auto& x : G2[i]) vv[x] = 1;
			}
		}
		if (pos.size())
		{
			cnt.fill(0);
			for (auto& i : pos)
			{
				for (auto& j : G2[i]) cnt[j]++;
			}
			int retpos = -1;
			for (auto& i : pos)
			{
				if (!cnt[i] && !vv[i])
				{
					retpos = i;
					break;
				}
			}
			u = retpos;
			if (retpos == -1)
			{
				cout << "NIE\n";
				exit(0);
			}
			else
			{
				del[u] = 1;
				for (auto& j : G1[u]) in[j]--;
				fa[u] = f;
				for (auto& j : G1[u])
				{
					solve(j, u);
				}
			}
		}
		else
		{
			cout << "NIE\n";
			exit(0);
		}
	}
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= m; i++)
	{
		int x, y;
		char op;
		cin >> x >> y >> op;
		if (op == 'T')
		{
			G1[y].emplace_back(x);
			G[x].emplace_back(y), G[y].emplace_back(x);
			in[x]++;
		}
		else
		{
			G2[x].emplace_back(y);
			vs[x][y] = 1;
		}
	}
	int rt = -1;
	for (int i = 1; i <= n; i++)
	{
		bool tag = 1;
		for (int j = 1; j <= n; j++)
		{
			for (auto& k : G2[j]) tag &= (k != i);
			for (auto& k : G1[j]) tag &= (k != i);
			if (!tag) break;
		}
		if (tag)
		{
			rt = i;
			break;
		}
	}
	if (rt == -1) cout << "NIE\n";
	else
	{
		for (int i = 1; i <= n; i++)
		{
			if (i == rt || find(G[rt].begin(), G[rt].end(), i) != G[rt].end()) continue;
			G1[rt].emplace_back(i);
			G[rt].emplace_back(i);
			G[i].emplace_back(rt);
			in[i]++;
		}
		solve(rt, 0);
		for (int i = 1; i <= n; i++)
		{
			int j = fa[i];
			while (j)
			{
				if (vs[i][j])
				{
					cout << "NIE\n";
					exit(0);
				}
				j = fa[j];
			}
		}
		for (int i = 1; i <= n; i++) cout << fa[i] << "\n";
	}
	return 0;
}
```
