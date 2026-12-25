两个问题拼接的大杂烩，有点恶心。

考虑要求选出的两条路径不交，那么这两条路径是独立的，也就是说，选出的任意两个满足不交的合法的路径，肯定会出现对于某个节点而言，一条路径在它子树内，另一条在子树外。

来想想为什么是对的，对于某个在子树内的路径 $(a,b)$，如果还有一个路径也在子树内，由于他们不交的缘故，所以存在一个点为 $lca(a,b)$ 与 $lca(c,d)$ 中深度较大的满足条件。

那么我们就可以考虑枚举一个 $u$，钦定 $(a,b)$ 为在子树外的路径，$(c,d)$ 在子树内的路径。

于是原问题被拆分成了两个子问题，分别来做最后拼接即可。

我们发现，一条 $(x,y)$ 的路径的边权异或和可以被拆分成 $(x,1) \oplus (y,1)$，于是边权化为点权，每次求的即为 $a_x \oplus a_y$。$a_i$ 表示 $(i,1)$ 路径上的边权异或和。

对于在子树外的答案，我们考虑先忽略强制要求子树外这个条件，直接上 01 Trie 得出最大的答案，我们记答案为 $(x,y)$，则只有 $(x,1)$ 和 $(y,1)$ 的路径上无法使用这个答案，对于这么多分别按深度大小重做一遍 01 Trie 即可。

