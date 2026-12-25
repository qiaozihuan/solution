# [P4751 【模板】动态 DP（加强版）](https://www.luogu.com.cn/problem/P4751)
根据我的文章 [学习笔记：全局平衡二叉树 GBBT](https://www.luogu.com.cn/article/4eqcf6n6) 和 [学习笔记：重链剖分](https://www.luogu.com.cn/article/z62murs1) 修改得到。


下面默认读者至少有了重链剖分的基础，不会的也可以去看我的学习笔记。
## Description
给定一个 $n$ 个点的带点权树，进行 $m$ 次修改点权的操作。

你需要在每次修改之后输出树上最大带权独立集的权值之和。
## Solution
### 树链剖分维护树上动态 DP
#### 总介绍
树链剖分维护树上动态 DP 是通过将 DP 状态转移方程写成广义矩阵乘法的形式，利用数据结构维护矩阵乘积转移，做到支持修改和查询操作。  
需要注意，每个节点维护的是转移矩阵。  
#### 子树类转移
考虑一类常见的树形 DP 转移。  

例如 $f_u=\sum_{fa_v=u}g_v$ 或者 $f_u =\max_{fa_v=u}g_v+a_v$ 类的转移。

这些转移都可以写成广义矩阵乘法的形式。  

考虑如何用树剖维护。  

重儿子的转移是容易的，直接以重儿子的值为初始贡献即可。  
轻儿子的贡献需要额外维护。  

一般可以记 $g_u$ 为 $u$ 和所有轻儿子对 $f_u$ 转移的贡献，那么需要在树剖之后对于每一个 $u$ 维护 $g_u$ 作为转移矩阵，查询时把 $u$ 的重链乘积拿出来和初始状态相乘即可。  
需要注意数据结构维护时矩阵相乘的顺序。

修改要复杂一些，$u$ 和 $u$ 到根路径上轻边父亲的 $g$ 都会发生变化，需要额外维护。  
由于轻边只有 $O(\log n)$ 条，一般可以直接暴力修改。  

需要注意更新顺序的影响，一般是一边跳一边更新每一个 $u$。

这里以典题最大独立集为例。

### Sol 1
先考虑静态问题。

记 $f_{u,1}$ 为子树内为选 $u$ 的最大权独立集的权值，$f_{u,0}$ 为子树内不选 $u$ 的最大权独立集的权值。  

有转移 $f_{u,1}=a_u+\sum_{fa_v=u}f_{v,0}$，$f_{u,0}=\sum_{fa_v=u}\max(f_{v,0},f_{v,1})$。   

考虑描述 $u$ 和轻儿子 $v$ 的贡献。  
根据转移方程，可以得到 $g_{u,1}=a_u+\sum_{fa_v=u \land v\ne son_u}f_{v,0}$，$g_{u,0}=\sum_{fa_v=u \land v \ne son_u}\max(f_{v,0},f_{v,1})$。  

那么转移就变成了 $f_{u,1}=g_{u,1}+f_{son_u,0}$，$f_{u,0}=\max(g_{u,0}+f_{son_u,0},g_{u,0}+f_{son_u,1})$。

写成矩阵的形式，由于有 $\max$，可以写成 $(\max,+)$ 矩阵。  

维护一个矩阵 $\begin{bmatrix}f_{u,1}&f_{u,0}\end{bmatrix}$ 作为当前状态的 dp 值。  

根据上面的新方程得到 $u$ 的转移矩阵为 $\begin{bmatrix}-\infty&g_{u,0}\\g_{u,1}&g_{u,0}\end{bmatrix}$。

于是可以直接线段树维护每一条重链的转移。  

初始矩阵显然为 $\begin{bmatrix}0&0\end{bmatrix}$，依次乘上重链的转移矩阵就可以得到 $f_u$。  

对于修改，从 $u$ 不断向上跳，更新 $u$ 和每一个链顶父节点的转移矩阵即可，具体实现可以看代码。

代码中使用线段树维护矩阵乘积。

由于一条重链按照 dfs 序从小到大深度递增，线段树需要维护区间从右到左矩阵乘积。

时空复杂度多带了矩阵边长的系数，记矩阵边长 $a=2$，那么时间复杂度 $O((n+m \log^2n)a^3)$，空间复杂度 $O(na^2)$。

由于复杂度不够优秀，并且常数较大，无法通过强化版。  
这里放的是弱化版代码。
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N = 1e5 + 5, INF = 0x3f3f3f3f;
struct io {
  #define SZ 1<<21
	char buf[SZ], pbuf[SZ];
	char * p1,*p2,*pp;
	io() : p1(buf), p2(buf), pp(pbuf){}
	~io(){fwrite(pbuf, 1, pp - pbuf, stdout);}
	inline char gc(){
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, SZ, stdin);
		return p1 == p2 ? EOF :*p1++;
	}
  #define isdigit(ch) (ch>47&&ch<58)
	template<typename T>inline io & operator >>(T & x){
		x = 0;
		bool neg = 0;
		char ch = gc();
		for (; !isdigit(ch); ch = gc()) if (ch ==  '-') neg = 1;
		if (neg) for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) - (ch ^ 48);
		else for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) + (ch ^ 48);
		return * this;
	}
	inline void push(const char & c){
		if (pp - pbuf == SZ) fwrite(pbuf, 1, SZ, stdout), pp = pbuf;
		*pp++ = c;
	}
	int stk[45], top;
	template<typename T>inline io & operator << (T x){
		if (!x){push('0'); push('\n'); return * this;}
		if (x < 0){push('-'); x =-x;}
		while (x) stk[++top] = x % 10, x /= 10;
		while (top) push(stk[top--] ^ 48);
		push('\n');
		return * this;
	}
} IO;
int n, m;
int a[N];
vector<int> e[N];
int fa[N], sz[N], dep[N], son[N];
int f[N][2], g[N][2];
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	f[u][1] = a[u];
	for (int v : e[u]) if (v != pr){
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
		f[u][1] += f[v][0];
		f[u][0] += max(f[v][0], f[v][1]);
	}
}
int top[N], bot[N], dfn[N], nod[N], cnt;
struct mat {
	int a[2][2];
};
const mat I = {{{0,-INF}, {-INF, 0}}};
const mat F0 = {{{0, 0}, {-INF,-INF}}};
mat operator * (const mat & x, const mat & y){
	return {{
			{max(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]), max(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1])},
			{max(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]), max(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1])}
		}
	};
}
struct node {
	mat mul;
	int lson, rson;
} t[N<<2];
#define ls p<<1
#define rs p<<1|1
#define mid ((pl+pr)>>1)
mat getmat(int u){return {{{-INF, g[u][0]}, {g[u][1], g[u][0]}}};}
void up(int p){t[p].mul = t[rs].mul * t[ls].mul;}
void build(int p, int pl, int pr){
	if (pl == pr){
		t[p].mul = getmat(nod[pl]);
		return;
	}
	build(ls, pl, mid);
	build(rs, mid + 1, pr);
	up(p);
}
void dfs2(int u, int tp){
	top[u] = tp;
	bot[u] = u;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	g[u][1] = a[u];
	if (!son[u]) return;
	dfs2(son[u], tp);
	bot[u] = bot[son[u]];
	for (int v : e[u]) if (v != fa[u] && v != son[u]){
		dfs2(v, v);
		g[u][0] += max(f[v][0], f[v][1]);
		g[u][1] += f[v][0];
	}
}
void upd(int p, int pl, int pr, int x){
	if (pl == pr){
		t[p].mul = getmat(nod[pl]);
		return;
	}
	x <= mid ? upd(ls, pl, mid, x) : upd(rs, mid + 1, pr, x);
	up(p);
}
mat query(int p, int pl, int pr, int l, int r){
	if (l <= pl && pr <= r) return t[p].mul;
	if (r <= mid) return query(ls, pl, mid, l, r);
	if (l > mid) return query(rs, mid + 1, pr, l, r);
	return query(rs, mid + 1, pr, l, r) * query(ls, pl, mid, l, r);
}
void updt(int u, int x){
	g[u][1] += x - a[u];
	a[u] = x;
	while (u){
		int tp = top[u], p = fa[tp];
		mat F = F0 * query(1, 1, n, dfn[tp], dfn[bot[u]]);
		int f1 = F.a[0][0], f0 = F.a[0][1];
		upd(1, 1, n, dfn[u]);
		mat nF = F0 * query(1, 1, n, dfn[tp], dfn[bot[u]]);
		int nf1 = nF.a[0][0], nf0 = nF.a[0][1];
		if (p) g[p][0] += max(nf1, nf0) - max(f1, f0), g[p][1] += nf0 - f0;
		u = p;
	}
}
int main(){
	IO >> n >> m;
	rep(i, 1, n) IO >> a[i];
	rep(i, 2, n){
		int u, v;
		IO >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	build(1, 1, n);
	while (m--){
		int u, x;
		IO >> u >> x;
		updt(u, x);
		mat res = F0 * query(1, 1, n, dfn[1], dfn[bot[1]]);
		IO << max(res.a[0][0], res.a[0][1]);
	}
	return 0;
}

```
:::

由于一条重链的深度随 dfs 序递增，线段树维护的时候需要注意矩阵相乘的顺序。  
以及由于需要查询一条重链上面矩阵的乘积，需要求出每一个节点所在重链的链底节点，可以预处理。
### Sol 2
沿用 Sol 1 的做法。

发现所有的查询只需要查询一整条重链的乘积，于是可以对每一条重链开一棵线段树，动态开点即可。  

这样避免了许多无效的更新。

时空复杂度和 Sol 1 相同，但是常数都小了一些。

:::info[卡满复杂度的数据构造]
建立一棵 $\sqrt n$ 个结点的完全二叉树。  
对于每个结点到其儿子的边，我们将其替换成一条长度为 $\sqrt n$ 长度的链。

这样一个节点到根平均会有 $\frac{\log_2 n}{2}$ 个重链，每一个重链的长度至少是 $O(\sqrt n)$ 的，线段树一次操作复杂度是 $O(\log \sqrt n)=O(\log n)$ 的。

这样就被卡到了 $O(\log^2 n)$ 的复杂度。

不过还是可以看出来，常数比直接在全局的线段树上查询要小。

这个数据我自己造了一份，放到了 [U734636](https://www.luogu.com.cn/problem/U734636)。  
为了方便，去掉了强制在线，其他与加强版相同。
:::

此时可能还是过不去，于是需要继续优化一些常数。

可以把矩阵乘法展开，去掉循环。

如果编译器版本比较低，可以给一些函数加上 `inline`，比如矩阵乘法和 `pushup`。

此时可以通过强化版。

:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N = 1e6 + 5, INF = 0x3f3f3f3f;
struct io {
  #define SZ 1<<21
	char buf[SZ], pbuf[SZ];
	char * p1,*p2,*pp;
	io() : p1(buf), p2(buf), pp(pbuf){}
	~io(){fwrite(pbuf, 1, pp - pbuf, stdout);}
	inline char gc(){
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, SZ, stdin);
		return p1 == p2 ? EOF :*p1++;
	}
  #define isdigit(ch) (ch>47&&ch<58)
	template<typename T>inline io & operator >>(T & x){
		x = 0;
		bool neg = 0;
		char ch = gc();
		for (; !isdigit(ch); ch = gc()) if (ch ==  '-') neg = 1;
		if (neg) for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) - (ch ^ 48);
		else for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) + (ch ^ 48);
		return * this;
	}
	inline void push(const char & c){
		if (pp - pbuf == SZ) fwrite(pbuf, 1, SZ, stdout), pp = pbuf;
		*pp++ = c;
	}
	int stk[45], top;
	template<typename T>inline io & operator << (T x){
		if (!x){push('0'); push('\n'); return * this;}
		if (x < 0){push('-'); x =-x;}
		while (x) stk[++top] = x % 10, x /= 10;
		while (top) push(stk[top--] ^ 48);
		push('\n');
		return * this;
	}
} IO;
int n, m;
int a[N];
vector<int> e[N];
int fa[N], sz[N], dep[N], son[N];
int f[N][2], g[N][2];
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	f[u][1] = a[u];
	for (int v : e[u]) if (v != pr){
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
		f[u][1] += f[v][0];
		f[u][0] += max(f[v][0], f[v][1]);
	}
}
int top[N], bot[N], dfn[N], nod[N], cnt;
struct mat {
	int a[2][2];
};
const mat I = {{{0,-INF}, {-INF, 0}}};
const mat E = {{{-INF,-INF}, {-INF,-INF}}};
const mat F0 = {{{0, 0}, {-INF,-INF}}};
inline mat operator * (const mat & x, const mat & y){
	return {{
			{max(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]), max(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1])},
			{max(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]), max(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1])}
		}
	};
}
struct node {
	mat mul;
	int lson, rson;
} t[N<<2];
int rt[N], ct;
#define ls t[p].lson
#define rs t[p].rson
#define mid ((pl+pr)>>1)
inline mat getmat(int u){return {{{-INF, g[u][0]}, {g[u][1], g[u][0]}}};}
inline void up(int p){t[p].mul = t[rs].mul * t[ls].mul;}
void build(int & p, int pl, int pr){
	p = ++ct;
	if (pl == pr){
		t[p].mul = getmat(nod[pl]);
		return;
	}
	build(ls, pl, mid);
	build(rs, mid + 1, pr);
	up(p);
}
void dfs2(int u, int tp){
	top[u] = tp;
	bot[u] = u;
	dfn[u] = ++cnt;
	nod[cnt] = u;
	g[u][1] = a[u];
	if (!son[u]) return;
	dfs2(son[u], tp);
	bot[u] = bot[son[u]];
	for (int v : e[u]) if (v != fa[u] && v != son[u]){
		dfs2(v, v);
		g[u][0] += max(f[v][0], f[v][1]);
		g[u][1] += f[v][0];
	}
}
int stk[20], st;
void upd(int u){
	int p = rt[top[u]], pl = dfn[top[u]], pr = dfn[bot[u]], x = dfn[u];
	while (pl != pr){
		stk[++st] = p;
		x <= mid ? (pr = mid, p = ls) : (pl = mid + 1, p = rs);
	}
	t[p].mul = getmat(u);
	while (st) up(stk[st--]);
}
void updt(int u, int x){
	g[u][1] += x - a[u];
	a[u] = x;
	while (u){
		int tp = top[u], p = fa[tp];
		mat F = F0 * t[rt[tp]].mul;
		int f1 = F.a[0][0], f0 = F.a[0][1];
		upd(u);
		mat nF = F0 * t[rt[tp]].mul;
		int nf1 = nF.a[0][0], nf0 = nF.a[0][1];
		if (p) g[p][0] += max(nf1, nf0) - max(f1, f0), g[p][1] += nf0 - f0;
		u = p;
	}
}
int main(){
	IO >> n >> m;
	rep(i, 1, n) IO >> a[i];
	rep(i, 2, n){
		int u, v;
		IO >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1, 0);
	dfs2(1, 1);
	rep(u, 1, n) if (top[u] == u) build(rt[u], dfn[u], dfn[bot[u]]);
	int ans = 0;
	while (m--){
		int u, x;
		IO >> u >> x;
		u ^= ans;
		updt(u, x);
		mat res = F0 * t[rt[1]].mul;
		ans = max(res.a[0][0], res.a[0][1]);
		IO << ans;
	}
	return 0;
}

```
:::
### Sol 3
使用 Sol 2 的卡常方法，我们可以在一个线段树形成的“树”上描述一次操作的过程。

比如下图为一棵树和它的树链剖分，其中红边是重边，黑边是轻边。  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/a3uda188.webp)

