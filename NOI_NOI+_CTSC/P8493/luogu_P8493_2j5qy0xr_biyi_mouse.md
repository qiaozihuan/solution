#### [P8493 [IOI 2022] 数字电路](https://www.luogu.com.cn/problem/P8493)

一个很喵喵的套路。我们考虑为 $1$ 的方案数等于为 $1$ 的概率乘上总方案数。

于是做 DP，令 $f_u$ 表示 $u$ 为 $1$ 的概率，那么考虑当 $u$ 的儿子中有 $i$ 个 $1$ 时，阈值就只能设为 $[1, i]$。所以 $f_u = \sum_{i = 1}^{|\operatorname{son}(u)|}\frac{i}{|\operatorname{son}(u)|}g_{u, i}$，其中 $g_{u, i}$ 表示 $u$ 的儿子中有 $i$ 个 $1$ 的概率。

直接算 $g_{u, i}$ 显得不是那么可行，但你会发现 $\sum_{i = 1}^{|\operatorname{son}(u)|}i \times g_{u, i}$ 其实就是 $u$ 儿子中 $1$ 数量的期望 $E(u)$。

而 $E(u) = \sum_{v \in \operatorname{son}(u)}f_v$，所以就的得到了 $f_v$ 到 $f_u$ 的递推式：$f_u = \frac{1}{|\operatorname{son}(u)|}\sum_{v \in \operatorname{son}(u)} f_v$。

进一步分析，贡献的出发点一定是非阈值点，在题目给出的结构中即为叶子。所以对于 $f_0$ 来说，总的概率就是 $\sum_u\prod_{v \in \operatorname{path}(u, 0)}\frac{1}{|\operatorname{son}(v)|}$。

当然，这是概率。我们还要再乘总的方案数 $\prod_{u}|\operatorname{son}(u)|$，会发现这么乘完后答案就是 $\sum_{u}\prod_{v \notin \operatorname{path}(u, 0)}$。

于是你对于每个叶子预处理一下贡献，存到线段树上。接着维护一下区间翻转即可，每次将还为 $1$ 的叶子的贡献输出即可。

```cpp
const int N = 200010, Mod = 1000002022;
vector<int> g[N];
int n, m, s[N], f[N], d[N], a[N], p[N];
vector<int> pre, suf;

IL int add(int a, int b) { return (a + b) % Mod; }
IL int mul(int a, int b) { return  1ll * a * b % Mod; }
void add_edge(int a, int b) { g[a].push_back(b); }

void dfs1(int u) {
	if (!s[u]) { d[u] = 1; return; }
	d[u] = s[u];
	for (auto v : g[u]) {
		dfs1(v);
		d[u] = mul(d[u], d[v]); 
	}
}

void dfs2(int u, int res) {
	f[u] = res; 
    if (!s[u]) return;
    int sz = s[u];
	vector<int> pre(sz), suf(sz);
	pre[0] = d[g[u][0]], suf[sz - 1] = d[g[u][sz - 1]];
	for (int i = 1; i < sz; i ++) {
		int v = g[u][i];
		pre[i] = mul(pre[i - 1], d[v]);
	}
	for (int i = sz - 2; i >= 0; i --) {
		int v = g[u][i];
		suf[i] = mul(suf[i + 1], d[v]);
	}
	for (int i = 0; i < sz; i ++) {
		int t = res, v = g[u][i];
		if (i) t = mul(t, pre[i - 1]);
		if (i < sz - 1) t = mul(t, suf[i + 1]);
		dfs2(v, t);
	} 
}

struct Node { int l, r, s[2], rev; };
struct Segment_Tree {
	Node tr[N << 2];
	void pushup(int u) { 
		tr[u].s[0] = add(tr[u << 1].s[0], tr[u << 1 | 1].s[0]);
		tr[u].s[1] = add(tr[u << 1].s[1], tr[u << 1 | 1].s[1]);
	}
	void reverse(int u) {
		tr[u].rev ^= 1;
		swap(tr[u].s[0], tr[u].s[1]);
	} 
	void pushdown(int u) {
		if (tr[u].rev) {
			reverse(u << 1); reverse(u << 1 | 1); 
			tr[u].rev ^= 1;
		}
	}
	void build(int u, int l, int r) {
		tr[u] = {l, r, {0, 0}, 0};
		if (l == r) { tr[u].s[a[l - 1]] = f[l + n - 1]; return; }
		int mid = l + r >> 1;
		build(u << 1, l, mid); build(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
	void modify(int u, int l, int r) {
		if (l <= tr[u].l && tr[u].r <= r) {
			reverse(u); 
			return;
		}
		pushdown(u);
		int mid = tr[u].l + tr[u].r >> 1;
		if (l <= mid) modify(u << 1, l, r);
		if (r > mid) modify(u << 1 | 1, l, r); 
		pushup(u);
	}
	int query() { return tr[1].s[1]; }
} sgt;

void init(int N, int M, vector<int> P, vector<int> A) {
	n = N, m = M;
	for (int i = 1; i < n + m; i ++) add_edge(P[i], i);
	for (int i = 0; i < n + m; i ++) s[i] = g[i].size();
	for (int i = 0; i < m; i ++) a[i] = A[i];
	dfs1(0); dfs2(0, 1);
	sgt.build(1, 1, m);
}

int count_ways(int L, int R) {
	sgt.modify(1, L - n + 1, R - n + 1);
	return sgt.query();
}
```
