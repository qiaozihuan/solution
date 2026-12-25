题意：

给定一个长度为 $n$ 的小写英文字符串 $s$ 和 $q$ 次询问。每次给一个大小为 $k_i$ 的整数集合，询问集合内两两不同数代表的后缀的 LCP 的长度和，对大质数取模。

$1 \leq n \leq 5 \times 10^5$，$1 \leq \sum k_i \leq 3 \times 10^6$，时限 $3$ 秒，空间限制 $512$ MB。

解法：

刻画后缀 LCP 的常见做法有很多。

一个做法是，考虑后缀排序，根据 SA 相关结论，两个后缀的 LCP 等价于区间 $\min$。询问时先进行相邻的 RMQ，然后单调栈求值即可。

另一方面，仍然考虑 SA，但是将区间 $\min$ 刻画为笛卡尔树上 LCA 点权，显然对询问点建虚树即可。

不用 SA，直接考虑后缀树。容易发现后缀 LCP 等于后缀树上 LCA 到根路径长，进一步等于反串 SAM 的 Link 树上 LCA 的等价类最大长度。所以同样对询问点建虚树即可。


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <array>
#include <queue>
#include <vector>
#include <set>
using namespace std;

using ll = long long;

constexpr int N = 1e6 + 5;

int n, q;
string s;
array<vector<int>, N> G, NG;
array<int, N> dfn;
array<int, N> sza, szb;
array<bool, N> isa, isb;
array<int, N> pos, len;

struct Node
{
	array<int, 26> son;
	int fa, len;
};

int id;
array<Node, N> g;
int lst, tot;
array<array<int, 20>, N> faf;
array<int, N> dep;

void SAM_Extend(int c)
{
	int p = lst, np = lst = ++tot;
	g[np].len = g[p].len + 1;
	for (; p && g[p].son[c] == 0; p = g[p].fa) g[p].son[c] = np;
	if (!p) g[np].fa = 1;
	else
	{
		int q = g[p].son[c];
		if (g[q].len == g[p].len + 1) g[np].fa = q;
		else
		{
			int nq = ++tot;
			g[nq] = g[q];
			g[nq].len = g[p].len + 1;
			g[np].fa = g[q].fa = nq;
			for (; p && g[p].son[c] == q; p = g[p].fa) g[p].son[c] = nq;
		}
	}
}

void dfs(int u)
{
	dfn[u] = ++id;
	for (auto& j : G[u])
	{
		dep[j] = dep[u] + 1;
		faf[j][0] = u;
		dfs(j);
	}
}

inline int LCA(int u, int v)
{
	if (dep[u] < dep[v]) swap(u, v);
	int k = dep[u] - dep[v], c = 0;
	while (k)
	{
		if (k & 1) u = faf[u][c];
		k >>= 1;
		c++;
	}
	if (u == v) return u;
	for (int i = 19; i >= 0; i--) if (faf[u][i] ^ faf[v][i]) u = faf[u][i], v = faf[v][i];
	return faf[u][0];
}

ll ans = 0ll;

inline void dfs2(int u)
{
	sza[u] = isa[u];
	szb[u] = isb[u];
	for (auto& j : NG[u])
	{
		dfs2(j);
		sza[u] += sza[j], szb[u] += szb[j];
	}
	//cout << "!!!: " << u << " " << len[u] << " " << len[u] << "\n";
	for (auto& j : NG[u])
	{
		ans += 1ll * len[u] * sza[j] * (szb[u] - szb[j]);
	}
	if (isa[u]) ans += 1ll * len[u] * szb[u];
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	lst = tot = 1;
	cin >> n >> q >> s;
	reverse(s.begin(), s.end());
	s = " " + s;
	for (int i = 1; i <= n; i++) SAM_Extend(s[i] - 'a');
	for (int i = 2; i <= tot; i++) G[g[i].fa].emplace_back(i), len[i] = g[i].len;
	int nowpos = 1;
	for (int i = 1; i <= n; i++) pos[i] = (nowpos = g[nowpos].son[s[i] - 'a']);
	dfs(1);
	for (int j = 1; j <= 19; j++)
	{
		for (int i = 1; i <= tot; i++) faf[i][j] = faf[faf[i][j - 1]][j - 1];
	}
	while (q--)
	{
		ans = 0ll;
		int sa; 
		cin >> sa;
		int sb = sa;
		vector<int> va, vb, comb;
		ll sum = 0ll;
		for (int i = 1; i <= sa; i++)
		{
			int x;
			cin >> x;
			int rx = x;
			x = pos[n - x + 1];
			if (isa[x]) continue;
			sum += n - rx + 1;
			va.emplace_back(x);
			isa[x] = 1;
			isb[x] = 1;
			comb.emplace_back(x);
		}
		vb = va;
		comb.emplace_back(1);
		sort(comb.begin(), comb.end(), [&](const int& x, const int& y) {return dfn[x] < dfn[y]; });
		comb.erase(unique(comb.begin(), comb.end()), comb.end());
		int sz = comb.size();
		for (int i = 0; i + 1 < sz; i++)
		{
			comb.emplace_back(LCA(comb[i], comb[i + 1]));
		}
		sort(comb.begin(), comb.end(), [&](const int& x, const int& y) {return dfn[x] < dfn[y]; });
		comb.erase(unique(comb.begin(), comb.end()), comb.end());
		for (int i = 0; i + 1 < comb.size(); i++)
		{
			int L = LCA(comb[i], comb[i + 1]);
			NG[L].emplace_back(comb[i + 1]);
		}
		dfs2(1);
		ans -= sum;
		ans /= 2;
		cout << ans % 23333333333333333ll << "\n";
		for (auto& i : va) isa[i] = 0;
		for (auto& i : vb) isb[i] = 0;
		for (auto& i : comb) NG[i].clear(), NG[i].shrink_to_fit();
	}
	return 0;
}
```