下图是线段树形成的树。  
其中一个线段树叶子上的数字是该位置对应原树上的节点编号。  
重链链顶的轻边用虚线表示。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/mzwy91n9.webp)

考虑操作的过程。

在路径 $u,v$ 上面操作，就需要从 $u,v$ 向上跳，做 $O(\log n)$ 次重链上面的前缀操作，和 $\operatorname{lca}(u,v)$ 所在重链上面的区间操作。

做一次 $[top_u,u]$ 的前缀操作，时间是 $O(d_u)$，其中 $d_u$ 是 $u$ 在维护 $u$ 重链的线段树上的深度，值是 $O(\log len)$。  

做一次区间操作，时间是 $O(h_{top_u})$，其中 $h_{top_u}$ 是 $u$ 所在重链的线段树的高度，值是 $O(\log len)$。

考虑利用这个性质进行优化。

这里介绍一种数据结构，可以 $O(n \log n)$ 预处理，单次 $O(\log n)$ 维护路径操作（这里认为信息合并是 $O(1)$ 的）。
#### 全局平衡二叉树 / Global Balanced Binary Tree (GBBT)
GBBT 是对每个重链开一棵线段树的改进，或者说是静态化的 LCT。

GBBT 的改进在于，对于每一条重链同样使用了二叉树维护，但是二叉树对链上区间根据权值进行划分，做到按照引入中方法连接起来的总体树高是 $O(\log n)$ 的，并可以支持 $O(n \log n)$ 的建树和 $O(\log n)$ 的路径操作。

