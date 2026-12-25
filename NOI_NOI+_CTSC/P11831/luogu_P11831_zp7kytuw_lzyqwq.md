> 我常常追忆过去。
---

给定一个 $n$ 个点 $m$ 条边的有向图 $G$，结点由 $1$ 至 $n$ 编号。第 $i$ ($1 \leq i \leq m$) 条边从 $u_i$ 指向 $v_i$，保证 $u_i < v_i$。节点 $j$ ($1 \leq j \leq n$) 有两个权值 $a_j, b_j$，保证 $[a_1, \ldots, a_n]$ 与 $[b_1, \ldots, b_n]$ 均是 $1 \sim n$ 的排列。

你需要进行 $q$ 次操作。操作有以下三种:
- $1\ x\ y$：交换 $a_x$ 和 $a_y$；
- $2\ x\ y$：交换 $b_x$ 和 $b_y$；
- $3\ x\ l\ r$：你需要输出满足以下两个条件的点 $y$ 中 $b_y$ 的最大值，若不存在满足条件的点则输出 $0$：
  1. $l \leq a_y \leq r$。
  2. 图 $G$ 中存在一条 $x$ 到 $y$ 的有向路径，即存在整数 $k \geq 1$ 与 $k$ 个结点 $p_1, p_2, \ldots, p_k$，满足 $p_1 = x$，$p_k = y$，且对于所有 $1 \leq i < k$，图 $G$ 中存在从 $p_i$ 指向 $p_{i+1}$ 的有向边。特别地，图 $G$ 中总是存在一条 $x$ 到 $x$ 的有向路径。
---

袁神太强大。

首先需要知道 DAG 任意两点可达性。记 $f_i$ 为 $i$ 能到达的点集。用记搜 + bitset 维护一下。时空复杂度 $\mathcal{O}\left(\dfrac{nm}{w}\right)$。

考虑静态问题，查询相当于给定两个集合 $f_x$ 和 $A=\{i\,|\,a_i\in[l,r]\}$，求 $\max\limits_{i\in A\cap f_x }b_i$。

集合性质比区间差，考虑根号算法。以 $B=\mathcal{O}(\sqrt n)$ 为块长分块。第 $i$ 个块表示区间 $[iB,(i+1)B)$。考虑先把 $A$ 弄出来再和 $f_x$ 取交。

记 $\text{fa}_i=\{j\,|\,a_j\in[iB,n]\}$，即某块左端点开始的后缀的值域内的点的集合。则整块内的点集可以用两个后缀差分（异或）出来，散块内的点可以暴力插入。

这样就得到了限制集合 $C=A\cap f_x$。接下来考虑求出答案位于哪个块，再暴力检查块内元素。我们要找到最大的 $p$，使得 $\{i\,|\,b_i\in[pB,n]\}\cap C\ne \varnothing$。因此需要类似地维护 $\text{fb}_i$。

称集合的每 $w$ 个元素存在情况构成的二进制数为一个 word。考虑依次枚举 $\mathcal{O}\left(\dfrac{n}{w}\right)$ 个 word，维护出 $C$ 的前 $i$ 个 word 对应的最大的 $p$。当 $i$ 右移时，我们要检查 $p+1$ 是否合法。由于前 $i$ 个 word 最多交到 $\text{fb}_p$。因此和 $\text{fb}_{p+1}$ 产生的交集一定位于 $i+1$ 这个 word 中。那么判断两个集合的这一个 word 是否有交即可。由于要查询 word 因此手写 bitset。

$i$ 移动 $\mathcal{O}\left(\dfrac{n}{w}\right)$ 次，$p$ 移动 $\mathcal{O}(\sqrt n)$ 次。因此时间复杂度为 $\mathcal{O}\left(\dfrac{nm}{w}+(n+q)\sqrt n\right)$。

至于修改，发现只需要修改 $\mathcal{O}(\sqrt n)$ 个 $\text{fa,fb}$。暴力修改即可。过程中需要记录一下每个排列的逆。

时间复杂度为 $\mathcal{O}\left(\dfrac{nm}{w}+(n+q)\sqrt n\right)$。空间复杂度 $\mathcal{O}\left(\dfrac{nm}{w}\right)$。**可以强制在线。**

