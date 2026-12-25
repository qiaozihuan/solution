:::info[题目基本信息]

**省选/NOI-**

**考察：组合推导，树形DP**

给你一颗树，有 $ n $ 个内部节点和 $ m $ 个叶子节点，并将叶子节点依次标号为 $ n,n+1,\dots ,n+m-1 $。叶子节点的权值已给出，值域为 $ \{ 0,1\}$，内部节点权值唯一当且仅当权值为 $ 1 $ 的节点个数不小于节点的所选的阈值 $ a $，$ a $ 在一到节点度数之间。求根节点权值为 $ 1 $ 的方案数，对 $ 1000002022 $ 取模。

有 $ q $ 次操作，给出 $ l,r $，将标号在这之间的叶子节点权值反转并求出上述方案数。

**数据范围：**

$1\le n,m,q\le 10^5$

根节点为 $0$。
:::
**推导方法一：**

发现选阈值的的总方案数是好求的，于是考虑求每个节点的限制在总方案数中的权值，也可以理解为**节点满足这个限制的概率**。

设 $ f_u $ 为节点 $ u $ 的权值为 $ 1 $ 的方案数。

令 $ \mathrm{son}(u) $ 表示节点 $ u $ 儿子的集合，$ s_u $ 为这个集合的大小。

记 $ g_{u,i} $ 表示 $ u $ 节点有 $ i $ 个儿子为 $ 1 $ 的概率，则当 $ u $ 的阈值小于等于 $ i $ 时，$ u $ 的权值为 $ 1 $。由于 $ u $ 选择阈值是均匀的，有：
$$\begin{aligned}f_u&=\sum_{i=1}^{s_u} \frac{i}{s_u}\cdot g_{u,i}\\&=\frac{1}{s_u}\sum_{i=1}^{s_u} i\cdot g_{u,i}\\\end{aligned}$$
令随机变量 $ X_u $ 表示 $ u $ 子节点中 $ 1 $ 的数量，发现 $ \sum_{i=1}^{s_u} i\cdot g_{u,i} $，可以表示 $ X_u $ 的期望，且根据期望的线性性，令随机变量 $ x_v $ 表示 $ v $ 是否为一，则 $ E[X_u]=\sum_{v\in \mathrm{son}(u)} E[x_v]=\sum_{v\in \mathrm{son}(u)} f_v $，因为 $ x_v $ 的值只有 $0,1$。

于是 $ \sum_{i=1}^{s_u} i\cdot g_{u,i}=\sum_{v\in \mathrm{son}(u)} f_v $，得：
$$\boxed{f_u=\frac{1}{s_u}\sum_{v\in \mathrm{son}(u)} f_v}$$
注意到，$ f_v $ 对 $ f_u $ 的贡献是线性的，所以叶子节点 $ w $ 对 $ f_0 $ 的贡献形如 $ \prod_{v\in \mathrm{path}(w,0)} \frac{1}{s_v} $，其中 $ \mathrm{path}(w,0) $ 表示 $ w $ 到 $ 0 $ 路径上节点的集合。于是每个叶子节点对根节点的贡献是独立的，可以用线段树维护。

最后，发现模数不是质数，于是考虑直接维护叶子贡献的方案数，为 $ \prod_{v\notin \mathrm{path}(w,0)} s_v $ 可以用树形DP预处理。

第一遍 dfs 时：

令 $ \mathrm{prod}_u = \prod_{v\in \mathrm{sub}(u)} s_v $，其中 $ \mathrm{sub}(u) $ 表示 $ u $ 子树中节点的集合。有转移 $ \mathrm{prod}_u=s_u\cdot \prod_{v\in \mathrm{son}(u)} \mathrm{prod}_v $。

第二遍 dfs 时：

令 $ \mathrm{coef}_u $ 表示在 $ u $ 父亲方向的节点扣掉 $ \mathrm{path}(u,0) $ 的节点后剩下节点度数的乘积。转移为 $ \mathrm{coef}_v=\mathrm{coef}_u\cdot \prod_{w\in \complement_{\mathrm{son}(u)}u} \mathrm{prod}_w $，可以用前缀后缀积辅助转移。

**推导方法二：**