GBBT 中，一棵重链的二叉树维护这条重链按照深度从小到大排序的所有节点，并且按照权值划分子树。

GBBT 的二叉树可以选择 nodey 和 leafy，两种各有优劣。  

:::info[什么是 nodey 和 leafy]
nodey-tree 的每一个节点维护节点本身的信息和子树的信息，每一个位置对应着一个节点的值和一个区间的值。  
常见的 Treap、Splay 等一般也都是 nodey-tree。

leafy-tree 的每一个非叶子节点代表一个区间，只在叶子节点存值。  
常见的线段树、WBLT 等都是 leafy-tree。
:::

nodey 的好处是空间是 $1$ 倍的，坏处是一次 `pushup` 需要做两次信息合并，并且比较难写。  
leafy 的好处是 `pushup` 只需要做一次合并，而且好写，坏处是空间 $2$ 倍，并且高度也是 $2$ 倍。

综合来看其实 nodey 更优秀一点（时空常数上），但是 leafy 很好写。

如果是特殊的操作（例如路径有一个端点是根），可以写 nodey，代码可以做到比较简洁。  
由于 DDP 的修改比较特殊，nodey 也很好写。 

注：下文中 nodey-tree 指的是维护一条重链的二叉树，GBBT 指全局的二叉树。

在 GBBT 中，一个节点 $u$ 的权值是 $sz_u-sz_{son_u}$，即 $u$ 的轻子树大小和加上 $u$ 本身的大小。  
（这里认为 $sz_0=0$，叶子的重儿子为 $0$。）

