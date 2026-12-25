# [P14588 [LNCPC 2025] 前线支援](https://www.luogu.com.cn/problem/P14588)
## Description
给定一棵以 $1$ 为根的有标号带边权树，每个点有点权，初始全部为 $0$。

有 $m$ 次操作，分为修改和查询。  
- 修改：给出 $u,v$，$\forall x \in subtree(u),a_x \leftarrow a_x+dis(x,v)$。
- 查询：给出 $u$，查询 $\sum_{x \in subtree(u)}a_x$。

## Solution
读完题可以感觉到，这个题关键在于处理修改的 $dis$。

先考虑弱化版，全局加 $dis(x,v)$，单点查询。

首先有 $dis(u,v)=dist_u+dist_v-2dist_{\operatorname{lca}(u,v)}$。  
其中 $dist_u$ 为 $u$ 到根路径上边权和。  

$dist_u+dist_v$ 是好处理的，相当于一个全局带系数加和全局加，可以直接维护一个标记做。  

考虑 $dist_{\operatorname{lca}(u,v)}$。

把这个 $dist$ 拆到 $v$ 的每一条边上，需要维护所有边的带权加带权和，其中权值就是每条边的边权。  
加入 $v$ 时对 $v$ 到 $1$ 路径上所有边做一次带权加，查询 $u$ 时对 $u$ 到 $1$ 的路径上求一次和，就可以得到 $\sum dist_{\operatorname{lca}(u,v)}$。  

路径加路径和，选择树剖加线段树维护，如果用 LCT 或者全局平衡二叉树可以得到更优秀的复杂度。  

然后考虑子树和。  

子树的 $\sum dist_u+dist_v$ 部分是好维护的，记录 $s1=\sum dist_v$ 和 $s2=\sum 1$，预处理 $dist_u$ 的子树和 $sd_u$，可以直接得到这部分贡献是 $s2 \cdot sd_u+s1 \cdot sz_u$。

考虑 $\sum dist_{\operatorname{lca}(x,v)}$ 部分。  

如果暴力处理，会有 $sz_u$ 次查询，单次最坏 $O(n\log^2n)$，不可接受。

把查询的贡献拆到边上，考虑每一条边被查询了多少次。  
容易发现，$\forall x \in subtree_u$，$(x,fa_x)$ 被查询了 $sz_x$ 次。  
对于在 $1$ 到 $u$ 路径上的边，每一条被查询了 $sz_u$ 次。

于是在刚刚维护带边权和 $\sum wt\cdot val$ 之外，另外维护 $\sum wt \cdot sz \cdot val$ 即可。  

然后考虑子树加怎么做。

对于 $\sum dist_u+dist_v$ 部分，变成了子树加子树和，转到 dfs 序上面变成区间带权加区间和，可以直接线段树做。

考虑如何让 $dist_{\operatorname{lca}(u,v)}$ 的贡献只被 $u$ 子树内统计到。  

原本修改的时候要从 $v$ 跳到根，从 $v$ 跳到 $u$，单独处理 $val_u$ 被加上的值即可。

