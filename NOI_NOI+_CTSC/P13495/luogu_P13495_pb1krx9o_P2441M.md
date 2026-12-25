$\text{Upd 2025/8/4}$：修改了一些笔误。

## 题意

有一个 $n\times m$ 的 $0/1$ 网格，其中 $k$ 个位置已经填好了数。求给剩余位置填数的方案数，使得每行和每列的异或和为 $1$，答案对 $998244353$ 取模。$1\leq n,m\leq 2\times 10^5$，$0\leq k\leq 10^6$。

## 题解

感觉挺牛的。

行列限制相关，考虑建二分图，将 $n$ 个行当作 $n$ 个左部点，$m$ 个列当作 $m$ 个右部点，在左部点 $i$ 和右部点 $j$ 之间连一条边权为 $a_{i,j}$。我们令一个的点权为该点连出去的所有边的边权的异或和，那么原题相当于求给未确定的边权赋值的方案数，使得每个点的点权均为 $1$。

我们转化一下，设点 $u$ 最终的点权应为 $w_u$，初始时每个点的 $w$ 值均为 $1$。对于每条已确定的边 $(x,y,z)$，令 $w_x\leftarrow w_x\oplus z$，$w_y\leftarrow w_y\oplus z$，然后直接把这条边删去。

于是我们得到了若干个连通块，显然它们之间相互独立，我们只需考察单个连通块如何计数。

我们假定这个连通块存在合法的赋值方案，那么考察这个连通块的一个生成树，对于每个叶子节点，它连向它的父亲的边的边权等于其点权，而对于每个叶子节点的父亲，它的父亲的边的边权同样可以被确定……以此类推，我们就可以**唯一确定**每条树边的边权。

考虑加入非树边，我们发现，非树边实际上是可以随意赋值的。我们对于每条非树边 $(u,v)$，只需要在生成树中把 $\operatorname{path}(u,v)$ 上的边权反转就行了。因为 $\operatorname{path}(u,v)$ 与非树边 $(u,v)$ 构成了一个环，环上的点都有恰好两条出边被反转，点权不变。

因此我们得到了结论，对于一个连通块，若保证其存在合法的赋值方案，则方案数为 $2^{|E_S|-|V_S|+1}$，其中 $E_S,V_S$ 分别表示 $S$ 的边集和点集。若每个连通块都存在合法的赋值方案，则答案即为

$$
\prod_{S} 2^{|E_S|-|V_S|+1}=2^{\sum_S|E_S|-\sum_S|V_S|+cnt}=2^{nm-k-n-m+cnt}
$$

其中 $cnt$ 表示连通块个数。

那么如何判断一个连通块 $S$ 是否存在合法的赋值方案呢？我们指出，一个连通块 $S$ 不存在合法的赋值方案，当且仅当 $\bigoplus_{u\in S}w_u=1$。

:::info[证明]
我们只需考察 $S$ 的某棵生成树 $T$。设树高为 $h$，使用数学归纳法。

当 $h=1$ 时，只有一个点，命题显然成立。

现在假设我们已经证明了 $1\leq h<x$ 的情况，需要证明 $h=x$ 的情况。

不难注意到，当一棵树不存在合法的赋值方案时，使用前文所述的构造方法恰好会使根节点的点权与目标状态相反。这个同样可以数学归纳法简单证明，不再赘述。

那么现在考虑根节点 $rt$ 的哪些出边需要被设为 $1$，显然就是对应子树不存在合法赋值方案的那些儿子节点对应的边，设有 $cnt$ 个这样的儿子。那么此时赋值方案合法当且仅当 $cnt\bmod{2}=w_{rt}$。令 $f(x)=\bigoplus_{u\in sub_x} w_u$，则

$$
f(rt)=w_{rt}\oplus\bigoplus_{v\in son_{rt}}f(v)=(cnt\bmod{2})\oplus w_{rt}
$$

而 $cnt\bmod{2}\neq w_{rt}\Leftrightarrow(cnt\bmod{2})\oplus w_{rt}=1$。$\Box$
:::

于是，现在我们只需求出连通块个数和每个连通块内节点的 $w$ 值的异或和。

