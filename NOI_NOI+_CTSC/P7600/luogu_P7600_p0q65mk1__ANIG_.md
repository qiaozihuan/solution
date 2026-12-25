[传送门](https://www.luogu.com.cn/problem/P7600)

首先考虑对每个 $k$ 如何分别计算答案。

设 $f_{x,0/1}$ 表示考虑 $x$ 的子树内的所有边和 $x$ 与父节点相连的边全部合法，$x$ 与父节点的边是/否封闭的最小代价。

转移的时候考虑 $x$ 和儿子的连边。

也就是要在与儿子的连边中选若干个，使得 $x$ 的度数不超过 $k$ 且代价最小。

首先全都不选，然后可以发现把节点 $y$ 从不选变为选的代价为 $f_{y,1}-f_{y,0}$。

把 $x$ 的儿子按 $f_{y,1}-f_{y,0}$ 排序，取前若干小的即可。

但是这样是 $O(n^2\log n)$ 的。

首先有个经典结论：树上所有点度数之和为 $O(n)$。

可以发现，度数不超过 $k$ 的点是不需要考虑的。

而度数大于 $k$ 的点只有 $O(\frac nk)$ 个。

所以所有合法的点的数量之和是调和级数的 $O(n\log n)$。

对于每个 $k$，只考虑所有度数大于 $k$ 的点。

这些点会形成若干个联通块，每个连通块分别 dp，答案加起来。

对每个点开个 set 维护所有儿子，均摊维护一下，总复杂度 $O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=2.5e5+5,inf=1e18;
struct node{
	int to,sm;
	friend bool operator<(node a,node b){
		if(a.sm==b.sm)return a.to<b.to;
		return a.sm<b.sm;
	}
	friend bool operator<=(node a,node b){
		return !(b<a);
	}
}g1[N],g2[N];
set<node>q[N];
vector<node>p[N];
vector<int>e[N],g[N];
int n,ds[N],mk[N],dfn[N],idx,dep[N],w[N],dp[N][2],nw,bk[N],gs[N],f1[N],f2[N];
vector<int>dd,jl;
signed fa[N][20];
void dfs(int x){
	g1[x]=g2[x]={-inf,-inf};
	for(int i=1;i<=18;i++)fa[x][i]=fa[fa[x][i-1]][i-1];
	mk[x]=1;dfn[x]=++idx;
	for(auto v:p[x]){
		int c=v.to;
		if(mk[c])continue;
		g[x].push_back(c);
		fa[c][0]=x;
		dep[c]=dep[x]+1;
		w[c]=v.sm;
		gs[x]+=v.sm;
		q[x].insert({c,-w[c]});
        dfs(c);
	}
}
bool CMP(int a,int b){
	return dfn[a]<dfn[b];
}
int up(int x,int k){
	while(k){
		x=fa[x][__lg(k&-k)];
		k^=k&-k;
	}
	return x;
}
int lca(int a,int b){
    if(dep[a]>dep[b])swap(a,b);
    b=up(b,dep[b]-dep[a]);
    if(a==b)return a;
    for(int i=18;i>=0;i--){
    	if(fa[a][i]!=fa[b][i])a=fa[a][i],b=fa[b][i];
    }
    return fa[a][0];
}
void clr(){
	for(auto c:jl)e[c].clear(),bk[c]=0;
	jl.clear();
}
void add(int a,int b){
//	cout<<a<<" "<<b<<endl;
	if(dep[b]-dep[a]==1)e[a].push_back(b),jl.push_back(a),jl.push_back(b),bk[b]=1;
}
void init(vector<int>q){
	clr();
	for(auto c:q){
		if(ds[fa[c][0]]>nw){
			add(fa[c][0],c);
		}
	}
}
void del(int x,node sm){
	if(sm<=g1[x]){
		g1[x]=*q[x].upper_bound(g1[x]);
		f1[x]+=min(g1[x].sm,0ll)-min(sm.sm,0ll);
	}
	if(sm<=g2[x]){
		g2[x]=*q[x].upper_bound(g2[x]);
		f2[x]+=min(g2[x].sm,0ll)-min(sm.sm,0ll);
	}
	q[x].erase(q[x].find(sm));
}
void ist(int x,node sm){
	q[x].insert(sm);
	if(sm<g1[x]){
		f1[x]+=min(sm.sm,0ll)-min(g1[x].sm,0ll);
		g1[x]=*(--q[x].find(g1[x]));
	}
	if(sm<g2[x]){
		f2[x]+=min(sm.sm,0ll)-min(g2[x].sm,0ll);
		g2[x]=*(--q[x].find(g2[x]));
	}
}
void Dfs(int x){
    dp[x][0]=w[x]+gs[x];
	dp[x][1]=gs[x];
	if(nw>=1&&nw<=q[x].size()){
		g1[x]=*q[x].upper_bound(g1[x]);
		f1[x]+=g1[x].sm;
	}
	if(nw>=2&&nw-1<=q[x].size()){
		g2[x]=*q[x].upper_bound(g2[x]);
		f2[x]+=g2[x].sm;
	}
	for(auto c:e[x]){
	    Dfs(c);
	    dp[x][0]+=dp[c][0]-w[c];
	    dp[x][1]+=dp[c][0]-w[c];
	    if(-w[c]==dp[c][1]-dp[c][0])continue;
		ist(x,{c,dp[c][1]-dp[c][0]});
	    del(x,{c,-w[c]});
	}
	dp[x][0]+=f1[x];
	dp[x][1]+=f2[x];
	//cout<<nw<<" "<<x<<" "<<f1[x]<<" "<<f2[x]<<endl;
	for(auto c:e[x]){
		if(-w[c]==dp[c][1]-dp[c][0])continue;
	    ist(x,{c,-w[c]});
		del(x,{c,dp[c][1]-dp[c][0]});
	}
//	cout<<nw<<" "<<x<<" "<<dp[x][0]<<" "<<dp[x][1]<<endl;
}
int solve(int x){
//	cout<<x<<endl;
	nw=x;
	vector<int>q;
	for(int i=0;i<n;i++){
		if(ds[dd[i]]>x)q.push_back(dd[i]);
		else break;
	}
	init(q);
	int res=0;
	for(int i=0;i<n;i++){
	    if(ds[dd[i]]<=x)break;
	    if(bk[dd[i]])continue;
		Dfs(dd[i]);
		res+=min(dp[dd[i]][0],dp[dd[i]][1]);
	}
	return res;
}
bool cmp(int a,int b){
	return ds[a]>ds[b];
}
vector<int>minimum_closure_costs(signed nn,vector<signed>U,vector<signed>V,vector<signed>W){
	n=nn;
	for(int i=1;i<n;i++){
		int x=U[i-1],y=V[i-1],z=W[i-1];
		x++;y++;
		p[x].push_back({y,z});
		p[y].push_back({x,z});
		ds[x]++;ds[y]++;
	}
	for(int i=1;i<=n;i++)dd.push_back(i);
	sort(dd.begin(),dd.end(),cmp);
	dfs(1);
	vector<int>rs;
	for(int i=0;i<n;i++)rs.push_back(solve(i));
	return rs;
}
```
