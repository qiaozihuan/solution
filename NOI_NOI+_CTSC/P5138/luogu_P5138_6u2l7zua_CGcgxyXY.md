# [P5138 fibonacci](https://www.luogu.com.cn/problem/P5138)
## 题意
定义 $Fib_i$ 为Fibonacci 数列的第 $i$ 项，同时定义 $Fib_0=0,Fib_1=1$，并且对于任意的$i$，满足 $Fib_i=Fib_{i-1}+Fib_{i-2}$。

给定一棵 $n$ 个节点的树，以 $1$ 为根节点。  
初始所有节点的点权为 $0$。

有 $m$ 次操作，分为两种类型：  
类型 $1$：给出 $x,k$，$\forall u \in subtree(x)$，$w_u \leftarrow w_u+Fib_{dis(x,u)+k}$。  
类型 $2$：给出 $x,y$，求 $\sum_{u \in path(x,y)}a_u \bmod 10^9+7$。

数据范围：$1 \le n,m \le 10^5$，$1 \le x,y \le n$，$1 \le k \le 10^{18}$。
## 求解
### 前置知识：树链剖分、线段树、矩阵加速。

首先是操作类型，由于涉及子树修改和路径查询，很容易想到利用树剖转到序列上，利用数据结构维护。

查询操作比较好解决，重点是修改。

首先关注 $Fib$ 的求法。  
由于下标最大会到 $10^{18}+10^5$，需要使用矩阵快速幂。  

令 $F=\begin{bmatrix} 1&1\\1&0\\ \end{bmatrix}$，则有 $\begin{bmatrix} Fib_n&Fib_{n-1} \end{bmatrix}  F=\begin{bmatrix} Fib_{n+1}&Fib_n \end{bmatrix}$。

则有 $\begin{bmatrix} 1&0 \end{bmatrix}F^n=\begin{bmatrix} Fib_{n+1}&Fib_n \end{bmatrix}$，令 $M=F^n$，代入则可以得到 $Fib_n=M_{0,1}$。  

再看修改的内容：$\forall u \in subtree(x)$，$w_u \leftarrow w_u+Fib_{dis(x,u)+k}$。  

因为 $u \in subtree(x)$，显然有 $dis(x,u)=dep_u-dep_x$。  
那么 $u$ 加上的就是 $Fib_{dep_u-dep_x+k}=F^{dep_u-dep_x+k}_{0,1}$。  
利用结合律拆开就是 $F^{dep_u}F^{-dep_x+k}$。

对于一个 dfn 区间 $[l,r]$，加上的就是 $\sum_{dfn_u \in [l,r]}F^{dep_u}F^{-dep_x+k}=F^{-dep_x+k}\sum_{dfn_u \in [l,r]}F^{dep_u}$。

可以使用线段树维护。

对于线段树的每一个节点，令其代表的 dfn 区间为 $[l,r]$，维护 $sum=\sum_{dfn_u \in [l,r]}a_{u}$，$S=\sum_{dfn_u \in [l,r]}F^{dep_u}$，$tag=\sum F^{-dep_x+k}$。  

对于一次修改，记 $d=-dep_x+k$。  
定位到线段树上对应的区间，令 $sum \leftarrow sum+(F^dS)_{0,1}$，并修改 $tag \leftarrow tag+F^d$。  
可以标记永久化，查询过程中用一个矩阵累加到线段树根节点的 $tag$ 即可。

注意数据范围，$d$ 可能为负数或 $0$，需要判断。  
对于 $d$ 为 $0$ 的情况，快速幂返回一个单位矩阵。  
对于 $d$ 为负数的情况，需要返回其逆矩阵的 $-d$ 次幂。  
逆矩阵可以手算得到为 $\begin{bmatrix} 0&1\\1&-1\\ \end{bmatrix}$

由于快速幂的底数都为 $F$，矩阵快速幂可以使用光速幂预处理。  
对于指数为负数的情况，由于其最小为 $0-n=-n$，也可以直接预处理。
###  时空复杂度
时间：  
树剖 $O(n)$，预处理光速幂 $O(a^3B\log_BV+a^3n)$，建树 $O(a^3n\log_BV)$。  
修改 $O(a^3\log n+a^3\log_BV)$，查询 $O(a^3\log^2n)$。  
总复杂度 $O(a^3B\log_BV+a^3n\log_BV+Ua^3(\log n+\log_BV)+Qa^3\log^2n)$。  
其中 $a=2$，$U$ 为修改操作次数，$Q$ 为查询操作次数，$B$ 为光速幂的块长，代码中取 $2^{10}$。

空间：  
树剖相关 $O(n)$，光速幂 $O(B\log_BV+a^2n)$，线段树 $O(na^2)$，操作 $O(ma^2)$。  
总复杂度 $O((n+m)a^2+B\log_BV)$。
## 代码
代码中使用了预处理光速幂和快读，不过对运行效率优化不大。  
主要优化在标记永久化。

