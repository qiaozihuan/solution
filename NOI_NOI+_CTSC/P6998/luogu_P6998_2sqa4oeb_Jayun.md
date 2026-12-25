## 题目大意

给定一棵仙人掌图 $G$，求自同构群的阶 $|\mathrm{Aut}(G)|$。

$n,m\leq5\times10^4$。

## 思路

静态仙人掌优先考虑在对应圆方树上求解。但其实圆方树的自同构群与原仙人掌图的自同构群是不同构的，因为仙人掌中的环上的点是有连接顺序的，但在圆方树中，对应的方点丢失了环内节点的顺序信息。不过并无大碍，维护一下序关系即可。如此我们把问题转化到树上。

在有根树上的 DP 是显然的，设 $f_u$ 表示以 $u$ 为根的子树，有

$$
f_u=\lambda\left(\prod_{v\in\mathrm{son}(u)}f_v\right)\times\prod_{E\in G_u}|E|!
$$

其中 $\lambda$ 表示方点的翻转系数，当它对应的环能够左右翻转，即轴对称时为 $2$ 否则为 $1$；$G_u$ 表示 $u$ 的子树的等价同构类。有父节点时，方点确定了轴，按轴首尾判断即可。

子树等价同构类用树 Hash 维护即可。值得注意的是，方点的 Hash 值需要维护序，正反 Hash 值异或起来即可。

对于无根树，我们找同构变换不变量作根，即重心。但是重心有可能有两个，有可能是方点，我们需要讨论：
1. 重心是圆点，把重心作根直接正常 DP；
2. 重心有两个：在非退化的仙人掌上，它的圆方树的边一定是圆点连方点的二分图，即重心一圆一方，所有的自同构不可能把圆点映射到方点上，所以随便挑那个圆点当根即可；当仙人掌退化成普通无根树时，相当于重心在边上，直接把这两个重心当作一个二元环，新建一个方点作根（其实也就是裂边的 Trick）；
3. 重心是方点，此时这个环不仅可以左右翻转，还可以旋转。用 KMP 求出最小循环节就可以求出在循环位移下和自己重合的次数，乘上即可。还有此时的左右翻转判定，由于没有轴，需要断环为链然后用线性的算法判断，Manacher、exKMP 以及最小表示法都行。

对于答案，都是以阶乘的方式贡献，维护阶乘差分即可。
## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long

using namespace std;

const int N = 2e5 + 5;

inline ll read() {
	ll x = 0, f = 1;
	char c = getchar();
	while (c != '-' && (c < '0' || c > '9')) c = getchar();
	if (c == '-') f = -f, c = getchar();
	while (c >= '0' && c <= '9') x = (x << 3) + (x << 1) + c - '0', c = getchar();
	return x * f;
}

namespace Main {
	int n, m;
	int rt;
	vector <int> ce[N], e[N];

	void chkmax(int &x, int y) { x = x < y? y: x; }
	void chkmin(int &x, int y) { x = x < y? x: y; }

	int pri[N], pcnt, ppw[N], vis[N];
	void seive(int n) {
		memset(vis, -1, sizeof vis);
		for (int i = 2; i <= n; ++i) {
			if (!~vis[i]) pri[++pcnt] = i, vis[i] = pcnt;
			for (int j = 1; j <= pcnt && 1ll * i * pri[j] <= n; ++j) {
				vis[i * pri[j]] = j;
				if (i % pri[j] == 0) break;
			}
		}
	}


	int sqn;
	int dfn[N], low[N], cnt, typ[N];
	int stk[N], top;
	void Tarjan(int u) {
		stk[++top] = u; dfn[u] = low[u] = ++cnt;
		for (int v : ce[u]) {
			if (!dfn[v]) {
				Tarjan(v); chkmin(low[u], low[v]);
				if (low[v] == dfn[u]) {
					vector <int> scc = {u};
					for (int p = 0; p != v; scc.emplace_back(p = stk[top--]));
					if (scc.size() > 2) {
						typ[++sqn] = 1;
						for (int p : scc) e[p].emplace_back(sqn), e[sqn].emplace_back(p);
						sort(e[sqn].begin(), e[sqn].end(), 
							[&](const int &a, const int &b) { return dfn[a] < dfn[b]; });
					} else e[u].emplace_back(v), e[v].emplace_back(u);
				} 
			} else chkmin(low[u], dfn[v]);
		}
	}

