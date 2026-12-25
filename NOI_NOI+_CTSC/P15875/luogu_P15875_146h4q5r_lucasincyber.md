[题目传送门](https://www.luogu.com.cn/problem/P15875)
## 思路
我们发现动态维护每一个点的邻居的最大值以及达到最大值的个数非常困难，所以考虑强化条件。钦定 $u$ 在操作时，$u$ 的所有邻居的个数相同。这样我们就知道操作到 $u$ 后，$w_u \leftarrow w_u + \operatorname{deg}_u$。而由于这个限制，$u$ 的每个邻居在被操作后都会从 $u$ 哪里拿到一个，所以最后 $w_u$ 与初始的相同。

考虑怎么构造。从上往下递推，当到达 $u$ 时，我们知道它的所有邻居必须在这个时刻相等，且都等于 $fa$ 的值（这里令 $fa$ 为 $u$ 的父亲），因为 $fa$ 也是 $u$ 的一个邻居。由于我们是自上往下，所以 $w_{fa}$ 我们是知道的。令 $c(u, t)$ 代表 $u$ 在 $t$ 时刻的值，那么：
$$
c(u, t) = w_u - \sum_{(u, v) \in E} [v < t] + [u < t] \times \operatorname{deg}_u
$$
也就是讨论了一下那些点在 $t$ 时刻已经从 $u$ 抢走了，还有 $u$ 有没有抢邻居的。那实际上我们就是要使得 $\forall v \in \operatorname{son}(u), c(v, u) = c(fa, u)$。

所以我们在从上往下递推的过程中，我们可以得出在一个特定时刻的时候 $w_v$ 的值。那么我们再利用上面的式子，移项后就可以得出原始 $w_v$ 的值。

可以证明构造的 $w$ 的极差 $\le n - 1$。虽然我不会。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 5;

int n;
int w[N], deg[N];
vector<int> tr[N];

int calc(int u, int t)
{
	int pos = lower_bound(tr[u].begin(), tr[u].end(), t) - tr[u].begin();
	if (u < t) return w[u] - pos + deg[u];
	return w[u] - pos;
}

int calc2(int u, int t, int now)
{
	int pos = lower_bound(tr[u].begin(), tr[u].end(), t) - tr[u].begin();
	if (u < t) return now + pos - deg[u];
	return now + pos;
}

void dfs(int u, int fa)
{
	int now = calc(fa, u);
	for (int v : tr[u])
	{
		if (v == fa) continue;
		w[v] = calc2(v, u, now);
		dfs(v, u);
	}
}

int main()
{
	scanf("%d", &n);
	for (int i = 1, u, v; i < n; i++)
	{
		scanf("%d%d", &u, &v);
		tr[u].push_back(v);
		tr[v].push_back(u);
		deg[u]++, deg[v]++;
	}
	for (int i = 1; i <= n; i++)
		sort(tr[i].begin(), tr[i].end());
	dfs(1, 0);
	int minn = 1e9;
	for (int i = 1; i <= n; i++)
		minn = min(minn, w[i]);
	for (int i = 1; i <= n; i++)
		w[i] += (n - minn);
	for (int i = 1; i <= n; i++)
		printf("%d ", w[i]);
	return 0;
}
```
