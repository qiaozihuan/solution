~~提供一种我不会证正确性的做法~~

既然要使最短路的长度刚好加一，那被加的这条边要刚好使所有的最短路径都经过它。

于是跑一遍最短路，求由最短路径构成的图的所有割边。

在所有最短路的长度被增加后，还要有路径长度为最短路加一的路径存在，不然实际上操作后最短路的长度就会被加上二。

正着反着跑一遍最短路，遍历所有边，若两端点到起点终点的最短路加上这条边的长度刚好为最短路的长度加一，就说明存在。

考虑到若被加的一条边会影响所有的最短路长度加一的路径，那么这条边就不能加。

于是再用最短路长度加一的路径建一张图，继续求割边。

最终答案就是所有最短路的割边且不是最短路长度加一的路径的割边的边。

码：

```cpp20
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MaxN=300000;
int n,m;
vector<tuple<int,int,int> >g[MaxN+1],t[MaxN+1],s[MaxN+1];
tuple<int,int,int>edge[MaxN+1];
struct Tarjan{
	vector<int>dfn,low;
	vector<bool>bridge;
	int sign;
	Tarjan(){}
	Tarjan(int n,int m,const vector<tuple<int,int,int> >*g){
		dfn=vector<int>(n+1,0);
		low=vector<int>(n+1,0);
		bridge=vector<bool>(m+1,0);
		sign=0;
		Dfs(1,0,g);
	}
	void Dfs(int u,int prt,const vector<tuple<int,int,int> >*g){
		dfn[u]=low[u]=++sign;
		for(auto&tup:g[u]){
			int v,id;
			tie(v,ignore,id)=tup;
			if(v==prt)continue;
			if(!dfn[v]){
				Dfs(v,u,g);
				low[u]=min(low[u],low[v]);
				if(dfn[u]<low[v])bridge[id]=true;
			}else low[u]=min(low[u],dfn[v]);
		}
		
	}
}tt,st;
struct HeapNode{
	HeapNode(){}
	HeapNode(int u,int val):u(u),val(val){}
	int u,val;
	bool operator<(const HeapNode&obj)const{return val>obj.val;}
};
int dis1[MaxN+1],dis2[MaxN+1];
bool vst[MaxN+1];
vector<pair<int,int> >par1[MaxN+1],par2[MaxN+1];
void Dijkstra(int st,int*dis,vector<pair<int,int> >*par){
	priority_queue<HeapNode>q;
	for(int i=1;i<=n;i++){
		dis[i]=LLONG_MAX;
		vst[i]=false;
		par[i].clear();
	}
	dis[st]=0;
	q.emplace(st,0);
	while(!q.empty()){
		int u=q.top().u;q.pop();
		if(vst[u])continue;
		vst[u]=true;
		for(auto&tup:g[u]){
			int v,d,id;
			tie(v,d,id)=tup;
			if(dis[u]+d<dis[v]){
				dis[v]=dis[u]+d;
				par[v]={{u,id}};
				q.emplace(v,dis[v]);
			}else if(dis[u]+d==dis[v])
				par[v].emplace_back(u,id);
		}
	}
}
void Dfs(int u){
	for(auto&pi:par1[u]){
		int prt=pi.first,id=pi.second;
		Dfs(prt);
		t[prt].emplace_back(u,0,id);
		t[u].emplace_back(prt,0,id);
	}
}
bool tag[MaxN+1];
void Dfs2(int u){
	if(tag[u])return;
	tag[u]=true;
	for(auto&pi:par1[u]){
		int prt=pi.first,id=pi.second;
		Dfs2(prt);
		s[prt].emplace_back(u,0,id);
		s[u].emplace_back(prt,0,id);
	}
}
void Dfs3(int u){
	if(tag[u])return;
	tag[u]=true;
	for(auto&pi:par2[u]){
		int prt=pi.first,id=pi.second;
		Dfs3(prt);
		s[prt].emplace_back(u,0,id);
		s[u].emplace_back(prt,0,id);
	}
}
void Solve(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		g[i].clear(),
		t[i].clear(),
		s[i].clear(),
		par1[i].clear(),
		par2[i].clear(),
		tag[i]=false;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		g[u].emplace_back(v,w,i);
		g[v].emplace_back(u,w,i);
		edge[i]=make_tuple(u,v,w);
	}
	Dijkstra(1,dis1,par1);
	Dfs(n);
	int stt=dis1[n];
	Dijkstra(n,dis2,par2);
	int flag=0;
	for(int i=1;i<=m;i++){
		int u,v,w;
		tie(u,v,w)=edge[i];
		if(dis1[u]+dis2[v]+w==stt+1){
			++flag;
			s[u].emplace_back(v,0,i);
			s[v].emplace_back(u,0,i);
			Dfs2(u);
			Dfs3(v);
		}
		swap(u,v);
		if(dis1[u]+dis2[v]+w==stt+1){
			++flag;
			s[u].emplace_back(v,0,i);
			s[v].emplace_back(u,0,i);
			Dfs2(u);
			Dfs3(v);
		}
	}
	for(int u=1;u<=n;u++){
		sort(s[u].begin(),s[u].end());
		s[u].resize(unique(s[u].begin(),s[u].end())-s[u].begin());
	}
	tt=Tarjan(n,m,t);
	st=Tarjan(n,m,s);
	if(!flag){
		cout<<"0\n\n";
		return;
	}else{
		vector<int>ans;
		for(int i=1;i<=m;i++)
			if(tt.bridge[i]&&!st.bridge[i])
				ans.push_back(i);
		cout<<ans.size()<<'\n';
		for(int val:ans)cout<<val<<' ';
		cout<<'\n';
	}
}
#undef int
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	int T;
	cin>>T;
	while(T--)
		Solve();
	return 0;
}

```
