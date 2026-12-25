### [题目传送门](https://www.luogu.com.cn/problem/P17878)

看到中位数，依然是考虑二分答案。设当前二分到 $mid$。我们定义划分的连通块中，权值 $\geq mid$ 的贡献为 $+1$，设有 $a$ 块，$<mid$ 的贡献为 $-1$，设有 $b$ 块。则合法判定满足贡献和为 **正数**，即 $a-b>0$。

:::info[为什么判定不需要考虑连通块奇偶性的限制？]

假设我们找到了一种方案，使得 $a-b>0$，但是 $a+b$ 是偶数，此时是不合法的。因为 $a-b$ 与 $a+b$ 奇偶性相同，此时 $a-b$ 也是偶数，又因 $a-b>0$，故 $a-b\geq 2$。于是，**我们总能通过一定的切分凑出最后的合法情况，使得中位数仍然 $\geq mid$**。于是奇偶性的限制就没用了。

:::

接下来，我们考虑设计一个树形 dp 完成判定。对于节点 $u$，我们需要记录一个它有可能与父亲合并的连通块，但是如果我们记录全部的连通块，会导致状态数爆炸。

于是我们想到，**只需要记录最优的两种情况**。

:::info[为什么只保留两个就够了？]

设最优贡献为 $F$，次优的为 $F-1$。

贡献 $F$ 的情况显然要保留，且相同贡献下，权值和越大，才越有可能变成 $\geq mid$ 的块。

贡献 $F-1$ 的情况，也可能要保留。因为它有可能对应的待合并块的权值极大，当它合并到父亲时，最终根节点包含在了一个 $\geq mid$ 的连通块里，它的最终贡献和有可能大于等于 $F$ 情况产出的最终贡献和。

为什么不需要保留 $F-2$ 及以下？

因为哪怕 $F-2$ 的权值和再大，它最终也至多只能让根节点对应连通块变成 $\geq mid$ 的块（贡献和 $+2$），至多贡献和为 $F-2+2=F$，是不优于 $F$ 的。其余情况同理。

:::

接下来就能设计 dp 了。$dp_u$ 存储两个二元组 $(val_0,F)$ 和 $(val_1,F-1)$，表示最优的两种情况的权值和和贡献和。考虑转移，对于 $u$ 的所有儿子 $v$，将 $dp_v$ 合并到 $dp_u$。对于 $dp_u$ 的每个状态 $A=(val_A,F_A)$ 和 $dp_v$ 的每个状态 $B=(val_B,F_B)$，分类讨论：

+ 切断边 $(u,v)$：$v$ 的待合并块完成封闭。如果 $val_B\geq mid$，则贡献 $+1$，否则 $-1$。新状态即为 $(val_A,F_A+F_B+add)$，其中 $add$ 为上述的 $B$ 的贡献。
+ 保留边 $(u,v)$：合并 $v$ 的待合并块，新状态即为 $(val_A+val_B,F_A+F_B)$。

将所有的新状态中保留贡献最优的两个，即为 $dp_u$ 的状态。如果贡献和相同，则优先保留权值和大的。

注意在根节点处要把所有没封闭的连通块封闭。

取决于实现，时间复杂度 $O(n\log V)$ 或 $O(n\log n\log V)$，可以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define pb emplace_back
typedef long long ll;
const int N = 1e5 + 10;
const ll INF = 4000000000000000000LL;
vector<int> g[N];
ll w[N];
int n, par[N], ord[N];
int dp_cnt[N];
ll dp_val[N][2];
int dp_sc[N][2];
il bool chk(ll x)
{
	for(int i = n - 1;i >= 0;--i)
	{
		int u = ord[i];
		dp_cnt[u] = 1;
		dp_val[u][0] = w[u];
		dp_sc[u][0] = 0;
		for(int v : g[u])
		{
			if(v == par[u]) continue;
			int nc = 0;
			ll nv[10];
			int ns[10];
			for(int a = 0;a < dp_cnt[u];++a)
			{
				for(int b = 0;b < dp_cnt[v];++b)
				{
					nv[nc] = dp_val[u][a];
					ns[nc] = dp_sc[u][a] + dp_sc[v][b] + (dp_val[v][b] >= x ? 1 : -1);
					++nc;
					nv[nc] = dp_val[u][a] + dp_val[v][b];
					ns[nc] = dp_sc[u][a] + dp_sc[v][b];
					++nc;
				}
			}
			int m = -1e9;
			for(int i = 0;i < nc;++i) 
				if(ns[i] > m) m = ns[i];
			ll v1 = -INF, v2 = -INF;
			for(int i = 0;i < nc;++i)
			{
				if(ns[i] == m)
				{
					if(nv[i] > v1) v1 = nv[i];
				}
				else if(ns[i] == m - 1)
				{
					if(nv[i] > v2) v2 = nv[i];
				}
			}
			dp_cnt[u] = 0;
			if(v1 != -INF)
			{
				dp_val[u][dp_cnt[u]] = v1;
				dp_sc[u][dp_cnt[u]] = m;
				++dp_cnt[u];
			}
			if(v2 != -INF)
			{
				dp_val[u][dp_cnt[u]] = v2;
				dp_sc[u][dp_cnt[u]] = m - 1;
				++dp_cnt[u];
			}
		}
    }
	for(int i = 0;i < dp_cnt[1];++i)
	{
		int fn = dp_sc[1][i] + (dp_val[1][i] >= x ? 1 : -1);
		if(fn > 0) return true;
	}
	return false;
}
il void solve()
{
	cin >> n;
	for(int i = 1;i <= n;++i)
	{
		cin >> w[i];
		g[i].clear();
	}
	for(int i = 1;i < n;++i)
	{
		int u, v;
		cin >> u >> v;
		g[u].pb(v), g[v].pb(u);
	}
	int ct = 0;
	static int st[N];
	int tp = 0;
	st[tp++] = 1;
	par[1] = 0;
	while(tp)
	{
		int u = st[--tp];
		ord[ct++] = u;
		for(int v : g[u])
		{
			if(v != par[u])
			{
				par[v] = u;
				st[tp++] = v;
			}
		}
	}
	ll l = -2000000000000000000LL, r = 2000000000000000000LL;
	while(l < r)
	{
		ll mid = l + (r - l + 1) / 2;
		if(chk(mid)) l = mid;
		else r = mid - 1;
	}
	cout << l << "\n";
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int C, T;
	cin >> C >> T;
	while(T--) solve();
	return 0;
}
```
