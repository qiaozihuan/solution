### 思路：

考场写了一个基于树随机的单 log 的做法，希望能水点分qwq。

这里来说正解，考虑对于每个子树 $u$，求出所有的极长连续段 $[l, r]$ 使得区间 $[l, r]$ 内的点的 LCA 是点 $u$。

考虑使用并查集维护 $pre_i, nxt_i$ 表示 $i$ 所在连续段的左端点和右端点；然后考虑 dsu on tree，这里可以不需要撤销；即每次插入 $x$ 时，找到 $x$ 所在的连续段 $[L, R]$，然后看能不能往 $[L - 1, R]$ 或 $[L, R + 1]$ 拓展即可（如果拓展能当前仅当往外拓展的点也在 $u$ 子树内）。

所有的极长连续段 $(l, r, v)$ 的数量是 $O(N)$ 级别的；现在来考虑询问；即要找到一个 $(l', r', v)$ 使得 $[l', r']$ 与 $[l, r]$ 的交集大小 $\ge k$。

这个问题很眼熟啊，很像 P10281；明显可以三维偏序（cdq、树套树）$\log^2$ 的复杂度解决，但是本题是 $5 \times 10^5$，继续考虑优化。

两个区间 $[l, r]$ 与 $[l', r']$ 有交集有以下四种情况：

$$l \le l' \le r' \le r$$

$$l' \le l \le r \le r'$$

$$l \le l' \le r \le r'$$

$$l' \le l \le r' \le r$$

对于第二种情况，是包含关系（故肯定满足交集 $\ge k$），解决方法如下：

- 将询问 $[l, r]$ 挂到 $r$ 处，按照 $r$ 扫描线，从后往前扫，扫描到 $(l, r, v)$ 时在 $l$ 处算上 $v$ 的贡献；询问即 $[1, l]$ 的最大值（算的是 $[l, r]$ 被 $[l', r']$ 包含的贡献）。

然后再来考虑后面两个情况，先来看第三种 $l \le l' \le r \le r'$，需要满足 $r - l' + 1 \ge k$，即 $l' \le r - k + 1$；此时还需要保证 $r' - l' + 1 \ge k$。

故可以从大到小扫描 $k$，对于 $(l', r', v)$ 在扫描到 $r' - l' + 1$ 时在 $l'$ 处加入 $v$ 的贡献；则询问 $[l, r, k]$ 相当于查询 $[l, r - k + 1]$ 的最大值。

然后再来看第四种 $l' \le l \le r' \le r$，需要满足 $r' - l + 1 \ge k$，即 $r' \ge l + k - 1$，同时满足 $r' - l' + 1 \ge k$；故可以和第一种类似在扫描到 $r' - l' + 1$ 时在 $r'$ 处加入 $v$ 的贡献，询问相当于查询 $[l + k - 1, r]$ 的最大值。

