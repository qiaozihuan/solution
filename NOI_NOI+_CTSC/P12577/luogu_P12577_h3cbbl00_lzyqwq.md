> - 给出 $n$ 个点的树。边有边权。每个点有两个属性 $a_i,t_i$。
> - $q$ 次询问，每次给出 $u,v,b,T$，记 $p_1=u,\dots,p_k=v$ 为 $u$ 到 $v$ 的路径，你需要找到最小的 $i$，使得 $a_{p_i}\ne b$ 且 $T+\text{dis}(u,p_i)\ge t_i$。输出这个 $p_i$ 或报告不存在。
> - $n,q\le 10^5$。

你谷首杀。建议评紫。认为 $n,q$ 同阶。

以 $1$ 为根。首先考虑把 $\text{dis}(u,p_i)$ 的形式转化一下。记 $\text{anc}=\text{LCA}(u,v)$。将 $u\rightsquigarrow v$ 的路径拆分成 $u\rightsquigarrow \text{anc}$ 和 $\text{anc}\rightsquigarrow v$ 两部分。$\text{anc}$ 放在哪里都无所谓。记 $D_u$ 为 $u$ 到根路径的**边权和**。那么对于 $u\rightsquigarrow \text{anc}$ 上的 $p_i$ 而言 $\text{dis}(u,p_i)=D_u-D_{p_i}$，对于 $\text{anc}\rightsquigarrow v$ 上的 $p_i$ 而言 $\text{dis}(u,p_i)=D_u+D_{p_i}-2D_\text{anc}$。

以 $u\rightsquigarrow \text{anc}$ 为例。我们要找最靠前的点 $x$，使得 $a_x\ne b$ 且 $T+D_u\ge D_x+t_x$。重链剖分，按顺序考虑每一条重链（类似值域分块），先判断答案是否在重链内。判定某条重链上是否存在合法 $x$ 可以考虑求出合法点的个数，方法是，求出链上 $T+D_u\ge D_x+t_x$ 的点数，减去 $a_x=b$ 且 $T+D_u\ge D_x+t_x$ 的点数。形式是二维数点，考虑对全局和每种颜色开一个数据结构维护。

如果个数为 $0$，那么答案不在这条重链上，直接跳过，否则答案在重链上，考虑在其 dfn 区间上二分出答案的 dfn 序，判定方法一致，用区间内的个数减去区间内 $a_x=b$ 的个数即可。二分答案的时候要注意这条重链的方向是从 dfn 大的点走向 dfn 小的点还是相反。

$\text{anc}\rightsquigarrow v$ 的情况是同理的，形式也是二维数点。如果要在线则用主席树维护，时间复杂度 $\mathcal{O}\left(n\log^2n\right)$，空间复杂度 $\mathcal{O}(n\log n)$。但是我们有线性空间的做法。

考虑将询问离线，两部分分别考虑。同样以 $u\rightsquigarrow \text{anc}$ 为例。我们按照询问将 $T+D_u$ 排序，将点按 $t_x+D_x$ 排序。对全局和每种颜色用平衡树维护，按顺序扫询问，每个询问的时候新加入 $t_x+D_x\le T+D_u$ 的点，时间复杂度 $\mathcal{O}(n\log n)$。然后在这个基础上做询问即可。当然，考虑 $\text{anc}\rightsquigarrow v$ 的时候，如果这个询问已经在 $u\rightsquigarrow \text{anc}$ 的部分找到了答案就不需要再查询了。

当然我写的 `pb_ds` 平衡树常数比较大，最大点要 900ms。考虑一些常数较小的数据结构，但是我们不希望动态开点。事实上，由于每种颜色的点数之和是 $n$，我们可以对于每种颜色将点按 dfn 顺序排好，形成 $\mathcal{O}(n)$ 个长度总和为 $n$ 的序列。每个序列建立树状数组维护区间和。那么只需要将修改的位置和查询的区间映射到有序序列的下标和下标区间即可。容易二分实现。这样之后最大点来到 500ms。

总结一下，时间复杂度 $\mathcal{O}\left(n\log^2 n\right)$，空间复杂度 $\mathcal{O}(n)$。如果用诸如全局平衡二叉树或多叉线段树的更高级的数据结构可能可以做到更好的时间复杂度，但是没必要。我不知道另一个老哥重链剖分后写的什么做法，用的线段树还比我 BIT 快。可能我人傻常数大。

实现的时候需要注意重链的顺序，如果你是向上跳链并且每次往容器末尾插入一条新的重链的写法，对于 $u\rightsquigarrow \text{anc}$ 的链，容器中的顺序就是路径上的顺序；对于另一种情况，容器中的顺序是 $v\rightsquigarrow \text{anc}$ 的顺序，将其翻转才是 $\text{anc}\rightsquigarrow v$ 的顺序。同时还要考虑两个点跳到同一条重链上之后，她们之间的那一段重链归到哪部分考虑。如果你没有注意这些细节，可能会和我一样获得和陈亮舟 NOI2020 排名一样高的分数。

代码不是很难写。

