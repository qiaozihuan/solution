### [P14509 树上求值 tree](https://www.luogu.com.cn/problem/P14509)
这个题和 P6623 有什么区别？自己看完题很快就会做了，但是被卡常了。$\\$
首先这个 $f(x)$ 需要拆位算，所以直接往 trie 上想。首先考虑 $x$ 子树内的点，那么就是求 $\sum \limits _{y \in \operatorname{subtree}(x)}f(y+d_x)$。这个东西考虑 trie 树合并，支持全局减一即可。然后考虑子树外的怎么算，那么 lca 一定在 $x \to R$ 的链上，考虑在祖先那个点把 $x$ 的子树贡献减掉即可。那么树上差分即可。$
\mathcal O(Tn \log V)$。给一个没有卡常的代码。
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;

int n, _R, mod;
int hd[N], to[N << 1], nxt[N << 1], cnt;
int son[N * 25][2], val[N * 25], sz[N * 25], idx;
int a[21], b[21], s[N], dfn[N], siz[N], dn;
int R[N], d[N];

void addedge(int u, int v) {
	to[ ++ cnt] = v, nxt[cnt] = hd[u], hd[u] = cnt;
}
void ins(int &x, int k, int y) {
	if (!x) x = ++ idx; 
	if (k == 21) {
		sz[x] ++ ;
		return val[x] = sz[x], void();
	}
	if (y >> k & 1) ins(son[x][1], k + 1, y);
	else ins(son[x][0], k + 1, y);
	val[x] = (1ll * val[son[x][1]] * b[k] % mod + 1ll * val[son[x][0]] * a[k] % mod) % mod;
	sz[x] = sz[son[x][0]] + sz[son[x][1]];
}
void add(int x, int k) {
	if (!x) return ;
	if (k == 21) return val[x] = sz[x], void();
	swap(son[x][0], son[x][1]);
	add(son[x][1], k + 1);
	val[x] = (1ll * val[son[x][1]] * b[k] % mod + 1ll * val[son[x][0]] * a[k] % mod) % mod;
	sz[x] = sz[son[x][0]] + sz[son[x][1]];
}
int mer(int x, int y, int k) {
	if (!x || !y) return x | y;
	if (k == 21) return sz[x] += sz[y], val[x] = sz[x], x;
	son[x][0] = mer(son[x][0], son[y][0], k + 1);
	son[x][1] = mer(son[x][1], son[y][1], k + 1);
	val[x] = (1ll * val[son[x][1]] * b[k] % mod + 1ll * val[son[x][0]] * a[k] % mod) % mod;
	sz[x] = sz[son[x][0]] + sz[son[x][1]];
	return x;
}

void dfs(int id, int fa) {
	siz[id] = 1; dfn[id] = ++ dn; d[id] = d[fa] + 1;
	ins(R[id], 0, id + d[id]);
	for (int _ = hd[id]; _; _ = nxt[_]) {
		int it = to[_];
		if (it == fa) continue ;
		dfs(it, id); siz[id] += siz[it];
		add(R[it], 0);
		(s[dfn[it]] += mod - val[R[it]]) %= mod;
		(s[dfn[it] + siz[it]] += val[R[it]]) %= mod; R[id] = mer(R[id], R[it], 0);
	}
	(s[dfn[id]] += val[R[id]]) %= mod;
	(s[dfn[id] + siz[id]] += mod - val[R[id]]) %= mod;
}

void mian() {
	scanf("%d%d", &_R, &mod);
	for (int i = 0; i <= 20; i ++ ) scanf("%d", &a[i]);
	for (int i = 0; i <= 20; i ++ ) scanf("%d", &b[i]);
	for (int i = 1; i <= n; i ++ ) R[i] = 0, s[i] = 0;
	for (int i = 0; i <= idx; i ++ ) son[i][0] = son[i][1] = 0, val[i] = sz[i] = 0;
	idx = dn = 0; dfs(_R, 0); long long res = 0;
	for (int i = 1; i <= n; i ++ ) {
		(s[i] += s[i - 1]) %= mod;
		(s[i] += mod) %= mod;
	} 
	for (int i = 1; i <= n; i ++ ) res ^= (1ll * i * s[dfn[i]]);
	printf("%lld\n", res);
}

int main() {
	scanf("%d", &n);
	for (int i = 0, u, v; i < n - 1; i ++ ) {
		scanf("%d%d", &u, &v);
		addedge(u, v), addedge(v, u);
	} int T; scanf("%d", &T);
	while (T -- ) mian();
	return 0;
}
```