这么一部分其实就是 [P8511 [Ynoi Easy Round 2021] TEST_68](https://www.luogu.com.cn/problem/P8511)。

那么对于在子树内的答案，我们先求出每个节点在重链剖分下的重儿子，然后 dsu on tree 维护这么一个重儿子就好了。

子树外部分 $O(n \log V)$，子树内部分 $O(n \log n \log V)$，$V$ 是值域。

写的很长，将就看看。

```cpp
const int N = 3e4 + 19;
int n, fa[N], a[N], qwq[N], awa[N];
vector<pii> g[N];
namespace solve_out {
	int t[N << 5][2], id[N << 5], tot = 1, o[67], in[N], stk[N], top, now, ans[N];
	void insert(int x, int W) {
		int u = 1;
		int len = 31;
		for (int i = 0; i < 32; ++i) o[i] = 0;
		while (x) {
			o[len--] = x % 2;
			x >>= 1;
		}
		for (int i = 0; i < 32; ++i) {
			if (!t[u][o[i]]) t[u][o[i]] = ++tot;
			u = t[u][o[i]];
		}
		id[u] = W;
	}
	pii getmax(int x) {
		int u = 1, len = 31;
		for (int i = 0; i < 32; ++i) o[i] = 0;
		while (x) {
			o[len--] = x % 2;
			x >>= 1;
		}
		int ans = 0;
		for (int i = 0; i < 32; ++i) {
			ans *= 2;
			if (t[u][o[i] ^ 1]) ans += o[i] ^ 1, u = t[u][o[i] ^ 1];
			else ans += o[i], u = t[u][o[i]];
		}
		return {ans, id[u]};
	}
	void jump(int x) {
		while (x) {
			// test(x);
			in[x] = 1;
			stk[++top] = x;
			x = fa[x];
		}
	}
	void clear() {
		tot = 1;
		for (int i = 0; i < (N << 5); ++i) t[i][0] = t[i][1] = id[i] = 0;
	}
	void dfs(int u, int fa, int no) {
		insert(a[u], u);
		smax(now, getmax(a[u]).F ^ a[u]);
		for (auto [i,j] : g[u]) {
			if (i == fa || i == no) continue;
			dfs(i, u, no);
		}
	}
	void solve() {
		pii use; int mx = -1;
		for (int i = 1; i <= n; ++i) {
			insert(a[i], i);
			pii U = getmax(a[i]);
			if (mx < (a[i] ^ U.F)) {
				mx = a[i] ^ U.F;
				use = {i, U.S};
			}
		}
		clear();
		jump(use.F);
		now = -1;
		for (int i = top; i; --i) {
			ans[stk[i]] = now;
			smax(now, a[stk[i]] ^ getmax(a[stk[i]]).F);
			if (i ^ 1)dfs(stk[i], stk[i+1], stk[i-1]);
		} top = 0;
		clear();
		jump(use.S);
		now = -1; stk[top+1]=0;
		for (int i = top; i; --i) {
			ans[stk[i]] = now;
			smax(now, a[stk[i]] ^ getmax(a[stk[i]]).F);
			if (i ^ 1)dfs(stk[i], stk[i+1], stk[i-1]);
		} ans[1] = 0;
		for (int i = 1; i <= n; ++i) qwq[i] = (in[i] ? ans[i] : mx);
	}
};
namespace solve_in {
	int o[36], t[N << 5][2], tot = 1;
	void insert(int x) {
		int u = 1, len = 31;
		for (int i = 0; i < 32; ++i) o[i] = 0;
		while (x) {
			o[len--] = x % 2;
			x >>= 1;
		}
		for (int i = 0; i < 32; ++i) {
			if (!t[u][o[i]]) t[u][o[i]] = ++tot;
			u = t[u][o[i]];
		}
	}
	int getmax(int x) {
		int u = 1, len = 31;
		for (int i = 0; i < 32; ++i) o[i] = 0;
		while (x) {
			o[len--] = x % 2;
			x >>= 1;
		}
		int ans = 0;
		for (int i = 0; i < 32; ++i) {
			ans *= 2;
			if (t[u][o[i] ^ 1]) ans += o[i] ^ 1, u = t[u][o[i] ^ 1];
			else ans += o[i], u = t[u][o[i]];
		} return ans;
	}
	void clear() {
		for (int i = 0; i <= tot; ++i) t[i][0] = t[i][1] = 0;
		tot = 1;
	}
	int cnt, now[N], top[N], dep[N], siz[N], son[N], dfn[N];
	void dfs(int u, int f) {
		fa[u] = f; dep[u] = dep[f] + 1;
		siz[u] = 1;
		for (auto [i, j] : g[u]) {
			if (i == f) continue;
			dfs(i, u);
			siz[u] += siz[i];
			if (siz[i] > siz[son[u]]) son[u] = i;
		}
	}
	void dfs2(int u, int f) {
		top[u] = f;
		dfn[u] = ++cnt;
		now[cnt] = u;
		if (son[u]) dfs2(son[u], f);
		for (auto [i, j] : g[u]) if (i ^ fa[u] && i ^ son[u]) dfs2(i, i);
	}
	void getval(int u, bool k = 0) {
		for (auto [i,j] : g[u]) {
			if (i == son[u] || i == fa[u]) continue;
			getval(i);
			smax(awa[u], awa[i]); 
		}
		if (son[u]) getval(son[u], 1), smax(awa[u], awa[son[u]]);
		smax(awa[u], getmax(a[u]) ^ a[u]);
		insert(a[u]);
		for (auto [i,j] : g[u]) {
			if (i == son[u] || i == fa[u]) continue;
			for (int s = dfn[i]; s <= dfn[i] + siz[i] - 1; ++s) {
				int v = now[s];
				smax(awa[u], getmax(a[v]) ^ a[v]);
				insert(a[v]);
			}
		}
		if (!k) clear();
	}
	void solve() {
		dfs(1, 0), dfs2(1, 1);
		getval(1);
	}
};
void geta(int u, int val, int f = 0) {
	fa[u] = f;
	a[u] = val;
	for (auto [i,j]:g[u]) {
		if (i ^ f) {
			geta(i, val ^ j, u);
		}
	}
}
signed main() {
	read(n);
	for (int i = 1, u, v, w; i < n; ++i) {
		read(u, v, w);
		g[u].eb(v, w), g[v].eb(u, w);
	}
	geta(1,0);
	solve_out::solve();
	solve_in::solve();
	int A = 0;
	for (int i = 2; i <= n; ++i) smax(A, qwq[i] + awa[i]);
	write(A);
	return 0;
}
```