对于一条重链，按照权值不断将链划分。  
每次取带权中点作为当前子树的根，然后递归左右的区间作为左右子树，最后得到一棵 nodey-tree。  
这样可以使得子树的权值都在父亲子树权值的一半左右。

下图为引入中图示树的每个节点的权值。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/k7zg9z4c.webp)

下图为这棵树建出来的的 GBBT。

其中实线边代表 nodey-tree 上的边，这里叫做实边；  
虚线边是一条重链的 nodey-tree 的根向链顶父节点对应的节点连的一条边，这里叫作虚边。
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/k50q7njd.webp)

可以证明，如果把这些二叉树按照引入中的方式连接起来，全局的树高是 $O(\log n)$ 的。


::::info[证明]
记 $W_p$ 为当前 nodey-tree 上节点 $p$ 子树中叶子的权值之和。

从这个二叉树上向上跳，如果是跳了一条实边，那么 $W_p$ 会翻倍。  
如果跳了一条虚边，$W_p$ 不会下降。  
:::info[为什么跳虚边权值不会下降]
跳之前的 $W_p$ 是一条重链上的权值之和，其值等于链顶的子树大小。  
$fa_p$ 的权值是 $fa_p$ 的所有轻子树大小之和 $+1$，由于虚边对应轻边，所以 $p$ 是 $fa_p$ 的轻儿子，也就有 $fa_p$ 的权值 $\geq W_p+1$，所以权值不降。
:::
由于一个 nodey-tree 点的 $W_p$ 最多是 $n$（根所在重链的 nodey-tree 的根），那么经过的实边最多会有 $O(\log n)$ 条。  
又由于轻边的性质，虚边最多有 $O(\log n)$ 条。

