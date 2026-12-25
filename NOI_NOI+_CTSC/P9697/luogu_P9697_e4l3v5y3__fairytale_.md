>深净的蓝色天空 一切明丽得悲恸
>
>热烈的太阳与风 心脏都隐隐作痛
>
>直似透明的梧桐 光斑泼洒在地 有热气浮动
>
>在约定好地点 你挥手 背后草木葱茏

发现操作是覆盖，所以考虑时光倒流，一个点被赋值之后就不会变了。

$x=y$ 的情况是简单的。$x=y=1$ 都放在最后，$x=y=2$ 都放在最前面。

又因为 $l,r$ 是可以 swap 的，所以只需考虑 $x=1,y=2$ 的情况。

从 $x$ 向 $y$ 连边，考察这个图中一个 SCC 的性质。你发现对于一个 SCC，选定一个起点，可以把除它以外的所有点的权值全部变成 $2$！所以我们缩点，权值可能为 $1$ 的点只有入度为 $0$ 的 SCC 中的一个点，且这个点可以在 SCC 中任取。所以我们优先取被 $x=y=2$ 的操作提前覆盖好的点，没有就任取一个。

```cpp
#include<bits/stdc++.h>
bool Mst;
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rep(x,qwq,qaq) for(int x=(qwq);x<=(qaq);++x)
#define per(x,qwq,qaq) for(int x=(qwq);x>=(qaq);--x)
using namespace std;
template<class _T>
void ckmax(_T &x,_T y){
	x=max(x,y);
}
template<class _T>
void ckmin(_T &x,_T y){
	x=min(x,y);
}
#define maxn 501000
int n,m,k;
int ans[maxn];
vector<pii>g[maxn];
int stac[maxn],top;
int low[maxn],dfn[maxn],tim;
bool ins[maxn],vis[maxn];
int scc[maxn],tot;
bool zr[maxn];
int val[maxn];
int l,r;
void clr(){
	l=0,r=m+1;
	rep(i,1,n)g[i].clear();
	tim=top=tot=0;
	rep(i,1,n)zr[i]=1;
	rep(i,1,n)val[i]=0;
	rep(i,1,n)vis[i]=0;
	rep(i,1,n)dfn[i]=0;
}
void tarjan(int u){
	dfn[u]=low[u]=++tim;
	stac[++top]=u;
	ins[u]=1;
	for(pii t:g[u]){
		int v=t.fi;
		if(!dfn[v]){
			tarjan(v);
			ckmin(low[u],low[v]);
		}
		else if(ins[v])ckmin(low[u],dfn[v]);
	}
	if(dfn[u]==low[u]){
	    ++tot;
	    while(1){
	    	int x=stac[top--];
	    	ins[x]=0,scc[x]=tot;
	    	if(x==u)break;
		}
	}
}
void dfs(int u){
	if(vis[u]==1)return;
    vis[u]=1;
	if(g[u].size()==0)return;
	ckmax(val[u],1);
	for(pii t:g[u]){
    	int v=t.fi,i=t.se;
    	ans[--r]=i;
    	if(!vis[v])val[v]=2;
    	dfs(v);
	}
}
void Solve_(){
    cin>>n>>m;
    clr();
    for(int i=1,u,v,x,y;i<=m;++i){
    	cin>>u>>x>>v>>y;
    	if(x==2&&y==2)ans[--r]=i,val[u]=val[v]=2;
    	else if(x==1&&y==1)ans[++l]=i,ckmax(val[u],1),ckmax(val[v],1);
    	else{
    		if(x==2)swap(u,v);
    		g[u].pb({v,i});
		}
	}
	rep(i,1,n)if(!dfn[i])tarjan(i);
	rep(i,1,n){
		for(pii t:g[i]){
			int j=t.fi;
			if(scc[i]!=scc[j])zr[scc[j]]=0;
		}
	}
	rep(i,1,n)if(zr[scc[i]]==1&&val[i]==2)dfs(i);
	rep(i,1,n)if(zr[scc[i]]==1)dfs(i);
    cout<<accumulate(val+1,val+n+1,0)<<'\n';
    assert(l+1==r);
    rep(i,1,m)cout<<ans[i]<<" \n"[i==m];
}
bool Med;
signed main() {
	cerr<<(&Mst-&Med)/1024.0/1024.0<<" MB\n";
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
    int Testcases=1;
    cin>>Testcases;
    while(Testcases--)Solve_();
	return 0;
}
```