最后来看第一种，需要满足 $l \le l' \le r' \le r$ 且 $r' - l' + 1 \ge k$，诶，我们发现其实在算第三种和第四种的时候已经把它给算了。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define Add(x, y) (x + y >= mod) ? (x + y - mod) : (x + y)
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define pii pair<ll, pair<ll, ll>>
#define iip pair<pair<ll, ll>, ll>
#define ppii pair<pair<ll, ll>, pair<ll, ll>>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define full(l, r, x) for(auto it = l; it != r; ++it) (*it) = x
#define Full(a) memset(a, 0, sizeof(a))
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define For(i, l, r) for(register int i = l; i <= r; ++i)
#define _For(i, l, r) for(register int i = r; i >= l; --i)
using namespace std;
using namespace __gnu_pbds;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10; 
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct Node{
	int l, r, len, v;
};
int n, u, v, q, l, r, k, cnt;
int fa[N], id[N], ans[N], dfn[N], dep[N], siz[N], son[N], nxt[N], pre[N];
vector<Node> T;
vector<int> E[N];
inline void add(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u); 
}
inline int getnxt(int x){
	if(x != nxt[x])
	  return nxt[x] = getnxt(nxt[x]);
	return nxt[x];
}
inline int getpre(int x){
	if(x != pre[x])
	  return pre[x] = getpre(pre[x]);
	return pre[x];
}
inline void work(int x, int l, int r, int v){
	bool F = 0;
	int L = getpre(x), R = getnxt(x);
	while(l <= dfn[L - 1] && dfn[L - 1] <= r){
		pre[L] = L - 1;
		nxt[L - 1] = L;
		L = getpre(L - 1);
		F = 1;
	}
	while(l <= dfn[R + 1] && dfn[R + 1] <= r){
		nxt[R] = R + 1;
		pre[R + 1] = R;
		R = getnxt(R + 1);
		F = 1;
	}
	if(F)
	  T.push_back({L, R, R - L + 1, v});
}
inline void dfs1(int u, int f){
	dfn[u] = ++cnt;
	id[cnt] = u;
	siz[u] = 1;
	for(auto v : E[u]){
		if(v == f)
		  continue;
		fa[v] = u;
		dep[v] = dep[u] + 1;
		dfs1(v, u);
		siz[u] += siz[v];
		if(siz[v] > siz[son[u]])
		  son[u] = v;
	}
}
inline void dfs2(int u){
	for(auto v : E[u]){
		if(v == fa[u] || v == son[u])
		  continue;
		dfs2(v);
	}
	if(son[u])
	  dfs2(son[u]);
	for(auto v : E[u]){
		if(v == fa[u] || v == son[u])
		  continue;
		for(int i = dfn[v]; i <= dfn[v] + siz[v] - 1; ++i)
		  work(id[i], dfn[u], dfn[u] + siz[u] - 1, dep[u] + 1);
	}
	work(u, dfn[u], dfn[u] + siz[u] - 1, dep[u] + 1);
}
class Seg{
public:
	struct Node{
		int l, r;
		int Max;
	}X[N << 2];
	inline void pushup(int k){
		X[k].Max = max(X[k << 1].Max, X[k << 1 | 1].Max);
	}
	inline void build(int k, int l, int r){
		X[k].l = l, X[k].r = r;
		if(l == r)
		  return ;
		int mid = (l + r) >> 1;
		build(k << 1, l, mid);
		build(k << 1 | 1, mid + 1, r);
	}
	inline void update(int k, int i, int v){
		if(X[k].l == i && i == X[k].r){
			X[k].Max = v;
			return ;
		}
		int mid = (X[k].l + X[k].r) >> 1;
		if(i <= mid)
		  update(k << 1, i, v);
		else
		  update(k << 1 | 1, i, v);
		pushup(k);
	}
	inline int query(int k, int l, int r){
		if(X[k].l == l && r == X[k].r)
		  return X[k].Max;
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
		  return query(k << 1, l, r);
		else if(l > mid)
		  return query(k << 1 | 1, l, r);
		else
		  return max(query(k << 1, l, mid), query(k << 1 | 1, mid + 1, r));
	}
}Tr[3];
vector<pair<pair<int, int>, int>> Q[N], Q_[N];
vector<pair<pair<int, int>, int>> C[N], C_[N];
bool End;
int main(){
	open("query.in", "query.out");
	n = read();
	for(int i = 1; i < n; ++i){
		u = read(), v = read();
		add(u, v);
	}
	for(int i = 1; i <= n; ++i)
	  pre[i] = nxt[i] = i;
	dfs1(1, 1);
	dfs2(1);
	for(int i = 1; i <= n; ++i)
	  T.push_back({i, i, 1, dep[i] + 1});
	q = read();
	for(int l, r, k, i = 1; i <= q; ++i){
		l = read(), r = read(), k = read();
		Q[k].push_back({{l, r}, i});
		Q_[r].push_back({{l, r}, i});
	}
	for(auto t : T){
		C[t.len].push_back({{t.l, t.r}, t.v});
		C_[t.r].push_back({{t.l, t.r}, t.v});
	}
	Tr[0].build(1, 1, n), Tr[1].build(1, 1, n), Tr[2].build(1, 1, n);
	for(int r = n; r >= 1; --r){
		for(auto t : C_[r])
		  Tr[0].update(1, t.fi.fi, t.se);
		for(auto t : Q_[r])
		  ans[t.se] = max(ans[t.se], Tr[0].query(1, 1, t.fi.fi));
	}
	for(int k = n; k >= 1; --k){
		for(auto t : C[k]){
			Tr[1].update(1, t.fi.fi, t.se);
			Tr[2].update(1, t.fi.se, t.se);
		}
		for(auto t : Q[k]){
			ans[t.se] = max(ans[t.se], Tr[1].query(1, t.fi.fi, t.fi.se - k + 1));
			ans[t.se] = max(ans[t.se], Tr[2].query(1, t.fi.fi + k - 1, t.fi.se));
		}
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	} 
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
