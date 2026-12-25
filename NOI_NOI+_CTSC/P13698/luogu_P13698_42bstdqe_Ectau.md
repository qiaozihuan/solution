::::info[题面]{open}
小 H 给了你一棵树，点有点权。有一个初始为空的 $D$ 序列，要求支持以下三种操作：

- `1 x y k` 把 $x$ 到 $y$ 的简单路径上的点的点权插入 $D$ 序列 $k$ 次。

- `2` 查询 $D$ 序列的中位数。

- `3` 将 $D$ 序列复制一份插入原 $D$ 序列。

一个序列的中位数定义如下：

设 $D$ 序列长度为 $n$，则中位数为 $D$ 中第 $\left \lceil\frac{n}{2}\right \rceil$ 小的数。

对于每次操作后，都保证 $D$ 序列长度小于 $10^{18}$。

对于所有数据，满足，$1\le k \le 10^3$，$\forall i\in[1,n]$，$1\le a_i\le10^{9}$。
::::

下文的一些定义：
+ 点权：题面中的 $a_i$。
+ 频率：一个点的点权被插入 $D$ 的次数。
+ 查询的点：操作 `2` 查询到的点。这一次操作 `2` 的答案是这个点的点权。

提供一种不用括号序的做法。

首先，中位数肯定是一个点的点权。维护一个点的点权被加入到 $D$ 的次数，下文记点权被加入到 $D$ 的次数为“频率”。

操作 `1` 转化成将 $x$ 到 $y$ 路径上的点的频率 $+k$，操作 `2` 转化为查询序列 $D$ 的第 $\left \lceil\frac{n}{2}\right \rceil$ 小的数（$n$ 为序列 $D$ 的长度），操作 `3` 转化成所有点的频率 $\times 2$。

但是全局频率 $\times 2$ 并不好实现。注意到每个点的频率 $\times 2$ 后，中位数不变，所以可以将询问离线下来，然后每一次 `1` 操作的 $k$ 乘上 $2^x$，$x$ 为执行这次操作 `1` 后操作 `3` 的次数。

这一步可以倒序遍历查询，用一个变量 $tmp$ 维护 $2^x$。遍历到操作 `1` 时，$k\leftarrow k \times tmp$；遍历到操作 `3` 时，$tmp \leftarrow tmp \times 2$。这样可以把不好实现的操作 `3` 转换掉。

（悄悄说一句，其实官方题解的代码对这里的处理方式是可以被 hack 的，方法是 $D$ 为空时做很多的操作 `3`，从而使题解里的 `nw` 溢出。我的做法里就算 `tmp` 溢出了也不会对操作 `1` 产生影响。）

现在只需要实现：

操作 `1`：将 $x$ 到 $y$ 路径上的点的频率 $+k$。（此处的 $k$ 是转化后的）

操作 `2`：查询序列 $D$ 的第 $\left \lceil\frac{n}{2}\right \rceil$ 小的数（$n$ 为序列 $D$ 的长度）

考虑分块。令块长为 $q$，第 $i$ 块维护点权第 $x \in [iq,(i+1)q)$ 小的点的频率之和。（此处的 $i$ 和排名都是 0-index 的，点权相等但是点不同的视作排名不同）

这样可以在 $O(\frac{n}{q})$ 的时间内把操作 `2` 的答案限制在 $q$ 种之中。块内再暴力查询，块内查询的复杂度为 $O(q \times 单点查询的复杂度)$。

::::info[查询的具体方法]{open}

具体的，在查询答案在哪一块时，如果当前块的频率大于查询的排名（1-index，初始为 $\left \lceil\frac{n}{2}\right \rceil$），说明查询的点不在这一块里，查询的排名 $\leftarrow$ 查询的排名 - 当前块的频率；否则查询的数在当前块里。

维护树上每一个点的频率。查询的点的点权排名 $\in [iq,(i+1)q)$。类似上文中查询答案在哪一块的过程，如果查询的排名大于当前点的频率，查询的排名 $\leftarrow$ 查询的排名 - 当前点的频率；否则这次操作 `2` 的结果就是当前点的点权，输出。

::::

那么还需要维护**每一块的频率之和**和**每一个点的频率**。

对于每一块的频率之和，可以对于树上的每个点，初始化这个点到根节点 $1$ 的路径上，每一块的频率之和。（对应代码中的 `bls`）这一初始化的时间复杂度为 $O(\frac{n^2}{q})$。

增加一条 $u$ 到 $v$ 之间的路径后，这条路径的贡献是 ($u$ 到 $1$ 的路径的贡献 + $v$ 到 $1$ 的路径的贡献 - $\operatorname{lca}(u,v)$ 到 $1$ 的路径的贡献 - $\operatorname{fa}(\operatorname{lca}(u,v))$ 到 $1$ 的路径的贡献)。这一部分的更新时间复杂度为 $O(\frac{n}{q})$。