至于优化空间，好像可以考虑操作分块，但是我还没想好怎么做，因为发现 bitset 仍然需要维护 $n$ 位。这个再问问袁神。

代码很好写。


```cpp
#include <bits/stdc++.h>
using namespace std; typedef unsigned long long ull; const int N = 100005, M = 500;
int c, T, n, m, q, a[N], b[N], B, bl[N], br[N], be[N], w, ida[N], idb[N];
bool vis[N]; vector<int> g[N];
struct DS {
	vector<ull> a; void I() { a = vector<ull>(w + 1); }
	void ins(int x) { a[x >> 6] |= 1ull << (x & 63); }
	void del(int x) { a[x >> 6] ^= 1ull << (x & 63); }
	bool q(int x) { return a[x >> 6] >> (x & 63) & 1; }
	void operator&=(const DS &o) { for (int i = 0; i <= w; ++i) a[i] &= o.a[i]; }
	void operator|=(const DS &o) { for (int i = 0; i <= w; ++i) a[i] |= o.a[i]; }
	void operator^=(const DS &o) { for (int i = 0; i <= w; ++i) a[i] ^= o.a[i]; }
} f[N], fa[M], fb[M];
void dfs(int u) {
	for (int v : g[u]) { if (!vis[v]) vis[v] = 1, dfs(v); f[u] |= f[v]; }
}
void insa(int x) { for (int i = 0; i <= be[a[x]]; ++i) fa[i].ins(x); }
void dela(int x) { for (int i = 0; i <= be[a[x]]; ++i) fa[i].del(x); }
void insb(int x) { for (int i = 0; i <= be[b[x]]; ++i) fb[i].ins(x); }
void delb(int x) { for (int i = 0; i <= be[b[x]]; ++i) fb[i].del(x); }
void getF(int l, int r, DS &F) {
	if (be[l] == be[r]) {
		for (int i = l; i <= r; ++i) F.ins(ida[i]); return;
	}
	F = fa[be[l] + 1]; F ^= fa[be[r]]; getF(l, br[be[l]], F); getF(bl[be[r]], r, F);
}
void work() {
	memset(vis, 0, sizeof vis); for (int i = 1; i <= n; ++i) g[i].clear();
	scanf("%d%d%d", &n, &m, &q); w = n >> 6; B = sqrt(n);
	for (int i = 1; i <= n; ++i) f[i].I(), f[i].ins(i), be[i] = i / B;
	for (int i = 0; i <= be[n]; ++i)
		bl[i] = i * B, br[i] = min(n, i * B + B - 1), fa[i].I(), fb[i].I();
	for (int i = 1, u, v; i <= m; ++i) scanf("%d%d", &u, &v), g[u].emplace_back(v);
	for (int i = 1; i <= n; ++i) {
		if (!vis[i]) dfs(i); scanf("%d", &a[i]); insa(i); ida[a[i]] = i;
	}
	for (int i = 1; i <= n; ++i) scanf("%d", &b[i]), insb(i), idb[b[i]] = i;
	for (int  o, x, y, k, p, ans; q--;) {
		scanf("%d%d%d", &o, &x, &y);
		if (o == 1)
			dela(x), dela(y), swap(ida[a[x]], ida[a[y]]),
			swap(a[x], a[y]), insa(x), insa(y);
		else if (o & 1) {
			scanf("%d", &k); DS F; F.I(); getF(y, k, F); F &= f[x]; p = ans = 0;
			for (int i = 0; i <= w; ++i)
				while (p <= be[n] && (F.a[i] & fb[p].a[i])) ++p;
			if (p--)
				for (int i = br[p]; i >= bl[p]; --i)
					if (F.q(idb[i])) { ans = i; break; }
			printf("%d\n", ans);
		} else
			delb(x), delb(y), swap(idb[b[x]], idb[b[y]]),
			swap(b[x], b[y]), insb(x), insb(y);
	}
}
int main() { scanf("%d%d", &c, &T); while (T--) work(); return 0; }
```

> 我该在哪里停留？我问我自己。
