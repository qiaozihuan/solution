小插曲，由于与 [CF103447C](https://codeforces.com/gym/103447/problem/C) 重名，所以不小心做了，痛恨，故留一篇题解。

数据范围只有 $2\times 10^5$，可以直接无脑做，只要你知道**快速合并点集的直径**的小 trick 就可以了。

首先题目等价于将白色节点组成的直径和黑色节点组成的直径求出取最大值，然后每次染黑一条链的操作很自然能想到树链剖分，所以直接用树剖维护每个点在何时被染黑，然后按每个点被染黑的时间顺序遍历每个点，每次合并有这个点联通的两个连通块同时合并直径即可。

合并直径就是把两个连通块中的四个直径节点排列组合一下求距离最大值就行了，容易使用反证法得出最后的直径端点一定是合并前连通块的四个直径端点之二。

白的点只需要把看成一开始全是黑的点然后染白，反过来跑一边求出即可答案。


维护点染黑的步骤直接用树剖 + 线段树覆盖即可，时间复杂度 $O(n\log^2 n)$，因为本题的 $n$ 较小，故可以通过。

然后下面的合并直径最多只会合并 $n-1$ 次，每次合并可以直接用树剖 $O(\log n)$ 求 LCA 也没有问题，时间复杂度 $O(n \log n)$。


```cpp
#include <bits/stdc++.h>
using namespace std;
#define fi first
#define se second
#define lson x<<1
#define rson x<<1|1
const int N=200010;
int T,n,Q,fat[N],son[N],siz[N],dfn[N],idx,tr[N<<2],dep[N],top[N],bel[N];
vector<int> ed[N];
pair<int,int> cl[N];
void dfs1(int x,int fa){
	fat[x]=fa;siz[x]=1;son[x]=0;dep[x]=dep[fa]+1;
	for(int v:ed[x]){
		if(v==fa) continue;
		dfs1(v,x);
		siz[x]+=siz[v];
		if(siz[v]>siz[son[x]]) son[x]=v;
	}
}
void dfs2(int x,int t){
	top[x]=t;dfn[x]=++idx;bel[idx]=x;
	if(son[x]) dfs2(son[x],t);
	for(int v:ed[x]){
		if(v==fat[x]||v==son[x]) continue;
		dfs2(v,v);
	}
}
void update(int cl,int cr,int v,int x=1,int l=1,int r=n){
	if(cl<=l&&r<=cr){
		tr[x]=v;
		return;
	}
	if(tr[x]){
		tr[lson]=tr[rson]=tr[x];
		tr[x]=0;
	}
	int mid=(l+r)>>1;
	if(mid>=cl) update(cl,cr,v,lson,l,mid);
	if(mid<cr) update(cl,cr,v,rson,mid+1,r);
}
void change(int x,int y,int id){
	while(top[x]!=top[y]){
		if(dep[top[x]]>dep[top[y]]) swap(x,y);
		update(dfn[top[y]],dfn[y],id);
		y=fat[top[y]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	update(dfn[x],dfn[y],id);
}
int ans[2][N],fa[N];
pair<int,int> lit[N];
vector<int> tim[N];
void get_time(int x,int l,int r){
	if(tr[x]){
		for(int i=l;i<=r;i++) tim[tr[x]].push_back(bel[i]);
		return; 
	}
	int mid=(l+r)>>1;
	get_time(lson,l,mid);
	get_time(rson,mid+1,r);
}
int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]>dep[top[y]]) x=fat[top[x]];
		else y=fat[top[y]];
	}
	if(dep[x]>dep[y]) return y;
	else return x;
}
int dist(int x,int y){return dep[x]+dep[y]-2*dep[lca(x,y)]+1;}
pair<int,int> merge_dia(pair<int,int> x,pair<int,int> y,int &a){
	int ret=0;pair<int,int> res;
	int d1=dist(x.fi,x.se),d2=dist(x.fi,y.fi),d3=dist(x.fi,y.se);
	int d4=dist(x.se,y.fi),d5=dist(x.se,y.se),d6=dist(y.fi,y.se);
	if(d1>ret) ret=d1,res={x.fi,x.se};
	if(d2>ret) ret=d2,res={x.fi,y.fi};
	if(d3>ret) ret=d3,res={x.fi,y.se};
	if(d4>ret) ret=d4,res={x.se,y.fi};
	if(d5>ret) ret=d5,res={x.se,y.se};
	if(d6>ret) ret=d6,res={y.fi,y.se};
	a=max(a,ret);
	return res;
}
void merge(int x,int y,int &a){
	int fx=find(x),fy=find(y);
	fa[fy]=fx;
	lit[fx]=merge_dia(lit[fx],lit[fy],a);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--){//多测，检查初始化
		cin>>n>>Q;
		for(int i=1;i<=n;i++) ed[i].clear(),fa[i]=0;
		for(int i=1;i<n;i++){
			int x,y;
			cin>>x>>y;
			ed[x].push_back(y);
			ed[y].push_back(x);
		}
		idx=0;
		dfs1(1,0);
		dfs2(1,1);
		for(int i=1;i<=n*4;i++) tr[i]=Q+1;
		for(int i=1;i<=Q;i++) cin>>cl[i].fi>>cl[i].se;
		for(int i=Q;i>=1;i--) change(cl[i].fi,cl[i].se,i);
		for(int i=1;i<=Q+1;i++) tim[i].clear();
		get_time(1,1,n);
		ans[0][0]=1;
		for(int i=1;i<=Q;i++){
			ans[0][i]=ans[0][i-1];
			for(int x:tim[i]){
				fa[x]=x;lit[x]={x,x};
				for(int v:ed[x]){
					if(fa[v]) merge(x,v,ans[0][i]);
				}
			}
		}
		for(int i=1;i<=n;i++) fa[i]=0;
		ans[1][Q+1]=1;
		for(int i=Q;i>=1;i--){
			ans[1][i]=ans[1][i+1];
			for(int x:tim[i+1]){
				fa[x]=x;lit[x]={x,x};
				for(int v:ed[x]){
					if(fa[v]) merge(x,v,ans[1][i]);
				}
			}
		}
		for(int i=1;i<=Q;i++) cout<<max(ans[0][i],ans[1][i])<<'\n';	
	}
	return 0;
}
```
