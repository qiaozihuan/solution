# 分析

考虑两个祖孙关系的点对，若它们都可以计入贡献，则它们的时间自上而下单调不递增。

据此，直接掏出 DP 状态 $f_{u,i}$ 表示 $u$ 子树内选的点中最大时间恰好为 $i$ 的最大贡献。

先解决维护好的 $f_u$ 与一个新儿子 $f_v$ 的转移，即 $f'_{u,i}=\max(f_{u,i}+\max\limits_{j=1}^if_{v,j},f_{v,i}+\max\limits_{j=1}^if_{u,j})$。

然后再加入 $u$ 这个点的贡献，$f'_{u,d_u}=\max(f_{u,d_u},w_u+\max\limits_{j=1}^{d_u}f_{u,j})$。

考虑使用线段树合并实现，比较棘手的就是前缀 $\max$ 的维护了。这里可以维护两个全局变量表示这两个前缀 $\max$，因为线段树合并的区间是可以从左到右依次进行的，所以只要线段树上维护区间 $\max$ 就可以简单维护这两个前缀 $\max$。

然后会发现一个小问题，这个地方会涉及到区间加（一个区间两棵树一颗有一颗没有时），也就是 `pushdown` 操作，这会不会导致建出新点、复杂度爆炸呢？

实际上不会，因为任意区间要么是线段树的叶子，要么是有儿子的节点，而没存的节点实际上是默认为极小值的。所以 `pushdown` 操作时直接不管空节点就好。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+10;
const ll inf=1e9;
int n,m,k,h[N],ne[N],e[N],idx,a[N],b[N],root[N],tot;
struct node{
	int ls,rs;
	ll mx,ad;
}tr[N<<5];
inline void add(int u,int v){
	ne[++idx]=h[u],h[u]=idx,e[idx]=v;
}
inline void pushup(int u){
	tr[u].mx=max(tr[tr[u].ls].mx,tr[tr[u].rs].mx);
}
inline void pushdown(int u){
	int sn=tr[u].ls;
	if(sn){
		tr[sn].mx+=tr[u].ad;
		tr[sn].ad+=tr[u].ad;
	}
	sn=tr[u].rs;
	if(sn){
		tr[sn].mx+=tr[u].ad;
		tr[sn].ad+=tr[u].ad;
	}
	tr[u].ad=0;
}
inline void mdf(int &u,int l,int r,int x,ll v){
	if(!u) u=++tot;
	if(l==r){
		tr[u].mx=max(tr[u].mx,v);
		return ;
	}
	pushdown(u);
	int mid=l+r>>1;
	if(x<=mid) mdf(tr[u].ls,l,mid,x,v);
	else mdf(tr[u].rs,mid+1,r,x,v);
	pushup(u);
}
ll su,sv;
inline int merge(int u,int v,int l,int r){
	if(!u&&!v) return 0;
	if(!u){
		sv=max(sv,tr[v].mx);
		tr[v].mx+=su;
		tr[v].ad+=su;
		return v;
	}
	if(!v){
		su=max(su,tr[u].mx);
		tr[u].mx+=sv;
		tr[u].ad+=sv;
		return u;
	}
	if(l==r){
		su=max(su,tr[u].mx),sv=max(sv,tr[v].mx);
		tr[u].mx=max(tr[u].mx+sv,tr[v].mx+su);
		return u;
	}
	pushdown(u),pushdown(v);
	int mid=l+r>>1;
	tr[u].ls=merge(tr[u].ls,tr[v].ls,l,mid);
	tr[u].rs=merge(tr[u].rs,tr[v].rs,mid+1,r);
	pushup(u);
	return u;
}
inline ll query(int u,int l,int r,int x){
	if(!u) return 0;
	if(r<=x) return tr[u].mx;
	pushdown(u);
	int mid=l+r>>1;
	ll res=query(tr[u].ls,l,mid,x);
	if(x>mid) res=max(res,query(tr[u].rs,mid+1,r,x));
	return res;
}
inline void dfs(int u){
	for(int i=h[u];i;i=ne[i]){
		int v=e[i];
		dfs(v);
		su=sv=0;
		root[u]=merge(root[u],root[v],1,m);
	}
	if(a[u]) mdf(root[u],1,m,a[u],b[u]+query(root[u],1,m,a[u]));
}
int main(){
	scanf("%d%d%d",&n,&k,&m);
	for(int i=2,x;i<=n;++i){
		scanf("%d",&x);
		add(x,i);
	}
	for(int i=1,x,y,z;i<=k;++i){
		scanf("%d%d%d",&x,&y,&z);
		a[x]=y,b[x]=z;
	}
	dfs(1);
	printf("%lld",tr[root[1]].mx);
	return 0;
}
```
