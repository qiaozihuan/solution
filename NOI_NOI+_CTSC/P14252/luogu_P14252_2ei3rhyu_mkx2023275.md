### 题目描述

给定一个 $n$ 个点的完全图，每个点有点权 $w_i$，你每次可以对一个点进行操作，使得所有其他点 $j$ 的点权 $w_j$ 流向 $i$ 两点间点权 $v_{i, j}$ 这么多。称一个图合法当且仅当能够进行无限次操作。有两个任务，一是需要给定图，构造一组 $\sum w_i$ 最小的合法权值数组 $w$。另外一个是给定图和 $w$，判断图是否合法。

### 思路

先考虑第一问。观察样例，发现样例是通过重复循环一个序列达成的无限次操作。这样构造要求每个点在循环节中操作次数相同（不相同无法满足操作一个循环节后 $w$ 不变）。模拟一下小样例，发现 $3, 5, 4, 2, 1$ 也是一组样例的合法解，这启发我们可不可以构造一个顺序，然后按照这个顺序操作一遍所有点，这样做每个点的点权可以设为在它之前操作的点到达它的权值之和。发现无论什么顺序，一条边的边权总会贡献到其中一个端点上，所以 $\sum w$ 一定是所有边权的和。这样我们随便选一个顺序 $1 \sim n$，然后按顺序求一遍点权就可以了。

```cpp
for (int i = 1; i <= n; i ++ )
{
	int val = 0;
	for (int j = h[i]; ~j; j = ne[j]) val += (e[j] < i) * w[j];
	cout << val << ' ';
}
```

交上去发现只能过链的点，检查一下没有问题。这时我们突然反应题目不保证图联通，对于所有联通块，只要找到一个能无限次操作，其它联通块不操作也行。所以取所有联通块的答案的最小值即可，可以拿到第一问的 $40pts$。

第二问仿照第一问的思路。为了方便我们只考虑图联通，不联通类似第一问的处理方法。只要存在一个遍历顺序使得满足之前的限制即可。直接贪心不好做，我们考虑倒着做，从后往前确定顺序。每次可以任意选一个点满足这个点的 $w_i \ge$ 它所有临边的权值之和，然后把这个点和它的所有临边全部删掉，并把它加入答案序列。

然后就可以通过了，时间复杂度 $O(n + m)$。

:::info[代码]
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <queue>

#define int long long

using namespace std;

const int N = 300010, M = 1000010;

int n, m;
int h[N], e[M * 2], w[M * 2], ne[M * 2], idx;
int val[N], ans;
bool st[N];
vector<int> p;

void add(int a, int b, int c)
{
	e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u)
{
	st[u] = true, ans += val[u];
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		if (!st[j]) dfs(j);
	}
}

void dfs2(int u)
{
	st[u] = true, p.push_back(u);
	for (int i = h[u]; ~i; i = ne[i])
	{
		int j = e[i];
		if (!st[j]) dfs2(j);
	}
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	int type;
	cin >> type;
	cin >> n >> m;
	memset(h, -1, sizeof h);
	while (m -- )
	{
		int a, b, c;
		cin >> a >> b >> c;
		add(a, b, c), add(b, a, c);
	}
	
	if (type == 1)
	{
		for (int i = 1; i <= n; i ++ )
			for (int j = h[i]; ~j; j = ne[j])
				val[i] += (e[j] < i) * w[j];
		int res = 1e18, pos = -1;
		for (int i = 1; i <= n; i ++ )
			if (!st[i])
			{
				ans = 0;
				dfs(i);
				if (ans < res) res = ans, pos = i;
			}
		memset(st, 0, sizeof st);
		dfs(pos);
		for (int i = 1; i <= n; i ++ )
			if (st[i]) cout << val[i] << ' ';
			else cout << 0 << ' ';
	}
	else
	{
		for (int i = 1; i <= n; i ++ ) cin >> val[i];
		bool success = false;
		for (int i = 1; i <= n; i ++ )
			if (!st[i])
			{
				p.clear();
				dfs2(i);
				queue<int> q;
				for (int j : p)
				{
					for (int k = h[j]; ~k; k = ne[k]) val[j] -= w[k];
					if (val[j] >= 0) q.push(j);
				}
				int count = 0;
				while (!q.empty())
				{
					count ++ ;
					int t = q.front(); q.pop();
					for (int j = h[t]; ~j; j = ne[j])
					{
						int k = e[j];
						val[k] += w[j];
						if (val[k] - w[j] < 0 && val[k] >= 0) q.push(k);
					}
				}
				success |= (count == (int)p.size());
			}
		cout << (success ? "YES" : "NO") << '\n';
	}
	
	return 0;
}
```
:::
