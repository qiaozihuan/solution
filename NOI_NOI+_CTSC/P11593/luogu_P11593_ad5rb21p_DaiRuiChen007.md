[Problem Link](https://www.luogu.com.cn/problem/P11593)

**题目大意**

> 给定 $n\times m$ 网格，初始每个格子上有一个金币，你每次可以捡起所在网格的金币，要求你身上的金币数量加上当前格子 $(i,j)$ 的金币数量 $\le a_{i,j}$，你要从网格的边界走到边界，最大化捡起的金币数。
>
> 数据范围：$n\times m\le 2\times 10^5$。

**思路分析**

先假设当前格子的金币数量恒为 $1$，相当于每次只能经过 $a_{i,j}>x$ 的点，直到捡起下一个金币。

建立 Kruskal 重构树，但这个过程中我们可以走到的点集不断缩小，难以刻画。

可以先二分答案 $k$，然后时光倒流，那么枚举终点 $u$，我们每次能走到的点集严格扩大。

枚举 $x$，求出 $u$ 权值 $>x$ 的最远祖先 $v$，判断 $v$ 子树大小是否 $\ge k-x+1$ 即可。

容易发现如果 $v$ 是 $u$ 的祖先，那么对答案的限制就是 $k\le siz_v+w_v-1$，其中 $w_v$  是能取到 $v$ 的最小 $x$，即 $u\to v$ 路径上一个点的点权，要求 $a_v\ne w_v$。

那么我们对每个 $v$ 处理出对 $k$ 的限制，然后每个 $u$ 的答案就是祖先最小值，处理这个过程是线性的。

现在我们还要考虑取走金币后限制会减小，倒流来看就是 $a_{fa(v)}=x$ 则还能到达 $x$，此时 $v$ 对答案的限制变成 $k\le siz_v+w_v$。

时间复杂度 $\mathcal O(nm\log nm)$，瓶颈在排序。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=2e5+5,dx[]={-1,1,0,0},dy[]={0,0,1,-1};
int n,h,w,a[MAXN],dsu[MAXN],fa[MAXN],siz[MAXN],lim[MAXN];
bool vis[MAXN];
int find(int x) { return dsu[x]^x?dsu[x]=find(dsu[x]):x; }
vector <int> id[MAXN],src,G[MAXN],ord;
signed main() {
	scanf("%d%d",&h,&w);
	for(int i=1;i<=h;++i) {
		id[i].resize(w+1);
		for(int j=1;j<=w;++j) id[i][j]=++n,scanf("%d",&a[n]);
	}
	for(int i=1;i<=h;++i) for(int j=1;j<=w;++j) {
		int u=id[i][j]; ord.push_back(u);
		if(i>1) G[u].push_back(id[i-1][j]);
		if(j>1) G[u].push_back(id[i][j-1]);
		if(i<h) G[u].push_back(id[i+1][j]);
		if(j<w) G[u].push_back(id[i][j+1]);
		if(G[u].size()<4) src.push_back(u);
	}
	iota(dsu+1,dsu+n+1,1);
	sort(ord.begin(),ord.end(),[&](int i,int j){ return a[i]>a[j]; });
	for(int u:ord) {
		vis[u]=true;
		for(int v:G[u]) if(vis[v]&&find(v)!=u) fa[find(v)]=u,dsu[find(v)]=u;
	}
	for(int u:ord) if(fa[u]) siz[fa[u]]+=++siz[u];
	for(int x=1;x<=n;++x) lim[x]=(a[x]!=a[fa[x]]?siz[x]+a[fa[x]]:n);
	for(int i=n-2;~i;--i) lim[ord[i]]=min(lim[ord[i]],lim[fa[ord[i]]]);
	int ans=0;
	for(int u:src) ans=max(ans,min(a[u],lim[u]));
	printf("%d\n",ans);
	return 0;
}
```
