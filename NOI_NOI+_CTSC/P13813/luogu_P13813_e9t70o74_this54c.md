实际上，本题并不需要考虑无穷级数或者拿矩阵快速幂卡精度。

考虑这个利润流动的过程。

对于一条利润流动的路径，发现最终剩余等于所有边的累乘。

发现这个过程是可以转移的，但是由于图有环，存在后效性。于是我们只能进行高斯消元。我们枚举起点然后高斯消元，到这里应该是 $O(n^4)$ 的。

观察题目描述。

---

如果公司 P 和 Q 属于不同的行业，则不可能出现以下两种情况同时成立：

- P 持有 Q 的（可能是间接的）股份。
- Q 持有 P 的（可能是间接的）股份。

这两种情况中至多有一种成立，也可以都不成立。

---

这段的意思就是说，行业之间构成的图是 DAG。

发现题目如果只给到这没啥意义，继续观察数据范围。

---

- 每个行业的公司数量小于 10。

---

那还说啥了兄弟，直接跑 Tarjan 缩点了。

对于一个强连通分量内部的点，直接枚举起点并高斯消元。

对于缩点后的 DAG，由于不存在后效性，可以直接转移。

于是发现各部分的时间复杂度计算出来都是 $10^8$，于是就过了。

```cpp
#include <bits/stdc++.h>
#define N 1010
#define lb long double
using namespace std;
int n, q;
char op, c;
int x, k;
lb y;
vector<pair<int, lb>> fm[N], nxt[N];
vector<tuple<int, int, lb>> E[N];
int dfn[N], low[N], dfc, stk[N], tp, tot, clr[N], cnt;
bool vis[N];
lb dis[N][N];
bool ins[N];
vector<int> ps[N];
lb m[N][N];
int hsh[N], to[N];
void tarjan(int x)
{
	dfn[x] = low[x] = ++dfc;
	stk[++tp] = x, vis[x] = 1;
	for (auto [v, w] : nxt[x])
		if (!dfn[v]) tarjan(v), low[x] = min(low[x], low[v]);
		else if (vis[v]) low[x] = min(low[x], dfn[v]);
	if (low[x] == dfn[x])
	{
		tot++;
		do ps[tot].push_back(stk[tp]), vis[stk[tp]] = 0, clr[stk[tp]] = tot;
		while (stk[tp--] != x);
	}
}
int in[N];
int l[N], h, t;
int main()
{
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
	{
		cin >> k;
		while (k--)
		{
			cin >> op >> x >> c >> y; y /= 100;
			if (op == 'P') fm[x].emplace_back(i, y);
			else nxt[i].emplace_back(x, y);
		}
	}
	for (int i = 1; i <= n; i++) if (!dfn[i]) tarjan(i);
	for (int u = 1; u <= n; u++)
		for (auto [v, w] : nxt[u])
			if (clr[u] != clr[v])
				E[clr[u]].emplace_back(u, v, w), in[clr[v]]++;
	for (int p = 1; p <= tot; p++)
	{
		assert(ps[p].size() <= 10);
		cnt = 0;
		for (int x : ps[p]) hsh[cnt] = x, to[x] = cnt, cnt++, ins[x] = 1;
		for (int s = 0; s < cnt; s++)
		{
			memset(m, 0, sizeof m);
			for (int i = 0; i < cnt; i++) m[i][i] = 1;
			m[s][cnt] = 1;
			for (int i = 0; i < cnt; i++)
				for (auto [v, w] : nxt[hsh[i]])
					if (ins[v])
						m[to[v]][i] += -w;
			for (int i = 0; i < cnt; i++)
			{
				int p = i;
				for (int j = i + 1; j < cnt; j++)
					if (fabsl(m[p][i]) < fabsl(m[j][i]))
						p = j;
				if (p != i) swap(i, p);
				assert(m[i][i] != 0);
				for (int j = cnt; j >= i; j--) m[i][j] /= m[i][i];
				for (int j = i + 1; j < cnt; j++)
					for (int k = cnt; k >= i; k--)
						m[j][k] -= m[j][i] * m[i][k];
			}
			for (int i = cnt - 1; ~i; i--)
				for (int j = 0; j < i; j++)
					m[j][cnt] -= m[j][i] * m[i][cnt];
			for (int i = 0; i < cnt; i++) dis[hsh[s]][hsh[i]] = m[i][cnt];
		}
		for (int x : ps[p]) ins[x] = 0;
	}
	h = 1, t = 0;
	for (int i = 1; i <= tot; i++) if (!in[i]) l[++t] = i;
	while (h <= t)
	{
		int u = l[h++];
		for (auto [s, v, w] : E[u])
		{
			for (int x : ps[clr[v]])
				for (int i = 1; i <= n; i++)
					dis[i][x] += dis[i][s] * dis[v][x] * w;
			if (!--in[clr[v]]) l[++t] = clr[v];
		}
	}
	for (int i = 1; i <= n; i++, cout << '\n')
		for (int j = 1; j <= q; j++)
		{
			lb sum = 0;
			for (auto [k, w] : fm[j]) sum += dis[i][k] * w;
			printf("%.6Lf ", sum);
		}
	return 0;
}
```
