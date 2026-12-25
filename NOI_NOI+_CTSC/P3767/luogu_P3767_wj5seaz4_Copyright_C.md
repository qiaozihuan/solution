看到 “回退到某一历史版本”，想到**建操作树离线处理**。具体地，从提供的上一个版本向当前版本连边，显然会得到一棵树。在这棵树上，每个节点都代表了一次操作结束后的状态，且该状态按照根链操作而来。

那么，对于每个节点所进行的操作，如果是 `1` 或 `2` 类型，这次操作的生效范围就是当前子树；如果是 `3` 类型，那么相当于给操作 $x$ 的原本生效范围抠掉当前子树的部分。出现 “操作生效范围” 这类问题，**线段树分治**。那么套路地维护每种操作上次开始生效的位置，对操作树进行 DFS 的过程中在线段树上设置修改即可。

最后通过线段树，我们可以得到某一时刻的所有操作信息。至于维护是否合法，看到 “每个点赋予不同颜色，判断可行解” 一类问题，自然**种类并查集**维护。每个枢纽维护 $5$ 个状态，对于每个操作的 $x,y$，相生就是 $(x,1)$ 连 $(y,2)$、$(x,2)$ 连 $(y,3)$……以此类推。相克就是 $(x,1)$ 连 $(y,3)$、$(x,2)$ 连 $(y,4)$……以此类推。当出现任意一个枢纽 $x$ 的 $5$ 个状态在并查集中的祖先相同时，答案为 `naive`。反之为 `excited`。

::::info[码]
```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;

constexpr int MAXN=1e5+5;
int n,m;
bool ans[MAXN];
vector<int>g[MAXN];
int dfn[MAXN],siz[MAXN],rnk[MAXN],dfncnt=-1;
struct{
	int op,x,y;
}q[MAXN];
il int gt(int x,int k){
	return x+(k-1)*n;
}
namespace T{
	int f[MAXN*5],siz[MAXN*5],stk[MAXN*5],top;
	il void init(int n){
		iota(f+1,f+n+1,1);
		fill(siz+1,siz+n+1,1);
	}
	il int fnd(int x){
		return f[x]==x?x:fnd(f[x]);
	}
	il void mge(int x,int y){
		x=fnd(x),y=fnd(y);
		if(x==y) return;
		if(siz[x]<siz[y]) swap(x,y);
		f[y]=x,siz[x]+=siz[y];
		stk[++top]=y;
	}
	il void del(int x){
		while(top>x){
			int t=stk[top--];
			siz[f[t]]-=siz[t];
			f[t]=t;
		}
	}
	#define lp p<<1
	#define rp p<<1|1
	vector<int>st[MAXN<<2];
	il void mdf(int l,int r,int k,int s=1,int t=m,int p=1){
		if(l>r) return;
		if(l<=s&&t<=r) return st[p].push_back(k);
		int mid=(s+t)>>1;
		if(l<=mid) mdf(l,r,k,s,mid,lp);
		if(mid<r) mdf(l,r,k,mid+1,t,rp);
	}
	il void dfs(int s,int t,int p){
		int tp=top;
		for(auto k:st[p]){
			int x=q[k].x,y=q[k].y;
			if(q[k].op==1){
				mge(gt(x,1),gt(y,2));
				mge(gt(x,2),gt(y,3));
				mge(gt(x,3),gt(y,4));
				mge(gt(x,4),gt(y,5));
				mge(gt(x,5),gt(y,1));
			}else{
				mge(gt(x,1),gt(y,3));
				mge(gt(x,2),gt(y,4));
				mge(gt(x,3),gt(y,5));
				mge(gt(x,4),gt(y,1));
				mge(gt(x,5),gt(y,2));
			}
			int r[6]{};
			for(int i=1;i<=5;i++) r[i]=fnd(gt(x,i));
			sort(r+1,r+6);
			if(unique(r+1,r+6)-r<6) return del(tp);
			for(int i=1;i<=5;i++) r[i]=fnd(gt(y,i));
			sort(r+1,r+6);
			if(unique(r+1,r+6)-r<6) return del(tp);
		}
		if(s==t) ans[rnk[s]]=1;
		else{
			int mid=(s+t)>>1;
			dfs(s,mid,lp),dfs(mid+1,t,rp);
		}
		del(tp);
	}
}
int bg[MAXN];
il void dfs(int u){
	dfn[u]=++dfncnt;
	rnk[dfn[u]]=u;
	siz[u]=1;
	for(auto v:g[u]) dfs(v),siz[u]+=siz[v];
}
il void dfs2(int u){
	if(q[u].op!=3) bg[u]=dfn[u];
	else T::mdf(bg[q[u].x],dfn[u]-1,q[u].x),bg[q[u].x]=dfn[u]+siz[u];
	for(auto v:g[u]) dfs2(v);
	if(u&&q[u].op!=3&&bg[u]<=dfn[u]+siz[u]-1) T::mdf(bg[u],dfn[u]+siz[u]-1,u);
}

int main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1,k;i<=m;i++){
		cin>>k>>q[i].op>>q[i].x;
		if(q[i].op!=3) cin>>q[i].y;
		g[k].push_back(i);
	}
	T::init(n*5);
	dfs(0),dfs2(0);
	T::dfs(1,m,1);
	for(int i=1;i<=m;i++) cout<<(ans[i]?"excited\n":"naive\n");
	return 0;
}
```
::::
