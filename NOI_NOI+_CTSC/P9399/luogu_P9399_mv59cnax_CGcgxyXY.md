# [P9399 「DBOI」Round 1 人生如树](https://www.luogu.com.cn/problem/P9399)
## 题意
对于两个数组 $a,b$，设它们的相似度 $LRP(a,b)$ 表示最大的 $i$ 满足 $i\leq \min\{|a|, |b|\}$ 且**对于所有** $1\leq j\leq i$，都有 $b_j=a_j+j$。其中 $|a|$ 表示数组 $a$ 的长度。特殊地，若不存在这样的 $i$，则 $LRP(a,b) = 0$。

给定一棵 $n$ 个点带点权编号无根树，有 $m$ 次操作：
1. 新建一个节点，编号为当前总结点数加一，父节点为 $u$，权值为 $w$。
2. 查询有向路径 $(u1,v1)$ 上节点点权序列 $a$ 与有向路径 $u2,v2$ 上节点点权序列 $b$ 的相似度。

$1\leq n,m\leq 10^5$，$1\leq w\leq 10^6$。
## Solution
显然可以先处理操作 1 把树建出来再处理操作 2。

首先考虑给出两个序列 $a,b$，如何求出相似度。

先特判掉 $LCP(a,b)=0$ 的情况。

由于 $i$ 需要满足前缀对应关系，所以满足条件的 $i$ 是 $[0,\min(|a|,|b|))$ 的一个前缀。  
那么就可以二分找到满足 $\forall j \in [0,i],a_j+j=b_j$ 的最大 $i$。  
发现是前缀判等，容易想到进制哈希。  

令哈希函数 $H(a)=\sum_{i=0}^{|a|-1}base^ia_i \bmod p$。  
其中 $base$ 和 $p$ 为两个质数，并且 $base<p$。  
代码中选用 $base=10^6+3$，$p=10^9+7$。  

仿照序列哈希，尝试定义有向路径 $path(u,v)$ 的哈希值为 $\sum_{x \in \operatorname{path}(u,v)}base^{\operatorname{dis}(u,x)}w_x \bmod p$。

其中 $\operatorname{dis}(u,x)$ 定义为 $u$ 到 $x$ 简单路径上的边数。

考虑使用前缀和与差分计算。

分讨拆掉 $\operatorname{dis}(u,x)$ 算贡献。  
令 $1$ 为根，记 $dep_u$ 为 $\operatorname{path}(1,u)$ 上结点的数量。 
1. $x \in \operatorname{path}(u,\operatorname{lca}(u,v))$，贡献为 $base^{dep_u-dep_x}w_x \bmod p$。
2. $x \in \operatorname{path}(\operatorname{lca}(u,v),v)\land x \ne \operatorname{lca}(u,v)$，贡献为 $base^{dep_u-2dep_{\operatorname{lca}(u,v)}+dep_x}w_x \bmod p$。

容易发现贡献都为 $w_xbase^{dep_x+y} \bmod p$ 或 $w_xbase^{-dep_x+y} \bmod p$ 的形式。

利用乘法分配律，可以提出 $base^y$。

那么 $w_xbase^{dep_x}$ 和 $w_xbase^{-dep_x}$ 可以进行树上前缀和预处理出来。

记 $ha_u=\sum_{x \in \operatorname{path}(1,u)}base^{dep_u}w_u$，$ih_u=\sum_{x \in \operatorname{path}(1,u)}base^{-dep_u}w_u$。

由于涉及负指数幂，需要求出 $base$ 模 $p$ 意义下的乘法逆元，对于我选取的 $base=10^6+3$，$p=10^9+7$，逆元 $base^{-1}=486802543$。

那么 $\operatorname{path}(u,v)$ 的哈希值就是 $base^{dep_u}(ih_u-ih_{fa_{\operatorname{lca}(u,v)}})+base^{dep_u-2dep_{\operatorname{lca}(u,v)}}(ha_v-ha_{\operatorname{lca}(u,v)})$。

对于路径 $\operatorname{path}(u,v)$，每个点点权加上 $\operatorname{dis}(x,u)+1$ 之后的哈希值变化量就是 $\sum_{i=1}^{\operatorname{dis}(u,v)}base^{i-1}i$，显然可以前缀和预处理。

最外层套一个二分，需要求出 $u$ 沿 $\operatorname{path}(u,v)$ 走 $mid$ 条边之后到达的点 $u'$ 作为前缀路径的端点。

