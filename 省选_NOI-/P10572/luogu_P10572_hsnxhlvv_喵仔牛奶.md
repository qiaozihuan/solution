# Solution

假设我们在 $u,v$ 间确定了一条简单路径。可以发现，要经过一个简单路径外的点，只有这一种情况：
- $u$ 在简单路径上，$v$ 不在简单路径上，$u,v$ 间有边且 $u,v$ 括号相同。在 $u,v$ 间反复横跳。

这是容易证明的，因为长度 $\geq2$ 的简单路径外的路径可以拆解为长度为 $1$ 的；而若 $u,v$ 括号不同，跳出去没有意义。

我们定义括号为 `(` 且存在相邻的括号相同的点为红点，括号为 `)` 且存在相邻的括号相同的点为蓝点。

我们可以归纳出合法的情况：
- $u,v$ 可以通过 `()()..()` 的形式直接联通。
- $u$ 通过 `()()..()` 的形式联通到红点 $p$，$v$ 通过 `()()..()` 的形式联通到蓝点 $q$，$p,q$ 间通过长度为**偶数**的路径联通。

对于情况二，$u\to p,q\to v$ 路径上的括号都恰好匹配，我们在 $p$ 处来回跳跃 $10^{100}$ 次，即可保证 $p,q$ 路径间的右括号不会失配，我们在 $q$ 处来回跳跃直到使剩下的左括号匹配完即可。由于 $p,q$ 处来回跳跃只能增加偶数个括号，而 $u\to p,q\to v$ 路径长度必定为偶数，所以要保证 $p\to q$ 路径的长度为偶数。

具体地，将原图 $G$ 断开所有 $u,v$ 括号不同的边 $(u,v)$ 形成新图 $G'$。处理出 $u$ 在 $G$ 中的连通块编号与在 $G'$ 中通过 `()()..()` 的形式形成的联通块编号（代码中的 `vs` 数组与 `bel` 数组）。处理出 $u$ 在 $G'$ 中是否联通红点与蓝点（代码中的 `st` 数组）以判断能否联通到 $p,q$。这部分 dfs 即可完成。

对于 $p\to q$ 的路径，由于 $u\to p,p\to u$ 来回两次的路径长度为偶数没有影响，我们强制到 $p$ 后走回 $u$，到 $q$ 后走回 $v$，再判断 $u,v$ 间是否有长度为偶数的路径。对 $G$ 中 $u,v$ 所处的连通块黑白染色，若该连通块有奇环则必定存在偶数长度路径，否则仅当 $u,v$ 颜色不同时存在偶数长度路径。这部分也可在 dfs 中顺便完成。代码中，`odd` 表示该连通块有无奇环，`dis` 表示黑白染色中的颜色。

综上，进行两遍 dfs 即可。时间复杂度 $\mathcal{O}(n+m+q)$。

# Code

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e6 + 5;
	int n, m, q, u, v, ct, a[N], col[N], bel[N], vs[N], dis[N], odd[N], st[N], rs[N]; char ch;
	vector<int> G[N];
	void dfs1(int u, int id, int t) {
		bel[u] = id, st[id] |= 1 << col[u];
		for (int v : G[u])
			if (!bel[v] && a[u] != a[v]) dfs1(v, id, t ^ 1);
	}
	void dfs2(int u, int id) {
		vs[u] = id;
		for (int v : G[u]) {
			if (!vs[v]) dis[v] = dis[u] ^ 1, dfs2(v, id);
			if (dis[u] == dis[v]) odd[id] = 1;
		}
	}
	int main() {
		cin >> n >> m >> q;
		REP(i, 1, n) cin >> ch, a[i] = (ch == '(' ? 1 : -1);
		REP(i, 1, m) cin >> u >> v, G[u].pb(v), G[v].pb(u);
		REP(i, 1, n) for (int v : G[i]) {
			if (a[i] == 1 && a[v] == 1) col[i] = 1;
			if (a[i] == -1 && a[v] == -1) col[i] = 2;
		}
		REP(i, 1, n) {
			if (!vs[i]) dfs2(i, i);
			if (!bel[i]) dfs1(i, ++ ct, 0);
		}
		REP(i, 1, q) {
			cin >> u >> v;
			if (a[u] != 1 || a[v] != -1 || vs[u] != vs[v]) continue;
			if (bel[u] == bel[v]) rs[i] = 1;
			if ((odd[vs[u]] || dis[u] != dis[v]) && (st[bel[u]] >> 1 & 1) && (st[bel[v]] >> 2 & 1)) rs[i] = 1;
		}
		REP(i, 1, q) cout << rs[i];
		cout << '\n';
		return 0;
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
