把可达的状态之间连边，会得到一个二分图，两部分别是 $\operatorname{popcount}(u) \bmod 2 = 1/0$ 的点。

这就是二分图博弈 trick。

这个 trick 的原始题意是：给定一个二分图和起点 $s$，有一枚棋子在 $s$ 上，Alice 和 Bob 轮流移动棋子，不能走到以前走过的节点，不能移动的人输。

结论：**如果所有的二分图最大匹配都包含 $s$，则 Alice 必胜，否则 Bob 必胜**。

尝试说明一下。

定义“非匹配点”是删掉它不改变最大匹配值的点。

如果二分图最大匹配一定包含 $s$，则可以说明 Alice 可以一直按照匹配走，使 Bob 走不到任何一个非匹配点。考虑反证，如果 Bob 走到了非匹配点 $P_n$，设路径为 $s \to P_1 \to \cdots \to P_n$，匹配为 $\{(s, P_1), (P_2, P_3), \cdots, (P_{n-2}, P_{n-1})\}$，则直接沿走过的链平移会得到大小相同的匹配 $\{(P_1, P_2), (P_3, P_4), \cdots, (P_{n-1}, P_n)\}$，这与最大匹配一定包含 $s$ 矛盾。所以 Bob 不会走到任何一个匹配点。

如果最大匹配不一定包含 $s$，考虑某个不包含 $s$ 的最大匹配。在这种情形下，无论先手选择哪个点，它都一定是匹配点，否则设这个点为 $p$，则发现了一个新匹配 $(s, p)$，与最大匹配矛盾。之后后手一直按照匹配选点即可，先手不可能选到非匹配点，因此先手必败。

证毕。

现在的问题是判断 $s$ 是否在所有最大匹配中。可以先跑一次匈牙利算法求出一组最大匹配。对匈牙利算法中所有未选中的点，用它尝试替换原有的匹配，如果能替换就说明被替换掉的点不一定在最大匹配中。直接遍历一遍打上标记即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 12;

int n, m, rev[1 << 10];
char s[2][N], sh[N];
bool legal[1 << 10], vis[1 << 10], ans[1 << 10];
vector<int> g[1 << 10];

bool dfs(int u)
{
	for(auto v : g[u])
	{
		if(vis[v]) continue;
		vis[v] = 1;
		if(rev[v] == -1 || dfs(rev[v]))
			{rev[v] = u; return 1;}
	}
	return 0;
}

void dfs1(int u)
{
	ans[u] = 1;
	for(auto v : g[u])
	{
		if(vis[v]) continue;
		vis[v] = 1, dfs1(rev[v]);
	}
	return;
}

void solve()
{
	cin >> n >> m >> (s[0] + 1) >> (s[1] + 1);
	for(int i = 0; i < (1 << n); i++)
		legal[i] = 1, rev[i] = -1, ans[i] = 0;
	int st = 0, gst;
	for(int i = 1; i <= n; i++)
		st = st * 2 + (s[0][i] == s[1][i]);
	gst = __builtin_popcount(st) & 1;
	for(int i = 1; i <= m; i++)
	{
		cin >> (sh + 1);
		int ht = 0;
		for(int j = 1; j <= n; j++)
			ht = ht * 2 + (sh[j] == '=');
		legal[ht] = 0;
	}
	for(int u = 0; u < (1 << n); u++)
	{
		if(!legal[u] || (__builtin_popcount(u) & 1) != gst) continue;
		for(int j = 1; j <= n; j++)
		{
			int v = u ^ (1 << (j - 1));
			if(legal[v]) g[u].push_back(v);
		}
	}
	for(int i = 0; i < (1 << n); i++)
	{
		if((__builtin_popcount(i) & 1) != gst) continue;
		memset(vis, 0, sizeof vis);
		if(!dfs(i))
		{
			memset(vis, 0, sizeof vis);
			dfs1(i);
		}
	}
	cout << (ans[st] ? "Bob" : "Alice") << '\n';
	for(int i = 0; i < (1 << n); i++) g[i].clear();
	return;
}

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
