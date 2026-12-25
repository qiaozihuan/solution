牛逼题啊。

首先一个朴素的想法是按题意模拟，直接暴力把根到 $u$ 路径的背包数组存下来，然后每次插入撤销直接用。

时间复杂度 $\Theta(qV)$，5s 时限稳稳的。

但是空间复杂度也是 $\Theta(qV)$，空限 64MB，一条链出来铁炸啊。

你考虑一条链怎么优化空间，然后你发现这很睿智，你直接拿背包数组在链上滚出来一个数组就完了。

然后现在变成了树，你想一下树跟链的关系 $\to$ 重链剖分，启动！

重链剖分告诉我们一个点跳到根结点最多经过 $\log$ 条重链。这启发我们在这些重链上直接滚出来 dp 数组。

现在问题是：比如我先递归了重儿子，做下去，如果回溯回来的时候重链信息完全被滚坏了，轻儿子递归不了了。

然后你发现这是 naive 问题，先递归轻儿子就解决了，这不就是 dsu on tree 吗。（dsu on tree 是对于重链的静态链分治）

于是整个问题就解决了，时间复杂度 $\Theta(qV)$，空间复杂度 $\Theta(V \log q)$。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for(int i = a; i <= b; i++)
#define pb push_back
using namespace std;
using ld = long double;
typedef unsigned long long int ll;
using pii = pair<int, int>;
constexpr int maxn = 2e4 + 10, mx = 1e5, B = 217, mod = 1e9 + 7;
const ll inf = 1145141919810520L;
vector<int> g[maxn]; int son[maxn], siz[maxn], w[maxn], c[maxn], ans[maxn], q, V, f[17][maxn];
void dfs1(int u) { siz[u] = 1; for (auto v : g[u]) dfs1(v), siz[u] += siz[v], (siz[v] > siz[son[u]] && (son[u] = v)); }
void dfs2(int u, int s, int t) {
	for (int i = 0; i <= V; i++) f[s][i] = max(f[t][i], i >= w[u] ? f[s][i - w[u]] + c[u] : 0), ans[u] = max(ans[u], f[s][i]);
	for (auto v : g[u]) if (v != son[u]) dfs2(v, s + 1, s); if (son[u]) dfs2(son[u], s, s);
}
char op[20]; int st[maxn], id[maxn], top, tot;
int main() {
	scanf("%d%d", &q, &V); 
	for (int i = 1; i <= q; i++) {
		scanf("%s", op);
		if (op[0] == 'a') st[++top] = ++tot, scanf("%d%d", &w[tot], &c[tot]), (top - 1 && (g[st[top - 1]].pb(tot), 0));
		else --top;
		if (top) id[i] = st[top]; 
	}
	for (int i = 1; i <= tot; i++) if (!siz[i]) dfs1(i), dfs2(i, 1, 0);
	for (int i = 1; i <= q; i++) printf("%d\n", ans[id[i]]);
	return 0;
}
```