所以这棵树的高度是 $O(\log n)$ 的。
::::

这里给出建树的实现和解释。
##### 预处理
```cpp
vector<int> e[N];
int fa[N], sz[N], dep[N], son[N];
int f[N][2];
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	f[u][1] = a[u];
	for (int v : e[u]) if (v != pr){
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
		f[u][1] += f[v][0];
		f[u][0] += max(f[v][0], f[v][1]);
	}
}
```
和重链剖分一致，不多介绍。   
预处理的 dp 可以在这里计算。  
##### 建树
```cpp
struct mat {
	int a[2][2];
};
const mat I = {{{0,-INF}, {-INF, 0}}};
//单位矩阵
inline mat operator * (const mat & x, const mat & y){
	return {{
			{max(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]), max(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1])},
			{max(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]), max(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1])}
		}
	};
}
//使用了矩乘展开以减小常数
struct node {
	int ls, rs, pr;
	//左右儿子和父节点
	mat val, mul;
	//该节点的矩阵和 nodey-tree 的子树乘积
} t[N];
#define lc t[p].ls
#define rc t[p].rs
inline void up(int p){t[p].mul = rc || lc ? t[rc].mul * t[p].val * t[lc].mul : t[p].val;}//pushup需要计算节点本身的值和左右子树的值
//pushup 特判叶子节点可以减小常数
//同样需要注意矩阵相乘的顺序
```
这部分用来存 GBBT，需要注意如果写的是 leafy-tree 需要两倍空间。

建树时，从根开始 dfs，先对 $u$ 重链上所有节点的轻儿子递归建树，再把 $u$ 的重链拿出来建树。  
同时需要计算出 $u$ 重链上的信息。

```cpp
int dfs2(int u){//需要处理轻儿子对 dp 的贡献，这里直接在节点的矩阵上面修改
	for (int x = u; x; x = son[x]) t[x].val.a[1][0] = a[x], t[x].val.a[0][0] =-INF;
	for (int x = u; x; x = son[x]) for (int y : e[x]) if (y != fa[x] && y != son[x]){
		t[dfs2(y)].pr = x;
		t[x].val.a[0][1] = t[x].val.a[1][1] += max(f[y][0], f[y][1]);
		t[x].val.a[1][0] += f[y][0];
	}
	cnt = 0;
	for (int x = u; x; x = son[x]) nod[++cnt] = x;
	nod[cnt + 1] = 0;
	return build(1, cnt);
}
```

其中 `build(l,r)` 用于建出 $[nod_l , nod_r]$ 这一段链的二叉树，返回根节点的编号。

下面是 `build(l,r)` 的实现。
```cpp
int build(int l, int r){
	if (l > r) return 0;  //非法区间返回空节点
	int L = l, R = r;
	while (L < R){
		int mid = (L + R) >> 1;
		if (2 * (sz[nod[l]] - sz[nod[mid + 1]]) < sz[nod[l]] - sz[nod[r + 1]]) L = mid + 1; //[l,mid] 权值不足总权值一半
		else R = mid;
	}
	int x = L, p = nod[x];
	lc = build(l, x - 1), rc = build(x + 1, r);  //递归建树
	if (lc) t[lc].pr = p;  //需要注意尽量不要修改 t[0] 的值，以防出错
	if (rc) t[rc].pr = p;
	up(p);
	return p;
}
```
注意二分的写法，由于一个结点的权值是 $sz_u-sz_{son_u}$，所以 $sz_{nod_i}$ 其实是重链上权值的后缀和。   
全局数组 `sz[0]` 被初始化为 $0$，所以可以重置 `nod[cnt+1]=0`。  
这里 `t[]` 的下标就是树上对应节点的编号，可以简化一点代码。