连通性相关，考虑使用并查集，连通块内节点的 $w$ 值的异或和可以在合并时轻松维护。但是边数是 $\mathcal{O}(nm)$ 级别的，我们不能暴力连边。不妨枚举左部点 $x$，考虑它能连向哪些右部点，我们发现所有被删除的边 $(x,y)$ 对应的右部点 $y$ 恰好能作为分割点，将 $[1,m]$ 划分成若干个连续段，我们只需要将 $x$ 向这些连续段连边即可。显然连续段的个数是 $\mathcal{O}(n+k)$ 级别的，可以承受。于是现在我们要从左部点 $x$ 向某个右部点区间 $[l,r]$ 连边。由于只关心连通性，我们可以改变连边的形态，连 $x\rightarrow l\rightarrow l+1\rightarrow\cdots\rightarrow r$。这就好做了，我们在并查集里连 $x\rightarrow l$，对于 $l\rightarrow\cdots\rightarrow r$ 直接差分，最后前缀和还原连边即可。

时间复杂度 $\mathcal{O}(k+(n+m)\log(n+m))/\mathcal{O}(k+(n+m)\alpha(n+m))$。

## 代码

```cpp
#include <iostream>
#include <algorithm>
#include <vector>

using namespace std;

#define lowbit(x) ((x) & -(x))
#define chk_min(x, v) (x) = min((x), (v))
#define chk_max(x, v) (x) = max((x), (v))
typedef long long ll;
typedef pair<int, int> pii;
const int N = 4e5 + 5, K = 2e6 + 5, MOD = 998244353;

int n, m, k, cnt, w[N], d[N], szp[N];
int X[K], Y[K];
int buf[K], *pt = buf;
int *p[N];

struct DSU {
	int fa[N], w[N], sz[N];
	inline void init(int n) { for (int i = 1; i <= n; ++i) fa[i] = i, w[i] = 1, sz[i] = 1; }
	inline int find(int x) { return x == fa[x] ? x : fa[x] = find(fa[x]); }
	inline void unite(int x, int y) {
		x = find(x), y = find(y);
		if (x == y) return;
		if (sz[x] > sz[y]) swap(x, y);
		fa[x] = y, w[y] ^= w[x], sz[y] += sz[x];
	}
} dsu;

inline int qpow(int a, ll b) {
	int res = 1;
	for (; b; b >>= 1) {
		if (b & 1) res = (ll)res * a % MOD;
		a = (ll)a * a % MOD;
	}
	return res;
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n >> m >> k, dsu.init(n + m);
    for (int i = 1; i <= n; ++i) szp[i] = 2;
    for (int i = 1, x, y, z; i <= k; ++i) {
    	cin >> x >> y >> z;
    	dsu.w[x] ^= z, dsu.w[y + n] ^= z;
    	++szp[X[i] = x], Y[i] = y;
    }
    for (int i = 1; i <= n; ++i) {
    	p[i] = pt, pt += szp[i];
    	p[i][0] = 0, p[i][szp[i] - 1] = m + 1;
    	szp[i] = 1;
    }
    for (int i = 1; i <= k; ++i) p[X[i]][szp[X[i]]++] = Y[i];
    for (int i = 1; i <= n; ++i) ++szp[i];
    for (int i = 1; i <= n; ++i) {
    	sort(p[i], p[i] + szp[i]);
    	for (int j = 0; j < szp[i] - 1; ++j) {
    		int l = p[i][j] + 1, r = p[i][j + 1] - 1;
    		if (l > r) continue;
    		dsu.unite(i, l + n);
    		++d[l], --d[r];
    	}
    }
    for (int i = 1; i < m; ++i) {
    	d[i] += d[i - 1];
    	if (d[i]) dsu.unite(i + n, i + 1 + n);
    }
    for (int i = 1; i <= n + m; ++i) {
    	if (dsu.find(i) != i) continue;
    	if (dsu.w[i]) return cout << 0, 0;
    	++cnt;
    }
    cout << qpow(2, (ll)n * m - k - n - m + cnt);
    return 0;
}
```
