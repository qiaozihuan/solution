已完成今日支配对扫描线历史信息维护大学习。同理，这篇题解会手把手教你做这道题。

::::info[题意]

给出 $n$ 个点的树和 $1\sim n$ 的排列 $a_1,\dots,a_n$，$m$ 次询问一个区间 $l,r$，求有多少 $l\le L\le R\le r$ 满足不存在 $x,y$，使得 $L\le a_x,a_y\le R$ 且 $a_{\text{LCA}(x,y)}\not \in[L,R]$。

$n,m\le 2\times 10^5$。

::::

正难则反，一个区间 $[L,R]$ 不合法当且仅当存在 $x,y$ 使得 $L\le a_x,a_y\le R$ 且 $a_{\text{LCA}(x,y)}\not \in[L,R]$。那么对于每一对 $(x,y)$，考虑它会使得哪些区间不合法。

显然，当 $x,y,z=\text{LCA}(x,y)$ 中存在两个数相等时，其不会使得任何区间不合法。因此接下来认为 $x,y,z$ 两两不同。先不妨 $a_x<a_y$。接下来有三种情况：

- $a_x<a_y<a_z$，此时会使得 $L\le a_x$ 且 $a_y\le R<a_z$ 的 $[L,R]$ 不合法。
- $a_x<a_z<a_y$，此时不会使得任何 $[L,R]$ 不合法。
- $a_z<a_x<a_y$，此时会使得 $a_z<L\le a_x$ 且 $a_y\le R$ 的 $[L,R]$ 不合法。

同理还有 $a_x>a_y$ 的三种情况。

可以看到，若把区间 $[L,R]$ 看成平面上的点 $(L,R)$，则每个 $(x,y)$ ban 掉的区间构成一个矩形区域。问题变成若干次矩形加，查询 $y=x$ 及其上方的半平面与一个矩形的交内有多少个点的权值为 $0$。

问题是此时有 $\mathcal{O}\left(n^2\right)$ 个矩形，对于每个矩形执行矩形加操作的时间复杂度无法接受。不过我们只关心一个点是否被加而非其被加了多少次，因此直觉告诉我们一些矩形是没用的，考虑删去这些矩形来减少矩形加的次数。**若一个矩形满足不存在另一个矩形包含它，则这个矩形一定会被保留。**

**形式化地，记所有矩形构成的集合为 $U$，满足不被包含的矩形构成的集合为 $W$，我们要找到一个 $U$ 的极小的子集 $T$，使得 $W\sube T$。**

对于一个 $z$，考虑来自其不同子树内部的两个点 $x,y$，钦定 $x$ 所在子树更靠前。记 $S$ 为 $y$ 之前的子树内的点 $x$ 的 $a_x$ 构成的集合。则有两点观察：

- 若 $(x,y)$ 能带来矩形，记 $a_u$ 为 $a_y$ 在 $S$ 中的前驱，$a_v$ 为后继，则**一定有 $(u,y)$ 能带来矩形或 $(v,y)$ 能带来矩形**。
- **仅当 $a_x$ 为 $a_y$ 在 $S$ 的前驱或后继时，$(x,y)$ 带来的矩形才可能在 $W$ 中。**

对于第一点，以 $a_x<a_y$ 为例，考虑 $(x,y)$ 能带来矩形，一定满足第一或第三个条件。可以发现当 $x$ 换成 $u$ 后，第一个条件不受影响，第三个条件更容易满足。

至于第二点，以前驱为例，此时有 $a_x<a_u<a_y$。由于 $(x,y)$ 能带来矩形，所以有两种情况：

- $a_x<a_y<a_z$，此时 $(x,y)$ 带来的矩形为 $M=\{(L,R)\,|\,L\le a_x\land a_y\le R<a_z\}$，$(u,y)$ 带来的矩形为 $N=\{(L,R)\, | \,L\le a_u\land a_y\le R<a_z\}$。由于 $a_u>a_x$，所以 $N$ 的限制更松，此时有 $M\sube N$，所以 $M\not\in W$。
- $a_z<a_x<a_y$，可以同理分析。