```cpp
#include <bits/stdc++.h>
#define eb emplace_back
using namespace std; const int N = 100005;
int n, q, d[N], D[N], df[N], s[N], h[N], t[N], f[N], id[N], ans[N];
struct QR {
	int u, v, i, c, x, o;
	bool operator<(const QR &y) const { return x < y.x; }
} q1[N], q2[N];
struct ND { int x, u, t; } a[N]; vector<pair<int, int>> g[N], vc;
struct BIT {
	vector<int> a; int n;
	void U(int x, int v) { for (; x <= n; x += x & -x) a[x] += v; }
	int Q(int x) { int r = 0; for (; x; x -= x & -x) r += a[x]; return r; }
};
struct DS {
	vector<int> a; BIT t;
	void I() { t.a = vector<int>(a.size()); t.n = a.size() - 1; }
	void U(int x) { t.U(lower_bound(a.begin(), a.end(), x) - a.begin(), 1); }
	int Q(int l, int r) {
		return t.Q(upper_bound(a.begin(), a.end(), r) - a.begin() - 1) -
		       t.Q(lower_bound(a.begin(), a.end(), l) - a.begin() - 1);
	}
} ds[N];
void d1(int u) {
	s[u] = 1;
	for (auto [v, w] : g[u])
		if (v != f[u]) {
			d[v] = d[u] + 1; D[v] = D[u] + w; f[v] = u; d1(v);
			s[u] += s[v]; if (s[v] > s[h[u]]) h[u] = v;
		}
}
void d2(int u, int p) {
	df[u] = ++df[0]; id[df[0]] = u; t[u] = p; if (h[u]) d2(h[u], p);
	for (auto [v, w] : g[u]) if (v != h[u] && v != f[u]) d2(v, v);
}
int lca(int u, int v) {
	for (; t[u] != t[v]; u = f[t[u]]) if (d[t[u]] < d[t[v]]) swap(u, v);
	return d[u] > d[v] ? v : u;
}
int Q(int u, int v, int c, int o) {
	vc.clear();
	if (o) {
		while (t[u] != t[v])
			if (d[t[u]] > d[t[v]]) vc.eb(df[t[u]], df[u]), u = f[t[u]];
			else v = f[t[v]];
		if (d[u] > d[v]) vc.eb(df[v], df[u]);
		for (auto [l, r] : vc) {
			if (ds[0].Q(l, r) == ds[c].Q(l, r)) continue;
			int ql = l, qr = r, m, k;
			while (ql <= qr) {
				m = ql + qr >> 1;
				if (ds[0].Q(m, r) > ds[c].Q(m, r)) k = m, ql = m + 1;
				else qr = m - 1;
			}
			return id[k];
		}
	} else {
		while (t[u] != t[v])
			if (d[t[v]] > d[t[u]]) vc.eb(df[t[v]], df[v]), v = f[t[v]];
			else u = f[t[u]];
		if (d[u] <= d[v]) vc.eb(df[u], df[v]); reverse(vc.begin(), vc.end());
		for (auto [l, r] : vc) {
			if (ds[0].Q(l, r) == ds[c].Q(l, r)) continue;
			int ql = l, qr = r, m, k;
			while (ql <= qr) {
				m = ql + qr >> 1;
				if (ds[0].Q(l, m) > ds[c].Q(l, m)) k = m, qr = m - 1;
				else ql = m + 1;
			}
			return id[k];
		}
	}
	return -1;
}
int main() {
	scanf("%d", &n);
	for (int i = 2, p, d; i <= n; ++i)
		scanf("%d%d", &p, &d), g[p].eb(i, d), g[i].eb(p, d);
	for (int i = 1; i <= n; ++i) scanf("%d", &a[i].x), a[i].u = i;
	for (int i = 1; i <= n; ++i) scanf("%d", &a[i].t); d1(1); d2(1, 1);
	scanf("%d", &q); for (int i = 0; i <= n; ++i) ds[i].a.eb(0);
	for (int i = 1, u, v, c, T, x; i <= q; ++i)
		scanf("%d%d%d%d", &u, &v, &c, &T), x = lca(u, v),
		q1[i] = {u, v, i, c, T + D[u]}, ans[i] = -1,
		q2[i] = {u, v, i, c, T + D[u] - (D[x] << 1)};
	for (int i = 1; i <= n; ++i) ds[a[id[i]].x].a.eb(i), ds[0].a.eb(i);
	for (int i = 0; i <= n; ++i) ds[i].I();
	stable_sort(q1 + 1, q1 + q + 1); stable_sort(q2 + 1, q2 + q + 1);
	stable_sort(a + 1, a + n + 1, [&](ND i, ND j) {
		return i.t + D[i.u] < j.t + D[j.u];
	});
	for (int i = 1, j = 1; i <= q; ++i) {
		for (; j <= n && a[j].t + D[a[j].u] <= q1[i].x; ++j)
			ds[0].U(df[a[j].u]), ds[a[j].x].U(df[a[j].u]);
		ans[q1[i].i] = Q(q1[i].u, q1[i].v, q1[i].c, 1);
	}
	stable_sort(a + 1, a + n + 1, [&](ND i, ND j) {
		return i.t - D[i.u] < j.t - D[j.u];
	});
	for (int i = 0; i <= n; ++i) ds[i].I();
	for (int i = 1, j = 1; i <= q; ++i) {
		if (ans[q2[i].i] != -1) continue;
		for (; j <= n && a[j].t - D[a[j].u] <= q2[i].x; ++j)
			ds[0].U(df[a[j].u]), ds[a[j].x].U(df[a[j].u]);
		ans[q2[i].i] = Q(q2[i].u, q2[i].v, q2[i].c, 0);
	}
	for (int i = 1; i <= q; ++i) printf("%d\n", ans[i]); return 0;
}
```
