本题解提供一种扫描线做法，时间复杂度 $O(n\log n \left | \Sigma\right |)$。

首先这道题的暴力 dp 很简单。设 $f_{i,j}$ 表示 $i$ 号点，第一个字符是 $j$ 的最长不上升子序列长度。注意，这个 $f$ 数组是没有 $p_i$ 限制的，下文的 $g$ 才有限制。



这样子我们就可以直接 $O(n^2\left | \Sigma\right |^2)$ 暴力做。稍微后缀最大值优化可以到 $O(n^2\left | \Sigma\right |)$，但没必要。~~反正也过不了。~~

然后设 $g_{i,j}$ 表示加上 $p_i$ 限制的答案，大致含义同 $f$。

$$g_{i,j} \gets \left\{\begin{matrix} j = c_i,f_{v,k}+1(v \in sub_i,k \ge j)
 \\j \not = c_i,f_{v,k}(v \in sub_i,k \ge j,dep_v\ge dep_i+p_i)

\end{matrix}\right.$$

然后答案就是 $\max g_{i,j}$。

如何优化呢？大部分题解都忽略了 $v \in sub_i$ 的限制，使用线段树合并或树上启发式合并。但实际上，我在考虑的时候是把 $v \in sub_i$ 当做一个限制一起做。

我们希望可以使 $v \in sub_i$ 变成一个不等式。这个简单，就是 $dfn_i \le dfn_v \le dfn_i + sz_i - 1$。这个限制同时有上下界的限制，另一个 $dep_v \ge dep_i+p_i$ 只有下界限制。我们考虑按照 $dep_i$ 从大到小排序，然后扫描线求 dp 值。

因为要扫描线从大到小扫，要求区间最大值，考虑线段树。再加上有一个 $k \ge j$ 的限制，我们直接开 $\left | \Sigma \right |$ 个线段树。

这样子，每个点被加一次，就是 $O(n\log n\left| \Sigma \right|)$ 的了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 100005
il ll rd(){
	ll s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
ll n = rd(), p[N], a[N], u, v, f[N][35], g[N][35], sz[N], dep[N], dfn[N], ex;
char s[N];
vector <ll> e[N], qurey[N], upd[N];
void dfs(ll u, ll fa){
	sz[u] = 1, dfn[u] = ++ex, dep[u] = dep[fa] + 1;
	for (int v : e[u]) if (v != fa) dfs(v, u), sz[u] += sz[v];
}struct ST{
	ll tr[N << 2];
	void add(ll p, ll l, ll r, ll x, ll k){
		if (l == r) return tr[p] = max(tr[p], k), void(0);
		ll mid = (l + r) >> 1;
		if (x <= mid) add(p << 1, l, mid, x, k);
		else add(p << 1 | 1, mid + 1, r, x, k);
		tr[p] = max(tr[p << 1], tr[p << 1 | 1]);
	}ll ask(ll p, ll l, ll r, ll nl, ll nr){
		if (nl <= l && r <= nr) return tr[p];
		ll mid = (l + r) >> 1, ans = 0;
		if (nl <= mid) ans = max(ans, ask(p << 1, l, mid, nl, nr));
		if (nr > mid) ans = max(ans, ask(p << 1 | 1, mid + 1, r, nl, nr));
		return ans;
	}
}tr[35];
int main(){
	for (int i = 1; i <= n; i++) p[i] = rd();
	scanf ("%s", s + 1);
	for (int i = 1; i <= n; i++) a[i] = s[i] - 'a' + 1;
	for (int i = 1; i <= n; i++) g[i][a[i]] = f[i][a[i]] = 1;
	for (int i = 1; i < n; i++){
		u = rd(), v = rd();
		e[u].push_back(v), e[v].push_back(u);
	}dfs(1, 0);
	for (int i = 1; i <= n; i++)
		qurey[min(dep[i] + p[i], n + 1)].push_back(i), upd[dep[i]].push_back(i);
	for (int i = n; i >= 1; i--){
		for (int v : upd[i]){
			for (int j = 26; j >= 1; j--)
				f[v][j] = max(f[v][j + 1], tr[j].ask(1, 1, n, dfn[v] + 1, dfn[v] + sz[v] - 1));
			f[v][a[v]]++;
			for (int j = 1; j <= 26; j++)
				tr[j].add(1, 1, n, dfn[v], f[v][j]);
		}for (int v : qurey[i]){
			for (int j = 26; j >= 1; j--)
				g[v][j] = max(g[v][j + 1], tr[j].ask(1, 1, n, dfn[v] + 1, dfn[v] + sz[v] - 1));
			g[v][a[v]]++;
		}
	}for (int i = 1; i <= n; i++){
		ll ans = 0;
		for (int j = 1; j <= 26; j++) ans = max(ans, g[i][j]);
		printf ("%lld\n", ans);
	}
	return 0;
}

```