后继的情况也是类似的。

这两点观察告诉我们两个信息：

- 要判断 $y$ 能否和一个 $x$ 带来矩形，只要判断其能否和 $u$ 或 $v$ 带来成矩形。
- 若 $y$ 能和某个 $x$ 带来矩形，则其一定会被 $(u,y)$ 或 $(v,y)$ 构成的矩形包含。

经过分析之后，我们尝试仅在 $T$ 中保留 $(u,y)$ 以及 $(v,y)$ 构成的矩形。这样一来，任意一个不被包含的矩形一定满足上述前驱后继关系，从而被保留到 $T$ 中，使得 $W\sube T$。接下来的问题是，找到一个合适的遍历子树的序，使得 $T$ 中的元素个数可以接受。

可以考虑启发式合并，每个点被根链上轻边连接的父结点遍历，总共 $\mathcal{O}(\log n)$ 次，每次带来 $\mathcal{O}(1)$ 个矩形。因此一共会带来 $\mathcal{O}(n\log n)$ 个矩形。用 `set` 维护 $S$，这样这一步的时间复杂度为 $\mathcal{O}\left(n\log^2 n\right)$。

接下来问题变成 $\mathcal{O}(n\log n)$ 次矩形加，查询 $y=x$ 及其上方的半平面与一个矩形的交内有多少个点的权值为 $0$。注意到所有点的权值非负，因此只需要知道最小值以及最小值个数即可。记 $(x,y)$ 的权值为 $f_{x,y}$。

考虑我们在一般情况下是怎么维护区间最小值及其个数的，定义一种二元组运算 $\oplus$，其规则如下：

$$(a,b)\oplus(c,d)=(\min\{a,c\},[a=\min\{a,c\}]\times b+[c=\min\{a,c\}]\times d)$$

容易证明 $\oplus$ 有交换律和结合律。且对于任意 $(a,b)$，有 $(a,b)\oplus (+\infty,*)=(a,b)$。其中 $*$ 代表任意数。

考虑按右端点扫描线，记当前扫到 $k$，维护 $s_l$ 表示 $(l,k),\dots,(k,k)$ 中最小值及个数构成的二元组（当 $l>k$ 时，则认为 $s_l=(+\infty,*)$），$t_i$ 为二元组 $(f_{i,k},1)$。将矩形加按列差分，则变成在 $L$ 和 $R+1$ 处的区间加。当 $k\rightarrow k+1$ 时，要进行若干次区间 $t_i\leftarrow (t_{i,1}+v,t_{i,2})$。所有区间加做完之后，要对 $[1,k]$ 进行一次 $s_i\leftarrow s_i\oplus t_i$。对于一个询问，就是求 $\bigoplus\limits_{i=l}^rs_i$。

先不考虑第二维，即维护这样的操作：

- 区间 $t_{i,1}\leftarrow t_{i,1}+v$。
- 区间 $s_{i,1}\leftarrow \min\{s_{i,1},t_{i,1}\}$。
- 求 $\min\limits_{i=l}^rs_{i,1}$。

可以考虑对于每个位置维护一个矩阵 $g_i=\begin{bmatrix}t_{i,1}&s_{i,1}\end{bmatrix}$。

那么第一个操作就是对一个区间执行：

$$\begin{bmatrix}t_{i,1}&s_{i,1}\end{bmatrix}\leftarrow \begin{bmatrix}t_{i,1}&s_{i,1}\end{bmatrix}\times \begin{bmatrix}v&+\infty\\+\infty&0\end{bmatrix}$$

其中行向量 $\boldsymbol{a}$ 与列向量 $\boldsymbol{b}$ 的点乘 $\boldsymbol{a}\cdot\boldsymbol{b}$ 定义为 $\min\limits_k(\boldsymbol{a}_k+\boldsymbol{b}_k)$。

类似地，可以得出第二个操作就是对一个区间执行：