时间复杂度 $O(n+m\log^2 n)$，空间复杂度 $O(n)$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=5e5+5;
int n,m;
int fa[N],wt[N];
vector <int> g[N];
int dep[N],dis[N],sz[N],son[N];
void dfs1(int u){
	dep[u]=dep[fa[u]]+1;
	dis[u]=dis[fa[u]]+wt[u];
	sz[u]=1;
	for(int v:g[u]){
		dfs1(v);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
int top[N],dfn[N],nod[N],cnt;
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++cnt;
	nod[cnt]=u;
	if(!son[u]) return;
	dfs2(son[u],tp);
	for(int v:g[u]) if(v!=son[u]) dfs2(v,v);
}
int lca(int u,int v){
	while(top[u]!=top[v]) dep[top[u]]>dep[top[v]]?u=fa[top[u]]:v=fa[top[v]];
	return dep[u]<dep[v]?u:v;
}
struct node{
	ll len,sd,w,szw;
	ll sum,s1,s2;
	ll tg1,tg2,tg3,tg4;
	void add1(int d){
		sum+=len*d+sd;
		tg1+=d;
		++tg2;
	}
	void add2(int x){
		s1+=w*x;
		s2+=szw*x;
		tg3+=x;
	}
}t[N<<2];
#define ls p<<1
#define rs p<<1|1
#define mid ((pl+pr)>>1)
void up(int p){
	t[p].sum=t[ls].sum+t[rs].sum+t[p].len*t[p].tg1+t[p].tg2*t[p].sd;
	t[p].s1=t[ls].s1+t[rs].s1+t[p].w*t[p].tg3;
	t[p].s2=t[ls].s2+t[rs].s2+t[p].szw*t[p].tg3;
}
void build(int p,int pl,int pr){
	t[p].len=pr-pl+1;
	if(pl==pr){
		int u=nod[pl];
		t[p].sd=dis[u];
		t[p].w=wt[u];
		t[p].szw=1LL*wt[u]*sz[u];
		return;
	}
	build(ls,pl,mid);
	build(rs,mid+1,pr);
	t[p].sd=t[ls].sd+t[rs].sd;
	t[p].w=t[ls].w+t[rs].w;
	t[p].szw=t[ls].szw+t[rs].szw;
}
void upd1(int p,int pl,int pr,int l,int r,int d){
	if(l<=pl&&pr<=r) return t[p].add1(d);
	if(l<=mid) upd1(ls,pl,mid,l,r,d);
	if(r>mid) upd1(rs,mid+1,pr,l,r,d);
	up(p);
}
void upd2(int p,int pl,int pr,int l,int r,int x){
	if(l<=pl&&pr<=r) return t[p].add2(x);
	if(l<=mid) upd2(ls,pl,mid,l,r,x);
	if(r>mid) upd2(rs,mid+1,pr,l,r,x);
	up(p);
}
void upd3(int p,int pl,int pr,int x,int v){
	if(pl==pr){
		t[p].s1+=v;
		t[p].s2+=1LL*v*sz[nod[pl]];
		return;
	}
	x<=mid?upd3(ls,pl,mid,x,v):upd3(rs,mid+1,pr,x,v);
	up(p);
}
ll sum1(int p,int pl,int pr,int l,int r,ll t1,ll t2){
	if(l<=pl&&pr<=r) return t[p].sum+t[p].len*t1+t[p].sd*t2;
	t1+=t[p].tg1,t2+=t[p].tg2;
	ll res=0;
	if(l<=mid) res+=sum1(ls,pl,mid,l,r,t1,t2);
	if(r>mid) res+=sum1(rs,mid+1,pr,l,r,t1,t2);
	return res;
}
ll sum2(int p,int pl,int pr,int l,int r,ll tg){
	if(l<=pl&&pr<=r) return t[p].s1+t[p].w*tg;
	tg+=t[p].tg3;
	ll res=0;
	if(l<=mid) res+=sum2(ls,pl,mid,l,r,tg);
	if(r>mid) res+=sum2(rs,mid+1,pr,l,r,tg);
	return res;
}
ll sum3(int p,int pl,int pr,int l,int r,ll tg){
	if(l<=pl&&pr<=r) return t[p].s2+t[p].szw*tg;
	tg+=t[p].tg3;
	ll res=0;
	if(l<=mid) res+=sum3(ls,pl,mid,l,r,tg);
	if(r>mid) res+=sum3(rs,mid+1,pr,l,r,tg);
	return res;
}
void updt(int u,int v){
	upd1(1,1,n,dfn[u],dfn[u]+sz[u]-1,dis[v]);
	upd3(1,1,n,dfn[u],dis[lca(u,v)]);
	if(dfn[u]<=dfn[v]&&dfn[v]<dfn[u]+sz[u]){
		while(top[u]!=top[v]){
			upd2(1,1,n,dfn[top[v]],dfn[v],1);
			v=fa[top[v]];
		}
		if(u!=v) upd2(1,1,n,dfn[u]+1,dfn[v],1);
	}
}
ll qy(int u){
	ll res=sum3(1,1,n,dfn[u],dfn[u]+sz[u]-1,0);
	int x=fa[u];
	while(x){
		res+=sum2(1,1,n,dfn[top[x]],dfn[x],0)*sz[u];
		x=fa[top[x]];
	}
	return sum1(1,1,n,dfn[u],dfn[u]+sz[u]-1,0,0)-2*res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	rep(u,2,n){
		cin>>fa[u]>>wt[u];
		g[fa[u]].push_back(u);
	}
	dfs1(1);
	dfs2(1,1);
	build(1,1,n);
	while(m--){
		int op,u,v;
		cin>>op;
		if(op==1){
			cin>>u>>v;
			updt(u,v);
		}
		else{
			cin>>u;
			cout<<qy(u)<<'\n';
		}
	}
	return 0;
}

```
