[Problem Link](https://www.luogu.com.cn/problem/P10241)

**题目大意**

> 给定 $n$ 个点的树，点有权值，求出路径上最长严格递增子序列的长度。
>
> 数据范围：$n\le 10^5$。

**思路分析**

先考虑如何求 $u$ 子树内以 $u$ 为结尾或开头的 LIS 长度 $f_u,g_u$。

可以考虑线段树合并，对每个 $v$，把 $f_v/g_v$ 插在 $a_v$ 上，线段树维护值域区间 $\max$，那么 $f_u$ 就是子树 $[1,a_u)$ 范围内最大 $f$ 再 $+1$，$g$ 可以同理维护。

然后考虑如何在路径 $\mathrm{LCA}$ 处维护最长 LIS。

假如 $\mathrm{LCA}$ 并不在 LIS 上，相当于对每个 $x$，然后取出 $[1,x]$ 中最大的 $f$ 和 $(x,\infty)$ 中最大的 $g$ 加起来更新答案，可以看成 CDQ 分治的过程，那么只要在线段树合并时一边取左子树，一边取右子树更新即可。

如果 $\mathrm{LCA}$ 在 LIS 上，那么相当于在两个子树内各查询出 $f_u/g_u$ 再合并，这也是容易的。

时间复杂度 $\mathcal O(n\log V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e5+5;
int ans=0;
struct SegmentTree {
	int tot,ls[MAXN*32],rs[MAXN*32],f[MAXN*32],g[MAXN*32];
	void ins(int u,int x,int y,int l,int r,int &p) {
		if(!p) p=++tot;
		f[p]=max(f[p],x),g[p]=max(g[p],y);
		if(l==r) return ;
		int mid=(l+r)>>1;
		u<=mid?ins(u,x,y,l,mid,ls[p]):ins(u,x,y,mid+1,r,rs[p]);
	}
	void merge(int l,int r,int q,int &p) {
		if(!q||!p) return p|=q,void();
		f[p]=max(f[p],f[q]),g[p]=max(g[p],g[q]);
		if(l==r) return ;
		ans=max({ans,f[ls[p]]+g[rs[q]],f[ls[q]]+g[rs[p]]});
		int mid=(l+r)>>1;
		merge(l,mid,ls[q],ls[p]),merge(mid+1,r,rs[q],rs[p]);
	}
	int qry(int ul,int ur,int op,int l,int r,int p) {
		if(ul<=l&&r<=ur) return op?g[p]:f[p];
		int mid=(l+r)>>1,s=0;
		if(ul<=mid) s=max(s,qry(ul,ur,op,l,mid,ls[p]));
		if(mid<ur) s=max(s,qry(ul,ur,op,mid+1,r,rs[p]));
		return s;
	}
}	T;
vector <int> G[MAXN];
int n,f[MAXN],g[MAXN],a[MAXN],rt[MAXN],V=1e9+1;
void dfs(int u,int fz) {
	f[u]=g[u]=1;
	for(int v:G[u]) if(v^fz) {
		dfs(v,u);
		int tf=T.qry(0,a[u]-1,0,0,V,rt[v])+1;
		int tg=T.qry(a[u]+1,V,1,0,V,rt[v])+1;
		ans=max({ans,tf+T.qry(a[u]+1,V,1,0,V,rt[u]),T.qry(0,a[u]-1,0,0,V,rt[u])+tg}); 
		f[u]=max(f[u],tf),g[u]=max(g[u],tg);
		T.merge(0,V,rt[v],rt[u]);
	}
	T.ins(a[u],f[u],g[u],0,V,rt[u]);
}
signed main() {
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]);
	for(int i=1,u,v;i<n;++i) {
		scanf("%d%d",&u,&v),G[u].push_back(v),G[v].push_back(u);
	}
	dfs(1,0);
	ans=max({ans,T.f[rt[1]],T.g[rt[1]]});
	printf("%d\n",ans);
	return 0;
}
```