按走到 $u'$ 的时候有没有经过 $\operatorname{lca}(u,v)$ 分类，变成了求树上 $k$ 级祖先。  
可以长剖单次 $O(1)$，不过我不会长剖就写了重剖，反正重剖常数很小多一个 log 也能过。

注意由于二分的是边数，答案需要加一。
### 复杂度
时间：  
记 $t$ 为总节点数， $q$ 为查询数量。  
预处理 $O(t+q)$，单次查询二分 $O(\log t)$，计算 $O(\log t)$，总计 $O(\log^2 t)$。

总复杂度 $O(t+q\log^2t)$。

空间：  
$O(t+q)$。

## Code
虽然单次询问 $O(\log^2t)$ 但是重剖小常数跑得飞快，加了快读最慢点跑了 50ms。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 2e5 + 5, M = 1e5 + 5, B = 1e6 + 3, IB = 486802543, P = 1e9 + 7;
#define gc getchar_unlocked
#define pc putchar_unlocked
inline int read(){
	int x = 0;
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
int stk[10], stktop;
inline void write(int x){
	if (!x){pc('0'); pc('\n'); return;}
	stktop = 0;
	while (x){stk[++stktop] = x % 10; x /= 10;}
	while (stktop) pc(stk[stktop--] +  '0');
	pc('\n');
}
int n, m, idx, tot;
int wt[N];
ll pw[N], sum[N];
ll ip[N];
ll ha[N], ih[N];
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
	ha[u] = (ha[pr] + pw[dep[u]] * wt[u] % P) % P;
	ih[u] = (ih[pr] + ip[dep[u]] * wt[u] % P) % P;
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
inline int lca(int u, int v){
	while (top[u] != top[v]) dep[top[u]] > dep[top[v]] ? u = fa[top[u]] : v = fa[top[v]];
	return dep[u] > dep[v] ? v : u;
}
inline int jump(int u, int dept){
	while (dep[top[u]] > dept) u = fa[top[u]];
	return nod[dfn[u] - dep[u] + dept];
}
inline int move(int u, int v, int l, int x){return(x <= dep[u] - dep[l]) ? jump(u, dep[u] - x) : jump(v, 2 * dep[l] - dep[u] + x);}
inline ll pwr(int x){return x > 0 ? pw[x] : ip[-x];}
inline ll calc(int u, int v, int l){return((ih[u] - ih[fa[l]] + P) % P * pwr(dep[u]) % P + (ha[v] - ha[l] + P) % P * pwr(dep[u] - 2 * dep[l]) % P) % P;}
int u1[M], v1[M], u2[M], v2[M], cntq;
int main(){
	tot = n = read(); m = read(); idx = read();
	rep(i, 1, n) wt[i] = read();
	rep(i, 2, n){
		int u = read(), v = read();
		addedge(u, v);
		addedge(v, u);
	}
	rep(i, 1, m){
		if (read() == 1)++cntq, u1[cntq] = read(), v1[cntq] = read(), u2[cntq] = read(), v2[cntq] = read();
		else {
			int u = read(), w = read();
			wt[++tot] = w;
			addedge(u, tot); addedge(tot, u);
		}
	}
	pw[0] = ip[0] = 1;
	rep(i, 1, tot + 2) pw[i] = pw[i - 1] * B % P, ip[i] = ip[i - 1] * IB % P;
	rep(i, 1, tot + 2) sum[i] = (sum[i - 1] + pw[i - 1] * i % P) % P;
	dfs1(1, 0);
	dfs2(1, 1);
	rep(i, 1, cntq){
		int a = u1[i], b = v1[i], c = u2[i], d = v2[i];
		int x = lca(a, b), y = lca(c, d);
		if (wt[a] + 1 != wt[c]){write(0); continue;}
		int al = 0, ar = min(dep[a] + dep[b] - 2 * dep[x], dep[c] + dep[d] - 2 * dep[y]);
		while (al < ar){
			int mid = (al + ar + 1) >> 1;
			int p = move(a, b, x, mid), q = move(c, d, y, mid);
			if ((calc(a, p, (mid == dep[a] - dep[p]) ? p : x) + sum[mid + 1]) % P == calc(c, q, (mid == dep[c] - dep[q]) ? q : y)) al = mid;
			else ar = mid - 1;
		}
		write(al + 1);
	}
	return 0;
}
```