沿用上面的定义，节点 $ u $ 是 $ 1 $ 的方案数为 $ f_u=\sum_{i=1}^{s_u} i\cdot g_{u,i} $。

考虑组合意义后发现，乘 $ i $ 的系数等价于从已经有 $ i $ 个儿子里面再顷定一个儿子的方案数。

那么枚举 $ u $ 的哪个儿子被顷定，可以得到： 
$$\begin{aligned}f_u&=\sum_{v\in \mathrm{son}(u)}f_v\cdot \prod_{w\in \complement_{\mathrm{sub}(u)}\{u\cup\mathrm{sub}(v)\}} s_w\\\end{aligned}$$
然后发现一个叶子结点为一的贡献形如 $ \prod_{v\in \mathrm{path}(w,0)} \frac{1}{s_v} $ 于是和方法一一样维护就行了。

~~组合意义天地灭~~

---

空间复杂度：$ \mathrm{O}(n+m+q\log m) $；

时间复杂度：$ \mathrm{O}(n+m) $。

:::info[Code]
```cpp

// Problem: P8493 [IOI 2022] 数字电路
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P8493
// Memory Limit: 2048 MB
// Time Limit: 2000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h> 
#define pb push_back 
#define int long long 
using namespace std;

const int N = 2e5 + 5;
const int mod = 1000002022;

int n,m,q,pre[N],suf[N],s[N],prod[N],coef[N],a[N];
vector<int> G[N];

struct SGT{
	#define lc ((u) << 1)
	#define rc ((u) << 1 | 1)
	int val1[N << 2],val0[N << 2],tg[N << 2];
	void pushup(int u){
		val1[u] = (val1[lc] + val1[rc]) % mod;
		val0[u] = (val0[lc] + val0[rc]) % mod;
	}void pushdown(int u){
		swap(val1[lc],val0[lc]);
		swap(val1[rc],val0[rc]);
		tg[lc] ^= 1,tg[rc] ^= 1,tg[u] = 0;
	}void build(int u,int l,int r){
		if (l == r) return (a[l] ? val1[u] = coef[l + n - 1] : val0[u] = coef[l + n - 1]),void();
		int mid = (l + r) >> 1;		
		build(lc,l,mid);build(rc,mid + 1,r);
		pushup(u);
	}void modify(int u,int l,int r,int L,int R){
		if (L <= l && r <= R){
			swap(val1[u],val0[u]);
			tg[u] ^= 1;return;
		}if (tg[u]) pushdown(u);
		int mid = (l + r) >> 1;
		if (L <= mid) modify(lc,l,mid,L,R);
		if (R > mid) modify(rc,mid + 1,r,L,R);
		pushup(u);
	}
}T;

void dfs1(int u){
	prod[u] = 1;
	for (auto v : G[u]){
		dfs1(v);++s[u];
		prod[u] = prod[u] * prod[v] % mod;
	}if (s[u]) prod[u] = prod[u] * s[u] % mod;
}

void dfs2(int u){
	if (G[u].empty()) return;
	for (int i = 0;i < G[u].size();++i) pre[i + 1] = suf[i + 1] = prod[G[u][i]];
	pre[0] = suf[G[u].size() + 1] = 1;
	for (int i = 0;i < G[u].size();++i) pre[i + 1] = pre[i] * pre[i + 1] % mod;
	for (int i = G[u].size();i;--i) suf[i] = suf[i + 1] * suf[i] % mod;
	for (int i = 0;i < G[u].size();++i){
		int v = G[u][i];
		coef[v] = coef[u] * pre[i] % mod * suf[i + 2] % mod;
	}for (auto v : G[u]) dfs2(v);
}

void init(signed NN,signed MM,vector<signed> P,vector<signed> A){
	n = NN,m = MM;
	for (int i = 1;i < n + m;++i) G[P[i]].pb(i);
	for (int i = 0;i < m;++i) a[i + 1] = A[i];
	dfs1(0);
	coef[0] = 1;dfs2(0);
	T.build(1,1,m);
}

signed count_ways(signed L,signed R){
	L = L - n + 1,R = R - n + 1;
	T.modify(1,1,m,L,R);
	return T.val1[1];
}

```
:::