跑到了最优解 rk1，效率比较高。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
#define gc getchar_unlocked
#define pc putchar_unlocked
inline ll read(){
	ll x = 0;
	char ch;
	do ch = gc();
	while (ch<'0' || ch>  '9');
	do {
		x = x * 10 + ch -  '0';
		ch = gc();
	}
	while ( '0' <= ch && ch <=  '9');
	return x;
}
int stk[20], stktop;
inline void write(ll x){
	if (!x){pc('0'); pc('\n'); return;}
	stktop = 0;
	while (x){stk[++stktop] = x % 10; x /= 10;}
	while (stktop) pc(stk[stktop--] +  '0');
	pc('\n');
}
const int N = 1e5 + 5, P = 1e9 + 7, M = 1 << 10;
int n, m;
int head[N], nxt[N << 1], to[N << 1], cnte;
inline void addedge(int u, int v){
	nxt[++cnte] = head[u];
	to[cnte] = v;
	head[u] = cnte;
}
int fa[N], sz[N], dep[N], hson[N];
int top[N], dfn[N], nod[N], cnt;
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == pr) continue;
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[hson[u]] < sz[v]) hson[u] = v;
	}
}
void dfs2(int u, int tp){
	top[u] = tp;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	if (!hson[u]) return;
	dfs2(hson[u], tp);
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v != fa[u] && v != hson[u]) dfs2(v, v);
	}
}
struct mat {
	ll a[2][2];
};
const mat I = {{{1, 0}, {0, 1}}}, E = {{{0, 0}, {0, 0}}};
const mat F = {{{1, 1}, {1, 0}}}, IF = {{{0, 1}, {1, P - 1}}};
mat operator + (const mat & x, const mat & y){
	mat res;
	rep(i, 0, 1) rep(j, 0, 1) res.a[i][j] = (x.a[i][j] + y.a[i][j]) % P;
	return res;
}
mat operator * (const mat & x, const mat & y){
	return {{
			{(x.a[0][0] * y.a[0][0] % P + x.a[0][1] * y.a[1][0] % P) % P, (x.a[0][0] * y.a[0][1] % P + x.a[0][1] * y.a[1][1] % P) % P},
			{(x.a[1][0] * y.a[0][0] % P + x.a[1][1] * y.a[1][0] % P) % P, (x.a[1][0] * y.a[0][1] % P + x.a[1][1] * y.a[1][1] % P) % P}
		}
	};
}
bool operator == (const mat & x, const mat & y){
	rep(i, 0, 1) rep(j, 0, 1) if (x.a[i][j] != y.a[i][j]) return false;
	return true;
}
mat npw[N], ppw[6][M + 5];
mat matpow(ll x){
	if (!x) return I;
	if (x < 0) return npw[-x];
	mat res = I;
	rep(i, 0, 5) res = res * ppw[i][x >>(i * 10) & (M - 1)];
	return res;
}
struct node {
	ll sum;
	mat s, tag;
} t[N<<2];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
inline void build(int p, int pl, int pr){
	if (pl == pr){t[p] = {0, matpow(dep[nod[pl]]), E}; return;}
	int mid = (pl + pr) >> 1;
	build(ls(p), pl, mid);
	build(rs(p), mid + 1, pr);
	t[p].s = t[ls(p)].s + t[rs(p)].s;
}
inline void upd(int p, int pl, int pr, int l, int r, mat d){
	if (l <= pl && pr <= r){
		t[p].sum = (t[p].sum + (t[p].s * d).a[0][1]) % P;
		t[p].tag = t[p].tag + d;
		return;
	}
	int mid = (pl + pr) >> 1;
	if (l <= mid) upd(ls(p), pl, mid, l, r, d);
	if (r > mid) upd(rs(p), mid + 1, pr, l, r, d);
	t[p].sum = (t[ls(p)].sum + t[rs(p)].sum + (t[p].s * t[p].tag).a[0][1]) % P;
}
inline ll query(int p, int pl, int pr, int l, int r, mat tg){
	if (l <= pl && pr <= r) return(t[p].sum + (t[p].s * tg).a[0][1]) % P;
	tg = tg + t[p].tag;
	ll res = 0;
	int mid = (pl + pr) >> 1;
	if (l <= mid) res = (res + query(ls(p), pl, mid, l, r, tg)) % P;
	if (r > mid) res = (res + query(rs(p), mid + 1, pr, l, r, tg)) % P;
	return res;
}
ll qy(int u, int v){
	ll res = 0;
	while (top[u] != top[v]){
		if (dep[top[u]] < dep[top[v]]) swap(u, v);
		res = (res + query(1, 1, n, dfn[top[u]], dfn[u], E)) % P;
		u = fa[top[u]];
	}
	return(res + (dep[u] < dep[v] ? query(1, 1, n, dfn[u], dfn[v], E) : query(1, 1, n, dfn[v], dfn[u], E))) % P;
}
void pre(){
	npw[1] = IF;
	rep(i, 2, n) npw[i] = npw[i - 1] * IF;
	rep(i, 0, 5) ppw[i][0] = I;
	ppw[0][1] = F;
	rep(i, 2, M) ppw[0][i] = ppw[0][i - 1] * F;
	rep(j, 1, 5){
		ppw[j][1] = ppw[j - 1][M];
		rep(i, 2, M) ppw[j][i] = ppw[j][i - 1] * ppw[j][1];
	}
}
int main(){
	n = read(), m = read();
	pre();
	rep(i, 2, n){
		int u = read(), v = read();
		addedge(u, v);
		addedge(v, u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	build(1, 1, n);
	while (m--){
		char op = gc();
		while (op !=  'U' && op !=  'Q') op = gc();
		ll x = read(), y = read();
		op ==  'U' ? upd(1, 1, n, dfn[x], dfn[x] + sz[x] - 1, matpow(y - dep[x])) : write(qy(x, y));
	}
	return 0;
}
```