对于每一个点的频率，可以树链剖分 + 一个支持区间加和单点查询的数据结构。可以选择线段树或树状数组。树状数组的码量和常数更小，这里采用的是树状数组。单次更新和查找都是 $O(\log n)$。更新每一块的频率之和所用的 $\operatorname{lca}(u,v)$ 可以在树剖时顺带求出。

所以，操作 `1` 时，更新**每一块的频率之和**和**每一个点的频率**，时间复杂度分别是 $O(\frac{n}{q})$ 和 $O(\log n)$。操作 `2` 时，先把答案限制在一块里，块内再暴力查询，块内查询的复杂度为 $O(\frac{n}{q} + q \log n)$。$q$ 取 $\sqrt{\frac{n}{\log n}}$ 时最优。我赛时的做法中 $q$ 取 $\sqrt{n}$，时间复杂度为 $O(m\sqrt{n}\log n)$，可以通过此题赛时的数据。

下面是赛时代码。代码写的像石山。

::::warning[石山警告]
```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<vector>
using namespace std;

const int N=1e5+5;
const int Q=320;

int a[N];
int b[N];
int rk[N];
int idd[N];
vector<int> g[N];

int siz[N],dep[N];
int fa[N],son[N],top[N];
int dfn[N];
int cnt=1;

void dfs1(int u,int fath){
	fa[u]=fath;
	siz[u]=1;
	dep[u]=dep[fath]+1;
	son[u]=0;
	for(int v :g[u]){
		if(v==fath) continue;
		dfs1(v,u);
		if(son[u]==0 || siz[v]>siz[son[u]]) son[u]=v;
	}
}

void dfs2(int u,int topx){
	dfn[u]=cnt++;
	top[u]=topx;
	if(son[u]==0) return;
	dfs2(son[u],topx);
	for(int v : g[u]){
		if(v==fa[u] || v==son[u]) continue;
		dfs2(v,v);
	}
}

int n;

inline int lowbit(int x){
	return x&(-x);
}
struct BIT{
	long long arr[N];
	void upd(int x,long long add){
		while(x<=n){
			arr[x]+=add;
			x+=lowbit(x);
		}
	}
	long long qry(int x){
		long long ret=0;
		while(x){
			ret+=arr[x];
			x-=lowbit(x);
		}
		return ret;
	}
};
BIT segtree;

inline void update(int l,int r,long long add){
	segtree.upd(l,add);
	if(r!=n) segtree.upd(r+1,-add);
}
inline long long query(int pos){
	return segtree.qry(pos); 
}

struct Query{
	int op,x,y;
	long long k;
}que[N];

struct BlockSum{
	long long a[Q];
};
int q,block;

BlockSum bls[N];

void dfs3(int u){
	bls[u].a[rk[u]/q]++;
	for(int v : g[u]){
		if(v==fa[u]) continue;
		bls[v]=bls[u];
		dfs3(v);
	}
}

int updline(int x,int y,long long add){
	while(top[x]!=top[y]){
		if(dep[top[x]] < dep[top[y]]) swap(x,y);
		update(dfn[top[x]],dfn[x],add);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	update(dfn[x],dfn[y],add);
	return x;
}

BlockSum tot;

bool cmp_id(int i,int j){
	return a[i]<a[j];
}

signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",a+i);
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	for(int i=0;i<n;i++) idd[i]=i+1;
	sort(idd,idd+n,cmp_id);
	for(int i=1;i<=n;i++){
		rk[idd[i]]=i;
	}
	q=sqrt(n);
	block=n/q;if(n%q) block++;
	for(int i=0;i<n-1;i++){
		int u,v;
		scanf("%d%d",&u,&v);
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1,1);
	int m;
	scanf("%d",&m);
	for(int i=0;i<m;i++){
		scanf("%d",&que[i].op);
		if(que[i].op==1) scanf("%d%d%lld",&que[i].x,&que[i].y,&que[i].k);
	}
	long long mul=1;
	for(int i=m-1;i>=0;i--){
		if(que[i].op==3) mul*=2;
		else if(que[i].op==1) que[i].k*=mul; 
	}
	dfs3(1);
	long long sum=0;
	for(int i=0;i<m;i++){
		if(que[i].op==1){
			int x=que[i].x,y=que[i].y;
			int lca=updline(x,y,que[i].k);
			sum+=(dep[x]+dep[y]-2*dep[lca]+1)*que[i].k;
			for(int j=0;j<block;j++){
				tot.a[j]+=que[i].k*(bls[x].a[j]+bls[y].a[j]-bls[lca].a[j]-bls[fa[lca]].a[j]);
			}
		}
		else if(que[i].op==2){
			long long mid=(sum+1)/2;
			int cur=0;
			for(int i=0;i<block;i++){
				if(tot.a[i]<mid){
					mid-=tot.a[i];
				}
				else{
					cur=i;
					break;
				}
			}
			for(int i=cur*q;i<(cur+1)*q;i++){
				long long si=query(dfn[idd[i]]);
				if(si<mid) mid-=si;
				else{
					printf("%d\n",b[i+1]);
					break;
				}
			}
		}
	}
	return 0;
}
```
::::