$$\begin{bmatrix}t_{i,1}&s_{i,1}\end{bmatrix}\leftarrow \begin{bmatrix}t_{i,1}&s_{i,1}\end{bmatrix}\times \begin{bmatrix}0&0\\+\infty&0\end{bmatrix}$$

查询就是求 $\sum\limits_{i=l}^rg_i$。其中矩阵加法定义为对应位置元素取 $\min$。然后由于 $\min$ 运算有交换律和结合律，$+$ 对 $\min$ 有分配律，因此这个广义矩阵乘法是有分配律和结合律的，线段树打标记维护就可以了。

在本题里我们如法炮制，既然要维护二元组信息，**不妨令矩阵里的元素为二元组**。考虑构造两个运算分别与 $\min$ 和 $+$ 对应。显然前文中的 $\oplus$ 已经与 $\min$ 对应了，考虑构造一个与 $+$ 对应的运算 $\otimes$，其应当满足：$(a,b)\oplus (c,d)=(a+c,b\circ d)$。其中 $\circ$ 是一种目前未知的运算，需要根据后文的分析去构造。

同样考虑编一个矩阵乘法出来，要求其满足分配律和结合律。根据上文，尝试构造：

$$\boldsymbol{a}\cdot\boldsymbol{b}=\bigoplus\limits_k(\boldsymbol{a}_k\otimes\boldsymbol{b}_k)$$

仅考虑方阵的情况，因为剩余的情况可以补全成方阵运算完后再删去补上的部分。记矩阵的大小为 $w$，考虑三个矩阵 $A,B,C$，则有：

$$\begin{aligned}[(A\times B)\times C]_{i,j}&=\bigoplus\limits_{k_1=1}^w[(A\times B)_{i,k_1}\otimes C_{k_1,j}]\\&=\bigoplus\limits_{k_1=1}^w\left[\left(\bigoplus\limits_{k_2=1}^w(A_{i,k_2}\otimes B_{k_2,k_1})\right)\otimes C_{k_1,j}\right]\end{aligned}$$

和：

$$\begin{aligned}[A\times (B\times C)]_{i,j}&=\bigoplus\limits_{k_1=1}^w[A_{i,k_1}\otimes ( B\times C)_{k_1,j}]\\&=\bigoplus\limits_{k_1=1}^w\left[A_{i,k_1}\otimes \left(\bigoplus\limits_{k_2=1}^w(B_{k_1,k_2}\otimes C_{k_2,j})\right)\right]\end{aligned}$$

我们发现，如果 $\otimes$ 对 $\oplus$ 有分配律，则可以进行进一步化简：

$$[(A\times B)\times C]_{i,j}=\bigoplus\limits_{k_1=1}^w\bigoplus\limits_{k_2=1}^w(A_{i,k_2}\otimes B_{k_2,k_1}\otimes C_{k_1,j})$$

和：

$$[A\times (B\times C)]_{i,j}=\bigoplus\limits_{k_1=1}^w\bigoplus\limits_{k_2=1}^w(A_{i,k_1}\otimes B_{k_1,k_2}\otimes C_{k_2,j})$$

此时这两个式子仅仅是交换求 $\oplus$ 顺序，根据 $\oplus$ 的交换律和结合律，可以知道它们相等。

因此我们需要构造一个 $\circ$，使得 $\otimes$ 对 $\oplus$ 具有分配律。接下来讨论左分配律。一个比较自然的构造 $\circ$ 为 $+$，但是发现 $(a,b)\otimes((c,d)\oplus(e,f))$ 在 $c=e$ 时分配律不成立。冷静分析一下出了什么问题，可以发现此时拆开前第二维为 $b+d+f$，而拆开后第二维会变成 $b+d+b+f$。于是考虑从这个角度去调整我们的构造，此时相当于要求 $b\circ(d+f)=(b\circ d)+(b\circ f)$。那么就是要求一个运算对加法有分配律，那么构造 $\circ$ 为 $\times$ 即可。

