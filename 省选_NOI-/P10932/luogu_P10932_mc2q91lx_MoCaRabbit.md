静态仙人掌两点距离模板题。

首先，发现此题的图有很好的性质，尝试建圆方树处理每个环。

我们对每个点双连通分量建立一个方点，方点向所有点双连通分量上的所有圆点连边，这样这个图就被我们处理成了一棵树。

以我们的建图方式，没有圆点间连边的情况（点双联通分量的定义），所以我们建出的圆方树是圆点只能连方点，方点只能连圆点。

我们来想想树上如何赋边权。

对于一个方点走父亲到圆点，边权为 $0$。

对于一个圆点走父亲到方点，边权为那个点到方点父亲的最短路，因为两点在同一环内，所以直接顺时针走与逆时针走取最小值，可以快速求。

多次询问两点 $x$ 到 $y$ 的距离，那我们先跑 LCA。

如果两点的 LCA 为圆点，那么答案就是两点在圆方树上的距离。

否则需要找到 LCA 到 $x$ 路径上的儿子 $p_x$，与到 $y$ 路径上的儿子 $p_y$。

答案就是 $x$ 到 $p_x$ 的距离与 $y$ 到 $p_y$ 的距离 加上 $p_x$ 到 $p_y$ 在原图上的最短距离。

第三部分可以直接求。

在三数同级的情况下，时间复杂度 $O(N\log N)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int head[20010],to[4000010],val[400010],nxt[4000010],tot;
inline void add(int u,int v,int w){
	to[++tot]=v,val[tot]=w;
	nxt[tot]=head[u];
	head[u]=tot;
}
int dfn[20010],low[20010],idx;
int st[20010],top;
bool p[20010];
int vdcc_cnt;
vector<int>vdcc[20010],S[20010];
unordered_map<int,int>mvp[20010]; 
void dfs(int x,int root){
	dfn[x]=low[x]=++idx;
	st[++top]=x;
	int son=0;
	for(int i=head[x];i;i=nxt[i]){
		if(!dfn[to[i]]){
			son++;
			dfs(to[i],root);
			low[x]=min(low[x],low[to[i]]);
			if(low[to[i]]>=dfn[x]){
				if(x!=root || son>=2) p[x]=1;
				vdcc_cnt++;
				while(st[top]!=to[i]) vdcc[vdcc_cnt].push_back(st[top--]);
				vdcc[vdcc_cnt].push_back(st[top--]);
				vdcc[vdcc_cnt].push_back(x);
			}
		}
		else low[x]=min(low[x],dfn[to[i]]);
	}
	if(x==root && son==0) vdcc[++vdcc_cnt].push_back(x);
}
map<pair<int,int>,int>mp;
vector<int>e[20010],v[20010];
void dfs2(int x,int fa,int w){
	for(int i=0;i<e[x].size();i++){
		if(e[x][i]==fa){
			v[x].push_back(w);
			continue;
		}
//		cout<<fa<<" "<<x<<" "<<e[x][i]<<"\n";
		if(x>n){
			int num=x-n;
			int a=mvp[num][fa],b=mvp[num][e[x][i]];
			if(a>b) swap(a,b);
			int d1=S[num][b]-S[num][a],d2=S[num].back()+mp[{vdcc[num][0],vdcc[num].back()}]-S[num][b]+S[num][a];
//			cout<<d1<<" "<<d2<<" "<<S[num][b]<<" "<<S[num][a]<<"\n";
			v[x].push_back(min(d1,d2));
		}
		else if(e[x][i]>n) v[x].push_back(0);
		else v[x].push_back(mp[{x,e[x][i]}]);
		dfs2(e[x][i],x,v[x][i]);
	}
//	cout<<v[x].size()<<" "<<e[x].size()<<"\n";
}
int dp[20010][30],dep[500010],dis[20010];
void dfs3(int root,int fa){
	dp[root][0]=fa,dep[root]=dep[fa]+1;
	int Log=log2(dep[root]);
	for(int i=1;i<=Log;i++)
		dp[root][i]=dp[dp[root][i-1]][i-1];
	for(int i=0;i<e[root].size();i++)
		if(e[root][i]!=fa) dis[e[root][i]]=dis[root]+v[root][i],dfs3(e[root][i],root);
}
pair<int,int> lca_son(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	while(dep[x]>dep[y]){
		int d=log2(dep[x]-dep[y]);
		x=dp[x][d];
	}
	if(x==y) return {x,x};
	for(int i=log2(dep[x]);i>=0;i--)
		if(dp[x][i]!=dp[y][i]) x=dp[x][i],y=dp[y][i];
	return {x,y};
}
int main() {
	int k;
//    ios::sync_with_stdio(0);
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		mp[{u,v}]=mp[{v,u}]=w;
		add(u,v,w),add(v,u,w);
	}
	for(int i=1;i<=n;i++) if(!dfn[i]) dfs(i,i);
	for(int i=1;i<=vdcc_cnt;i++){
		for(int j=0;j<vdcc[i].size();j++) mvp[i][vdcc[i][j]]=j,
		e[vdcc[i][j]].push_back(n+i),e[n+i].push_back(vdcc[i][j]);
		S[i].push_back(0);
		for(int j=1;j<vdcc[i].size();j++) S[i].push_back(S[i][j-1]+mp[{vdcc[i][j-1],vdcc[i][j]}]);
	}
	dfs2(1,0,0);
	dfs3(1,0);
	while(k--){
		int u,v;
		cin>>u>>v;
		pair<int,int>t=lca_son(u,v);
		int a=t.first,b=t.second;
		if(a==b) cout<<dis[u]+dis[v]-2*dis[a]<<"\n";
		else{
			int lca=dp[a][0];
			if(lca<=n) cout<<dis[u]+dis[v]-2*dis[lca]<<"\n";
			else{
				int ans=dis[u]+dis[v]-dis[a]-dis[b];
				int num=lca-n;
				int p=mvp[num][a],q=mvp[num][b];
				if(p>q) swap(p,q);
				int d1=S[num][q]-S[num][p],d2=S[num].back()+mp[{vdcc[num][0],vdcc[num].back()}]-S[num][q]+S[num][p];
				cout<<ans+min(d1,d2)<<"\n";
			}
		}
	}
	return 0;
}
```
