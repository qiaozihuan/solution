硬做发现能做，过了之后看了官方题解气笑了。

设 $p=\mathrm{lca}(u,v)$，我们把 $u\to v$ 的路径拆成 $u\to p$，$p\to v$ 的两个部分。

### 第一部分

我们把一个点 $u$ 拆成两个点，第一个点表示当前值为 $a_u$，第二个点表示当前值为 $b_u$。对于 $a_u$ 点，我们找到 $u$ 上面第一次出现 $a_u$ 的点 $v$：
+ 当 $a_u=a_v$：让 $a_u$ 向 $b_v$ 连边；
+ 当 $a_u=b_v$：让 $a_u$ 向 $a_v$ 连边。

$b_u$ 点同理。

对于一个询问 $(u,p,x)$，我们把它挂在 $u$ 上，然后向上找第一次出现 $x$ 的点 $r$：
+ 如果 $a_r=x$：从 $b_r$ 点开始，只要没越过 $\mathrm{lca}$，就一直向上跳；
+ 如果 $b_r=x$：从 $a_r$ 点开始，只要没越过 $\mathrm{lca}$，就一直向上跳。

然而暴力跳是 $O(nq)$ 的，所以考虑倍增，维护 $to_{u,i}$ 表示 $u$ 向上跳 $2^i$ 次跳到哪个点（注意这里 $u$ 不是原树点，而是拆点后的点），对于一次询问，枚举 $i$ 从 $20$ 到 $0$，如果 $to_{u,i}$ 的深度 $\ge\mathrm{dep}_\mathrm{lca(u,v)}$，就让 $u\gets to_{u,i}$。

至此第一部分完成了。

### 第二部分

先考虑暴力，我们把询问 $(p,v,x)$ 挂在 $p$ 上。

对于挂在 $u$ 上的所有询问：
+ 如果 $x=a_u$，将 $x$ 变成 $b_u$；
+ 如果 $x=b_u$，将 $x$ 变成 $a_u$；
+ 否则 $x$ 不变。

然后把询问分给对应的儿子（特别的，如果 $v=u$，就不往下传）。

我们得到了一个 $O(nq)$ 做法。

考虑优化，我们开 $n$ 棵平衡树，第 $i$ 棵平衡树维护所有 $x=i$ 的询问的 $(\mathrm{dfn}_v,\mathrm{id})$ 二元组，其中 $\mathrm{id}$ 是询问编号。

当我们处理到 $u$ 时，对于所有挂在 $u$ 上的询问 $(u,v,x)$，把 $(\mathrm{dfn}_v,\mathrm{id})$ 放进第 $x$ 棵平衡树中。

接下来，设第 $a_u$ 棵平衡树为 $T_1$，第 $b_u$ 棵平衡树为 $T_2$，我们把 $T_1$ 和 $T_2$ 都分裂为 $[1,\mathrm{dfn}_u)$，$[\mathrm{dfn},\mathrm{dfn}_u+\mathrm{sz}_u-1]$，$(\mathrm{dfn}_u+\mathrm{sz}_u-1,n]$ 三个部分，随后交换 $T_1,T_2$ 的 $[\mathrm{dfn},\mathrm{dfn}_u+\mathrm{sz}_u-1]$ 部分，再合并起来即可。

最后枚举 $i$，将第 $i$ 棵平衡树里所有询问的答案设置为 $i$ 就做完了。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;

namespace io
{
	char *p1,*p2,buf[100001];
	#define getchar() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,T>::__type read()
	{
		T sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
		return sum;
	}
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,void>::__type read(T& sum)
	{
		sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
	}
	#undef getchar
}
using namespace io;

int cnt, tot, n, q;
mt19937 rng(6578);
const int N = 1e6 + 10;
struct { int u, v, x; } e[N];
struct { int ls, rs, key, val, id; } tr[N];
int a[N], b[N], dfn[N], rk[N], st[N][21], to[N*2][21], sz[N], ans[N], rt[N];
vector<int> g[N], s[N], lst[N];

int newnode(int x, int y) {
	tr[++tot] = {0, 0, (int)(rng()&INT_MAX), x, y};
	return tot;
}

void split(int x, int v, int &l, int &r) {
	if (!x) return l = r = 0, void();
	if (tr[x].val <= v) {
		l = x;
		split(tr[x].rs, v, tr[x].rs, r);
	} else {
		r = x;
		split(tr[x].ls, v, l, tr[x].ls);
	}
}