右分配律也是同理。那么 $\otimes$ 也被我们构造出来了。此时也容易证明在这样的构造下矩阵乘法具有左、右分配律。**事实上，只需要满足 $\oplus$ 有交换律、结合律，$\otimes$ 对 $\oplus$ 有分配律，那么行列向量满足 $\boldsymbol{a}\cdot\boldsymbol{b}=\bigoplus\limits_k(\boldsymbol{a}_k\otimes\boldsymbol{b}_k)$ 的矩阵乘法就具有结合律和分配律**。证明方法类似。 

回到原问题，我们要支持以下的操作：

- 区间 $t_i\leftarrow t_i\otimes (v,1)$。
- 区间 $s_i\leftarrow s_i\oplus t_i$。
- 求区间 $\bigoplus\limits_{i=l}^rs_i$。

考虑构造 $g_i=\begin{bmatrix}s_i&t_i\\(+\infty,*)&(0,1)\end{bmatrix}$，那么第一个操作就是区间执行：

$$\begin{bmatrix}s_i&t_i\\(+\infty,*)&(0,1)\end{bmatrix}\leftarrow \begin{bmatrix}s_i&t_i\\(+\infty,*)&(0,1)\end{bmatrix}\times \begin{bmatrix}(v,1)&(+\infty,*)\\(+\infty,*)&(0,1)\end{bmatrix}$$

第二个操作就是区间执行：

$$\begin{bmatrix}s_i&t_i\\(+\infty,*)&(0,1)\end{bmatrix}\leftarrow \begin{bmatrix}s_i&t_i\\(+\infty,*)&(0,1)\end{bmatrix}\times \begin{bmatrix}(0,1)&(0,1)\\(+\infty,*)&(0,1)\end{bmatrix}$$

用带懒标记的线段树维护即可。

::::warning[注意]
矩阵乘法一般没有交换律。我们定义的所有操作都是对一个区间内的 $g_i$ **右乘**某个矩阵，因此一个结点当前维护的信息满足：**这个信息按照从自己到根的顺序依次右乘上根链上每个点的标记后，得到这个结点的真实信息**。因此要注意标记下传时运算的顺序，不要写成左乘。
::::

其实可以注意到所有 $g_i$ 以及操作中的矩阵第二行都是 $\begin{bmatrix}(+\infty,*)&(0,1)\end{bmatrix}$。手算一下可以发现对于任意两个这样的矩阵相乘，其得到的矩阵仍然满足这个性质，所以不需要三层循环实现这个矩阵乘法，只需要记录第一行的元素即可。

有人可能会有 $\otimes$ 运算第二维乘法是否会溢出的问题。事实上，在标记的矩阵中，除了 $(+\infty,*)$，涉及到的其它二元组均满足第二维为 $1$。当 $(u,1)$ 和 $(v,1)$ 或 $(+\infty,*)$ 进行 $\otimes$ 时第二维仍为 $1$；当 $(+\infty,*)$ 和 $(+\infty,*)$ 时进行 $\otimes$ 时，虽然可能溢出，但是溢出后的结果仍然是 $(+\infty,*)$，所以不会破坏矩阵乘法的结果。这样一来，合并标记的过程中不会溢出。那么任意时刻的标记都是对的，信息与标记合并就自然也是对的。

那么这题就做完了，认为 $n,m$ 同阶，时间复杂度 $\mathcal{O}\left(n\log^2 n\right)$，空间复杂度 $\mathcal{O}(n\log n)$。其实按照 Ynoi 的惯例这题 $n,m$ 应该不同阶的因为询问是 $\mathcal{O}(m\log n)$。

