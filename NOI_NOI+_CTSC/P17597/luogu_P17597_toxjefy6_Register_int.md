显然链的情况就是标准差卷积，NTT 没跑了。考虑树怎么做。

卷积是和深度有关的，于是可以考虑长剖。对于每条长链，我们记录子树内对应层的所有数之和，跑一遍 NTT。此时除了长链链顶，每个点都会多算相邻长链内的部分。

不难发现，对于一个点，其会对链顶祖先所在长链的对应位置多贡献一次，将这个减掉即可。总时间复杂度 $\mathcal{O}(n\log n)$。

:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 5e5 + 10;
const int mod = 998244353, rt = 3;

inline void cadd(int &x, int y) { x += y, x < mod || (x -= mod); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += mod); }

inline 
int qpow(int b, int p) {
	int res = 1;
	for (; p; p >>= 1, b = (ll)b * b % mod) if (p & 1) res = (ll)res * b % mod;
	return res;
}

inline int getlen(int n) { int len = 1; for (; len < n; len <<= 1); return len; }

int Turt[1 << 21];

inline 
void init_rt(int l, int *urt) {
	urt[l >> 1] = 1; int x = qpow(rt, (mod - 1) / l);
	for (int i = (l >> 1) + 1; i < l; i++) urt[i] = (ll)urt[i - 1] * x % mod;
	for (int i = (l >> 1) - 1; i > 0; i--) urt[i] = urt[i << 1];
} 

inline 
void dft(vector<int> &f, int l, int *urt) {
	for (int i = l >> 1; i; i >>= 1) {
		for (int j = 0; j < l; j += i << 1) {
			for (int k = j; k < j + i; k++) {
				int x = f[i + k];
				f[i + k] = (ll)(f[k] - x + mod) * urt[i + k - j] % mod;
				f[k] += x, f[k] < mod || (f[k] -= mod);
			}
		}
	}
}

inline 
void idft(vector<int> &f, int l, int *urt) {
	for (int i = 1; i < l; i <<= 1) {
		for (int j = 0; j < l; j += i << 1) {
			for (int k = j; k < j + i; k++) {
				int x = (ll)f[i + k] * urt[i + k - j] % mod;
				f[i + k] = f[k] - x, f[i + k] < 0 && (f[i + k] += mod);
				f[k] += x, f[k] < mod || (f[k] -= mod);
			}
		}
	}
	int x = mod - mod / l;
	for(int i = 0; i < l; i++) f[i] = (ll)f[i] * x % mod;
	reverse(f.begin() + 1, f.end());
}

vector<int> g[MAXN], f[21]; int d[MAXN], md[MAXN], son[MAXN];

void init(int u, int fa = 0) {
	d[u] = d[fa] + 1, md[u] = d[u];
	for (int v : g[u]) {
		if (v == fa) continue; init(v, u);
		if (md[v] > md[u]) md[u] = md[v], son[u] = v;
	}
}

int n, a[MAXN], w[MAXN], ans[MAXN]; vector<int> sa[MAXN];

inline 
void solve(int u) {
	if (sa[u].size() <= 1) return ; int tmp = sa[u].size();
	int len = getlen(sa[u].size() << 1); auto &_f = f[__lg(len)];
	sa[u].resize(len), dft(sa[u], len, Turt + len - 1);
	for (int i = 0; i < len; i++) sa[u][i] = (ll)sa[u][i] * _f[i] % mod;
	idft(sa[u], len, Turt + len - 1), sa[u].resize(tmp);
	for (int j = tmp - 1, v = u; ~j; j--) cadd(ans[v], sa[u][j]), v = son[v];
}

void dfs(int u, int fa = 0) {
	if (son[u]) dfs(son[u], u), sa[u].swap(sa[son[u]]);
	sa[u].emplace_back(a[u]);
	for (int v : g[u]) {
		if (v == fa || v == son[u]) continue; dfs(v, u);
		int lu = sa[u].size(), lv = sa[v].size();
		for (int j = 1; j <= lv; j++) cadd(sa[u][lu - j - 1], sa[v][lv - j]);
		solve(v), vector<int>().swap(sa[v]);
	}
}

vector<int> rev[MAXN]; int p[MAXN];

void init_p(int u, int fa = 0) {
	for (int v : g[u]) {
		if (v == fa) continue;
		if (v == son[u]) p[v] = son[p[u]];
		else p[v] = son[u]; init_p(v, u);
		if (p[v]) rev[p[v]].emplace_back(v);
	}
}

void del(int u, int fa = 0) {
	for (int v : rev[u]) csub(ans[u], ans[v]);
	if (son[u]) del(son[u], u);
	for (int v : g[u]) if (v != fa && v != son[u]) del(v, u);
}

int main() {
	scanf("%d", &n);
	for (int i = 1, u, v; i < n; i++) {
		scanf("%d%d", &u, &v);
		g[u].emplace_back(v), g[v].emplace_back(u);
	}
	for (int i = 1; i <= n; i++) scanf("%d", &a[i]);
	for (int i = 1; i <= n; i++) scanf("%d", &w[i]);
	for (int i = 0; i <= __lg((n << 1) - 1) + 1; i++) init_rt(1 << i, Turt + (1 << i) - 1);
	for (int i = 2; i <= __lg((n << 1) - 1) + 1; i++) {
		f[i].resize(1 << i), f[i][0] = 0;
		for (int j = 1; j < 1 << i - 1 && j <= n; j++) f[i][j] = w[j];
		dft(f[i], 1 << i, Turt + (1 << i) - 1);
	}
	init(1), dfs(1), solve(1), init_p(1), del(1);
	for (int i = 1; i <= n; i++) printf("%d ", ans[i]); 
}
```
:::