int merge(int x, int y) {
	if (!x || !y) return x | y;
	if (tr[x].key < tr[y].key) {
		tr[x].rs = merge(tr[x].rs, y);
		return x;
	} else {
		tr[y].ls = merge(x, tr[y].ls);
		return y;
	}
}

void dfs1(int u, int fa) {
	rk[dfn[u]=++cnt] = u;
	st[cnt][0] = dfn[fa];
	sz[u] = 1;
	for (int i = 1; (1 << i) <= cnt; i++) st[cnt][i] = min(st[cnt][i-1], st[cnt-(1<<(i-1))][i-1]);
	for (auto v : g[u]) {
		if (v == fa) continue;
		dfs1(v, u);
		sz[u] += sz[v];
	}
}

int lca(int u, int v) {
	if (u == v) return u;
	u = dfn[u], v = dfn[v];
	if (u > v) swap(u, v);
	int x = __lg(v-u);
	return rk[min(st[u+(1<<x)][x], st[v][x])];
}

int get(int x) {
	return x > n ? x - n : x;
}

void dfs2(int u, int fa) {
	to[u][0] = lst[a[u]].back(), to[u+n][0] = lst[b[u]].back();
	for (int i = 1; i <= 20; i++) to[u][i] = to[to[u][i-1]][i-1], to[u+n][i] = to[to[u+n][i-1]][i-1];
	lst[a[u]].push_back(u+n);
	lst[b[u]].push_back(u);
	for (auto id : s[u]) {
		auto [s, t, x] = e[id];
		int p = lca(s, t), r = lst[x].back();
		e[id].u = p;
		if (dfn[get(r)] < dfn[p]) continue;
		for (int i = 20; i >= 0; i--) {
			int nr = to[r][i];
			if (dfn[get(nr)] >= dfn[p]) {
				r = nr;
			}
		}
		e[id].x = (r > n ? b[r-n] : a[r]);
		// 小细节：若拼接 u-p 和 p-v，p 就被抵消了，所以做完 u-p 后要额外做一遍 p
		if (e[id].x == a[p]) e[id].x = b[p];
		else if (e[id].x == b[p]) e[id].x = a[p];
	}
	for (auto v : g[u]) {
		if (v == fa) continue;
		dfs2(v, u);
	}
	lst[a[u]].pop_back();
	lst[b[u]].pop_back();
}

void dfs3(int u, int fa) {
	for (auto id : s[u]) {
		auto [s, t, x] = e[id];
		int a, b;
		split(rt[x], dfn[t], a, b);
		rt[x] = merge(a, merge(newnode(dfn[t], id), b));
	}
	int l = dfn[u], r = dfn[u]+sz[u]-1, al, am, ar, bl, bm, br;
	split(rt[a[u]], r, am, ar);
	split(am, l-1, al, am);
	split(rt[b[u]], r, bm, br);
	split(bm, l-1, bl, bm);
	rt[a[u]] = merge(merge(al, bm), ar);
	rt[b[u]] = merge(merge(bl, am), br);
	for (auto v : g[u]) {
		if (v == fa) continue;
		dfs3(v, u);
	}
}

void dfs4(int p, int c) {
	if (!p) return ;
	ans[tr[p].id] = c;
	dfs4(tr[p].ls, c);
	dfs4(tr[p].rs, c);
}

int main() {
	read(n), read(q);
	for (int i = 1; i <= n; i++) read(a[i]);
	for (int i = 1; i <= n; i++) read(b[i]);
	for (int i = 1; i < n; i++) {
		int u, v;
		read(u), read(v);
		g[u].push_back(v);
		g[v].push_back(u);
	}
	for (int i = 1; i <= q; i++) read(e[i].u), read(e[i].v), read(e[i].x), s[e[i].u].push_back(i);
	for (int i = 1; i <= n; i++) lst[i].push_back(0);
	dfs1(1, 0);
	dfs2(1, 0);
	for (int i = 1; i <= n; i++) s[i].clear();
	for (int i = 1; i <= q; i++) s[e[i].u].push_back(i);
	dfs3(1, 0);
	for (int i = 1; i <= n; i++) dfs4(rt[i], i);
	for (int i = 1; i <= q; i++) cout << ans[i] << "\n";
	return 0;
}
```