	int siz[N], w[N];
	int cen[2];
	void getCen (int u, int fa) {
		siz[u] = 1, w[u] = 0;
		for (int v: e[u]) {
			if (v == fa) continue;
			getCen(v, u);
			siz[u] += siz[v], chkmax(w[u], siz[v]);
		}
		chkmax(w[u], sqn - siz[u]);
		if (w[u] <= sqn / 2) cen[!!cen[0]] = u;
	}
	const ull salt = mt19937_64(time(0))();
	ull shift(ull x) {
		x ^= salt;
		x ^= x << 13;
		x ^= x >> 7;
		x ^= x << 17;
		x ^= salt;
		return x;
	}
	ull hash[N];
	ull getHash(int u, int fa) {
		if (typ[u]) {
			ull A = 0, B = 0;
			vector <ull> h;
			if (fa) {
				auto it = find(e[u].begin(), e[u].end(), fa);
				if (it != e[u].end()) rotate(e[u].begin(), it, e[u].end());
			}
			for (int v : e[u]) if (v != fa) h.emplace_back(shift(getHash(v, u)));
			for (int i = 0; i < (int)h.size(); ++i) A = shift(A ^ h[i]);
			for (int i = h.size() - 1; ~i; --i) B = shift(B ^ h[i]);
			return hash[u] = A ^ B;
		}
		ull val = 1;
		for (int v : e[u]) 
			if (v != fa) val += shift(getHash(v, u));
		return hash[u] = val;
	}

	bool check(const vector<ull> &s) {
		int len = s.size(), n, mx = 0, p = 0;
		if (len <= 2) return 0;
		vector<ull> t;
		t.emplace_back(~0ull); t.emplace_back(~1ull);
		for (int i = 0; i < 2 * len - 1; ++ i) 
			t.emplace_back(s[i % len]), t.emplace_back(~1ull); 
		t.emplace_back(~2ull);
		n = t.size();
		vector<int> r(n, 0);
		for (int i = 1; i < n - 1; ++i) {
			r[i] = i < mx? min(mx - i, r[2 * p - i]): 1;
			for (; t[i - r[i]] == t[i + r[i]]; ++r[i]);
			if (i + r[i] > mx) mx = i + r[i], p = i;
			if (r[i] > len) return 1;
		}
		return 0;
	}

	int nf[N];
	void dfs (int u, int fa) {
		vector<ull> tmp;
		for (int v : e[u]) {
			if (v == fa) continue;
			tmp.emplace_back(hash[v]);
			dfs(v, u);
		}
		int len = tmp.size();
		if (!typ[u]) {
			sort(tmp.begin(), tmp.end()); tmp.emplace_back(~0ull);
			for (int i = 1, cnt = 1; i <= len; ++i, ++cnt)
				if (tmp[i] != tmp[i-1]) nf[cnt]++, cnt = 0;
			return;
		} 
		if (u == rt) {
			static int fail[N];
			for (int i = 0, j = *fail = -1; i < len; fail[++i] = ++j)
				for (; ~j && tmp[j] != tmp[i]; j = fail[j]);
			int cyc = len - fail[len];
			if (len % cyc == 0) ++nf[len / cyc], --nf[len / cyc - 1];
			if (check(tmp)) ++nf[2];
		} else {
			bool flag = 1;
			for (int i = 0; i < len / 2 && flag; ++i) 
				flag &= tmp[i] == tmp[len - i - 1];
			nf[2] += flag;
		}
	}

	int main () {
		seive(N - 5);
		sqn = n = read(), m = read();
		for (int i = 1; i <= m; ++i) {
			int len = read();
			for (int j = 1, u, v; j <= len; ++j, v = u) {
				u = read();
				if (j > 1) ce[u].emplace_back(v), ce[v].emplace_back(u);
			}
		}
		Tarjan(1); getCen(1, 0);
		rt = cen[0];
		if (cen[1]) {
			if (!(typ[cen[0]] | typ[cen[1]])) {
				typ[rt = ++sqn] = 1;
				e[cen[0]].erase(remove(e[cen[0]].begin(), e[cen[0]].end(), cen[1]), e[cen[0]].end()); 
				e[cen[1]].erase(remove(e[cen[1]].begin(), e[cen[1]].end(), cen[0]), e[cen[1]].end());
				e[rt].emplace_back(cen[0]); e[cen[0]].emplace_back(rt);
				e[rt].emplace_back(cen[1]); e[cen[1]].emplace_back(rt);
			} else rt = typ[cen[1]]? cen[0]: cen[1];
		}
		getHash(rt, 0); dfs(rt, 0);

		for (int i = sqn; i > 1; --i) {
			nf[i] += nf[i+1];
			if (!nf[i]) continue;
			for (int x = i; x != 1; )
				for (int j = vis[x]; x % pri[j] == 0; x /= pri[j], ppw[j] += nf[i]);
		}
		printf ("%d\n", int(pcnt - count(ppw + 1, ppw + 1 + pcnt, 0)));
		for (int i = 1; i <= pcnt; ++i) if (ppw[i]) printf ("%d %d\n", pri[i], ppw[i]);
		return 0;
	}
}

int main () {
	string str = "";
//	freopen((str + ".in").c_str(), "r", stdin);
//	freopen((str + ".out").c_str(), "w", stdout);
	Main::main();
	return 0;
}

```
