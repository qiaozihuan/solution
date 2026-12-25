模拟赛时误判成树形 DP 状物了。

我们需要刻画两个东西。

- 同一颜色二点选其一。
- 选出来的点形成连通块。

这两个都是 2-SAT 容易维护的东西。

首先考虑刻画第一个。这个就是模板，可以直接处理。具体的设某一颜色的两个点为 $u,v$。则有连边：

$$u\to\neg v,v\to\neg u\\ \neg u\to v,\neg v\to u$$

然后考虑第二个。如果我们强制树的根节点被选，那么如果儿子选了父亲必选，如果父亲不选儿子必不选。容易理解满足这两个条件就一定是含根的连通块。那么有：

$$\neg fa\to\neg son\\ son\to fa$$

最后我们知道根一定要被选。那么如何选根可以覆盖所有情况？随机选定一种颜色的两个点 $u,v$。那么 $u,v$ 必有一个是要选的。把 $u,v$ 分别作为根跑两次 2-SAT 即可。

套板子直接模拟即可。代码不难。

```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=4e5+5;
int T,n,tot,col,a[N],l[N],r[N];
int dfn[N],low[N],vis[N],scc[N];
stack<int>stk;
vector<int>v[N],g[N];
void tarjan(int x){
	dfn[x]=low[x]=++tot,vis[x]=1;
	stk.push(x);
	for(int i=0;i<g[x].size();i++){
		int to=g[x][i];
		if(!dfn[to])tarjan(to),low[x]=min(low[x],low[to]);
		else if(vis[to])low[x]=min(low[x],dfn[to]);
	}
	if(dfn[x]==low[x]){
		col++;
		while(stk.top()!=x){
			int t=stk.top();stk.pop();
			vis[t]=0,scc[t]=col;
		}
		vis[x]=0,scc[x]=col,stk.pop();
	}
	return;
}
void add(int x,int y){return g[x].pb(y);}
void dfs(int x,int fa){
	for(auto it:v[x]){
		if(it==fa)continue;
		add(it+(n<<1),x+(n<<1)),add(x,it);
		dfs(it,x);
	}
	return;
}
bool _2SAT(int x){
	tot=col=0;
	for(int i=1;i<=(n<<2);i++){
		dfn[i]=low[i]=vis[i]=scc[i]=0;
		g[i].clear();
	}
	int m=n<<1;
	for(int i=1;i<=n;i++){
		add(l[i],r[i]+m),add(l[i]+m,r[i]);
		add(r[i],l[i]+m),add(r[i]+m,l[i]);
	}
	dfs(x,0);
	for(int i=1;i<=(n<<2);i++)if(!dfn[i])tarjan(i);
	for(int i=1;i<=m;i++)if(scc[i]==scc[i+m])return 0;
	return 1;
}
void work(){
	cin>>n;
	for(int i=1;i<=n;i++)l[i]=r[i]=0;
	for(int i=1;i<=(n<<1);i++)v[i].clear();
	for(int i=1;i<=(n<<1);i++){
		cin>>a[i];
		if(!l[a[i]])l[a[i]]=i;
		else r[a[i]]=i;
	}
	for(int i=1,x,y;i<(n<<1);i++){
		cin>>x>>y;
		v[x].pb(y),v[y].pb(x);
	}
	if(_2SAT(l[1])){
		for(int i=1;i<=(n<<1);i++)if(scc[i]>scc[i+(n<<1)])cout<<i<<" ";
		cout<<"\n";
		return;
	}
	if(_2SAT(r[1])){
		for(int i=1;i<=(n<<1);i++)if(scc[i]>scc[i+(n<<1)])cout<<i<<" ";
		cout<<"\n";
		return;
	}
	return cout<<"-1\n",void();
}
int main(){
	cin>>T;
	while(T--)work();
	return 0;
}
```