::::success[一份常数略大但自认为很帅的实现]
```cpp
#include <bits/stdc++.h>
#define eb emplace_back
using namespace std; typedef long long ll; const int N = 200005;
const ll I = 1e11; set<int> t; vector<pair<int, int>> q[N];
int n, m, a[N], s[N], h[N], d[N], c, e[N]; vector<int> g[N];
struct mdf { int l, r, v; }; vector<mdf> f[N]; ll ans[N];
struct info {
	ll a, c; info(ll b = I, ll d = 1) { a = b; c = d; }
	info operator*(const info &o) const { return info(a + o.a, c * o.c); }
	info operator+(const info &o) const {
		ll u = min(a, o.a), v = 0;
		if (a == u) v += c; if (o.a == u) v += o.c; return info(u, v);
	}
};
struct mat {
	info a, b; mat(info c = info(0, 1), info d = info()) { a = c; b = d; }
	mat operator*(const mat &o) const { return mat(a * o.a, a * o.b + b); }
	mat operator+(const mat &o) const { return mat(a + o.a, b + o.b); }
};
struct SEG {
	mat a[N << 2], t[N << 2];
	int ls(int x) { return x << 1; } int rs(int x) { return x << 1 | 1; }
	void B(int x, int l, int r) {
		a[x] = mat(info(0, r - l + 1)); if (l == r) return;
		int m = l + r >> 1; B(ls(x), l, m); B(rs(x), m + 1, r);
	}
	void C(int x, mat v) { a[x] = a[x] * v; t[x] = t[x] * v; }
	void D(int x) { C(ls(x), t[x]); C(rs(x), t[x]); t[x] = mat(); }
	void U(int x, int l, int r, int ql, int qr, mat v) {
		if (ql <= l && r <= qr) return C(x, v); int m = l + r >> 1; D(x);
		if (ql <= m) U(ls(x), l, m, ql, qr, v);
		if (qr > m) U(rs(x), m + 1, r, ql, qr, v); a[x] = a[ls(x)] + a[rs(x)];
	}
	mat Q(int x, int l, int r, int ql, int qr) {
		if (ql <= l && r <= qr) return a[x]; int m = l + r >> 1; D(x);
		if (qr <= m) return Q(ls(x), l, m, ql, qr);
		if (ql > m) return Q(rs(x), m + 1, r, ql, qr);
		return Q(ls(x), l, m, ql, qr) + Q(rs(x), m + 1, r, ql, qr);
	}
} T;
void ins(int l, int r, int L, int R) {
	f[L].eb(mdf{l, r, 1}); f[R + 1].eb(mdf{l, r, -1});
}
void add(int u, int k) {
	auto i = t.lower_bound(u);
	if (i != t.end()) {
		if (*i < k) ins(1, u, *i, k - 1); if (k < u) ins(k + 1, u, *i, n);
	}
	if (i != t.begin()) {
		--i; if (*i > k) ins(k + 1, *i, u, n); if (u < k) ins(1, *i, u, k - 1);
	}
}
void dfs(int u) {
	s[u] = 1; d[u] = ++c; e[c] = u;
	for (int v : g[u]) { dfs(v); s[u] += s[v]; if (s[v] > s[h[u]]) h[u] = v; }
}
void DFS(int u, bool o) {
	for (int v : g[u]) if (v != h[u]) DFS(v, 1); if (h[u]) DFS(h[u], 0);
	for (int v : g[u])
		if (v != h[u]) {
			for (int i = d[v]; i < d[v] + s[v]; ++i) add(a[e[i]], a[u]);
			for (int i = d[v]; i < d[v] + s[v]; ++i) t.emplace(a[e[i]]);
		}
	t.emplace(a[u]); if (o) t.clear();
}
int main() {
	cin.tie(0); cout.tie(0); ios::sync_with_stdio(0); cin >> n >> m;
	for (int i = 1; i <= n; ++i) cin >> a[i]; T.B(1, 1, n);
	for (int i = 2, x; i <= n; ++i) cin >> x, g[x].eb(i); dfs(1); DFS(1, 0);
	for (int i = 1, l, r; i <= m; ++i) cin >> l >> r, q[r].eb(l, i);
	for (int i = 1; i <= n; ++i) {
		for (auto [l, r, v] : f[i]) T.U(1, 1, n, l, r, mat(info(v, 1)));
		T.U(1, 1, n, 1, i, mat(info(0, 1), info(0, 1)));
		for (auto [l, j] : q[i]) {
			info u = T.Q(1, 1, n, l, i).b; if (!u.a) ans[j] = u.c;
		}
	}
	for (int i = 1; i <= m; ++i) cout << ans[i] << '\n'; return 0;
}
```
::::