##### 修改
```cpp
inline void get(int & x, int & y, const mat & ma){
	x = max(ma.a[0][0], ma.a[1][0]);
	y = max(ma.a[0][1], ma.a[1][1]);
}
//x,y 分别为初始状态矩阵与 ma 相乘结果矩阵 M 的 M[0][0] 和 M[0][1]
void updt(int u, int x){//这里记录父节点可以直接一直向上跳直到跳到全局的根，实现会简单很多
	t[u].val.a[1][0] += x - a[u];
	//更新 u 的转移矩阵
	a[u] = x;
	//更新 a[u]
	while (u){
		int p = t[u].pr;
		//p 为 u 在 GBBT 上的父亲
		if (p && lc != u && rc != u){//向上跳了一条轻边，需要更新父节点的值
			int f1, f0, nf1, nf0;
			get(f1, f0, t[u].mul);  //旧的贡献值
			up(u);  //更新 u
			get(nf1, nf0, t[u].mul);  //新的贡献值
			int d0 = max(nf1, nf0) - max(f1, f0), d1 = nf0 - f0;
			t[p].val.a[0][1] = t[p].val.a[1][1] += d0;
			t[p].val.a[1][0] += d1;
			//更新 p 的转移矩阵
		}
		else up(u);  //更新信息
		u = p;
	}
}
```
##### Complexity 
建议先阅读关于树高的证明。
###### 建树
如果设 $len$ 是当前区间的长度，$k$ 是左区间的长度，那么有 $T(len)=O(\log len)+T(k-1)+T(len-k)$。  
由于 $k$ 的值没有保证，但是 $W_p$ 是减半的，所以最多只会递归 $O(\log n)$ 层。

记每一层的若干个区间长度是 $L_i$。  
那么一层的复杂度就是 $O(\sum \log L_i) \leq O(len)$。  
所以建立一条重链的 nodey-tree 是 $O(len \log n)$ 的。
###### 修改
显然只会修改 $u$ 到 GBBT 根路径上面所有的点，所以复杂度是 $u$ 在 GBBT 上面的深度，和树高 $h$ 相关，为 $O(a^3h)$。

由于已经证明了 $h \sim O(\log n)$，所以修改是 $O(a^3 \log n)$ 的。

综上，该做法的复杂度是时间 $O(a^3(n+m)\log n)$，空间 $O(na^2)$ 的。

##### Code
以下给出完整代码。

:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
struct io {
  #define SZ 1<<21
	char buf[SZ], pbuf[SZ];
	char * p1,*p2,*pp;
	io() : p1(buf), p2(buf), pp(pbuf){}
	~io(){fwrite(pbuf, 1, pp - pbuf, stdout);}
	inline char gc(){
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, SZ, stdin);
		return p1 == p2 ? EOF :*p1++;
	}
  #define isdigit(ch) (ch>47&&ch<58)
	template<typename T>inline io & operator >>(T & x){
		x = 0;
		bool neg = 0;
		char ch = gc();
		for (; !isdigit(ch); ch = gc()) if (ch ==  '-') neg = 1;
		if (neg) for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) - (ch ^ 48);
		else for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) + (ch ^ 48);
		return * this;
	}
	inline void push(const char & c){
		if (pp - pbuf == SZ) fwrite(pbuf, 1, SZ, stdout), pp = pbuf;
		*pp++ = c;
	}
	int stk[45], top;
	template<typename T>inline io & operator << (T x){
		if (!x){push('0'); push('\n'); return * this;}
		if (x < 0){push('-'); x =-x;}
		while (x) stk[++top] = x % 10, x /= 10;
		while (top) push(stk[top--] ^ 48);
		push('\n');
		return * this;
	}
} IO;
const int N = 1e6 + 5, INF = 0x3f3f3f3f;
int n, m;
int a[N];
vector<int> e[N];
int fa[N], sz[N], dep[N], son[N];
int f[N][2];
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	f[u][1] = a[u];
	for (int v : e[u]) if (v != pr){
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
		f[u][1] += f[v][0];
		f[u][0] += max(f[v][0], f[v][1]);
	}
}
struct mat {
	int a[2][2];
};
const mat I = {{{0,-INF}, {-INF, 0}}};
//单位矩阵
inline mat operator * (const mat & x, const mat & y){
	return {{
			{max(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]), max(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1])},
			{max(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]), max(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1])}
		}
	};
}
//使用了矩乘展开以减小常数
struct node {
	int ls, rs, pr;
	//左右儿子和父节点
	mat val, mul;
	//该节点的矩阵和 nodey-tree 的子树乘积
} t[N];
#define lc t[p].ls
#define rc t[p].rs
inline void up(int p){t[p].mul = rc || lc ? t[rc].mul * t[p].val * t[lc].mul : t[p].val;}//pushup需要计算节点本身的值和左右子树的值
//pushup 特判叶子节点可以减小常数
//同样需要注意矩阵相乘的顺序
int nod[N], cnt;
//nod 用来存当前重链上深度从小到大的所有节点
int build(int l, int r){
	if (l > r) return 0;  //非法区间返回空节点
	int L = l, R = r;
	while (L < R){
		int mid = (L + R) >> 1;
		if (2 * (sz[nod[l]] - sz[nod[mid + 1]]) < sz[nod[l]] - sz[nod[r + 1]]) L = mid + 1; //[l,mid] 权值不足总权值一半
		else R = mid;
	}
	int x = L, p = nod[x];
	lc = build(l, x - 1), rc = build(x + 1, r);  //递归建树
	if (lc) t[lc].pr = p;  //需要注意尽量不要修改 t[0] 的值，以防出错
	if (rc) t[rc].pr = p;
	up(p);
	return p;
}
int dfs2(int u){//需要处理轻儿子对 dp 的贡献，这里直接在节点的矩阵上面修改
	for (int x = u; x; x = son[x]) t[x].val.a[1][0] = a[x], t[x].val.a[0][0] =-INF;
	for (int x = u; x; x = son[x]) for (int y : e[x]) if (y != fa[x] && y != son[x]){
		t[dfs2(y)].pr = x;
		t[x].val.a[0][1] = t[x].val.a[1][1] += max(f[y][0], f[y][1]);
		t[x].val.a[1][0] += f[y][0];
	}
	cnt = 0;
	for (int x = u; x; x = son[x]) nod[++cnt] = x;
	nod[cnt + 1] = 0;
	return build(1, cnt);
}
inline void get(int & x, int & y, const mat & ma){
	x = max(ma.a[0][0], ma.a[1][0]);
	y = max(ma.a[0][1], ma.a[1][1]);
}
//x,y 分别为初始状态矩阵与 ma 相乘结果矩阵 M 的 M[0][0] 和 M[0][1]
void updt(int u, int x){//这里记录父节点可以直接一直向上跳直到跳到全局的根，实现会简单很多
	t[u].val.a[1][0] += x - a[u];
	//更新 u 的转移矩阵
	a[u] = x;
	//更新 a[u]
	while (u){
		int p = t[u].pr;
		//p 为 u 在 GBBT 上的父亲
		if (p && lc != u && rc != u){//向上跳了一条轻边，需要更新父节点的值
			int f1, f0, nf1, nf0;
			get(f1, f0, t[u].mul);  //旧的贡献值
			up(u);  //更新 u
			get(nf1, nf0, t[u].mul);  //新的贡献值
			int d0 = max(nf1, nf0) - max(f1, f0), d1 = nf0 - f0;
			t[p].val.a[0][1] = t[p].val.a[1][1] += d0;
			t[p].val.a[1][0] += d1;
			//更新 p 的转移矩阵
		}
		else up(u);  //更新信息
		u = p;
	}
}
int main(){
	IO >> n >> m;
	rep(i, 1, n) IO >> a[i];
	rep(i, 2, n){
		int u, v;
		IO >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1, 0);
	t[0].mul = I;
	int rt = dfs2(1);
	int ans = 0;
	while (m--){
		int u, x;
		IO >> u >> x;
		u ^= ans;
		updt(u, x);
		int f1, f0;
		get(f1, f0, t[rt].mul);
		ans = max(f1, f0);
		IO << ans;
	}
	return 0;
}

```
:::

这里也给出 leafy-tree 写法，并附有注释。
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
struct io {
  #define SZ 1<<21
	char buf[SZ], pbuf[SZ];
	char * p1,*p2,*pp;
	io() : p1(buf), p2(buf), pp(pbuf){}
	~io(){fwrite(pbuf, 1, pp - pbuf, stdout);}
	inline char gc(){
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, SZ, stdin);
		return p1 == p2 ? EOF :*p1++;
	}
  #define isdigit(ch) (ch>47&&ch<58)
	template<typename T>inline io & operator >>(T & x){
		x = 0;
		bool neg = 0;
		char ch = gc();
		for (; !isdigit(ch); ch = gc()) if (ch ==  '-') neg = 1;
		if (neg) for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) - (ch ^ 48);
		else for (; isdigit(ch); ch = gc()) x = (x << 1) + (x << 3) + (ch ^ 48);
		return * this;
	}
	inline void push(const char & c){
		if (pp - pbuf == SZ) fwrite(pbuf, 1, SZ, stdout), pp = pbuf;
		*pp++ = c;
	}
	int stk[45], top;
	template<typename T>inline io & operator << (T x){
		if (!x){push('0'); push('\n'); return * this;}
		if (x < 0){push('-'); x =-x;}
		while (x) stk[++top] = x % 10, x /= 10;
		while (top) push(stk[top--] ^ 48);
		push('\n');
		return * this;
	}
} IO;
const int N = 1e6 + 5, INF = 0x3f3f3f3f;
int n, m;
int a[N];
vector<int> e[N];
int fa[N], sz[N], dep[N], son[N];
int f[N][2], g[N][2];
void dfs1(int u, int pr){
	fa[u] = pr;
	sz[u] = 1;
	dep[u] = dep[pr] + 1;
	f[u][1] = a[u];
	for (int v : e[u]) if (v != pr){
		dfs1(v, u);
		sz[u] += sz[v];
		if (sz[son[u]] < sz[v]) son[u] = v;
		f[u][1] += f[v][0];
		f[u][0] += max(f[v][0], f[v][1]);
	}
}
struct mat {
	int a[2][2];
};
const mat I = {{{0,-INF}, {-INF, 0}}};
//单位矩阵
inline mat operator * (const mat & x, const mat & y){
	return {{
			{max(x.a[0][0] + y.a[0][0], x.a[0][1] + y.a[1][0]), max(x.a[0][0] + y.a[0][1], x.a[0][1] + y.a[1][1])},
			{max(x.a[1][0] + y.a[0][0], x.a[1][1] + y.a[1][0]), max(x.a[1][0] + y.a[0][1], x.a[1][1] + y.a[1][1])}
		}
	};
}
//使用了矩乘展开以减小常数
struct node {
	int ls, rs, pr;
	//左右儿子和父节点
	mat mul;
	//leafy-tree 的子树乘积
} t[N<<1];
int tot;
// GBBT 的叶子编号为节点编号，新增节点编号由 tot 记录
#define lc t[p].ls
#define rc t[p].rs
inline mat getmat(int u){return {{{-INF, g[u][0]}, {g[u][1], g[u][0]}}};}
inline void up(int p){t[p].mul = rc || lc ? t[rc].mul * t[lc].mul : getmat(p);}//需要特判 p 是否为叶子
int nod[N], cnt;
int build(int l, int r){
	if (l == r){
		int p = nod[l];
		t[p].mul = getmat(p);
		return p;
	}
	int L = l, R = r;
	while (L < R){
		int mid = (L + R) >> 1;
		if (2 * (sz[nod[l]] - sz[nod[mid + 1]]) < sz[nod[l]] - sz[nod[r + 1]]) L = mid + 1;
		else R = mid;
	}
	if (L == r)--L;
	int x = L, p = ++tot;
	lc = build(l, x), rc = build(x + 1, r);
	if (lc) t[lc].pr = p;
	if (rc) t[rc].pr = p;
	up(p);
	return p;
}
int dfs2(int u){
	for (int x = u; x; x = son[x]) g[x][1] = a[x];
	for (int x = u; x; x = son[x]) for (int y : e[x]) if (y != fa[x] && y != son[x]){
		t[dfs2(y)].pr = x;
		g[x][0] += max(f[y][0], f[y][1]);
		g[x][1] += f[y][0];
	}
	cnt = 0;
	for (int x = u; x; x = son[x]) nod[++cnt] = x;
	nod[cnt + 1] = 0;
	return build(1, cnt);
}
inline void get(int & x, int & y, const mat & ma){
	x = max(ma.a[0][0], ma.a[1][0]);
	y = max(ma.a[0][1], ma.a[1][1]);
}
//x,y 分别为初始状态矩阵与 ma 相乘结果矩阵 M 的 M[0][0] 和 M[0][1]，写这个函数是为了减少常数
void updt(int u, int x){//这里记录父节点可以直接一直向上跳直到跳到全局的根，实现会简单很多
	g[u][1] += x - a[u];
	//更新 u 的转移矩阵
	a[u] = x;
	//更新 a[u]
	while (u){
		int p = t[u].pr;
		//p 为 u 在 GBBT 上的父亲
		if (p && lc != u && rc != u){//向上跳了一条轻边，需要更新父节点的值
			int f1, f0, nf1, nf0;
			get(f1, f0, t[u].mul);  //旧的贡献值
			up(u);  //更新 u
			get(nf1, nf0, t[u].mul);  //新的贡献值
			g[p][0] += max(nf1, nf0) - max(f1, f0), g[p][1] += nf0 - f0;  //更新 p 的转移矩阵
		}
		else up(u);  //更新信息
		u = p;
	}
}
int getht(int u){
	int h = 0;
	for (; u; u = t[u].pr)++h;
	return h;
}
int main(){
	IO >> n >> m;
	rep(i, 1, n) IO >> a[i];
	rep(i, 2, n){
		int u, v;
		IO >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1, 0);
	t[0].mul = I;
	tot = n;
	int rt = dfs2(1);
	int ans = 0;
	while (m--){
		int u, x;
		IO >> u >> x;
		u ^= ans;
		updt(u, x);
		int f1, f0;
		get(f1, f0, t[rt].mul);
		ans = max(f1, f0);
		IO << ans;
	}
	return 0;
}
```
:::
