比较简单的网络流建图题。

注意一下限制。这里有两个参数，一个是天数，一个是少女，所以说这两个肯定是都要限制到的。

注意到题目中要求每一个少女最多只能拍 $G_i$ 张，所以说我们考虑从超级源点 $s$ 向少女连一条容量为 $[G_i,MAX-G_i]$ 的边。

同理，注意到每天只能拍 $[0,D_i]$ 张，所以说可以从天向超级汇点连一条容量为 $[0,D_i]$ 的边，然后对于每一天而言，内部就是少女向天连容量为 $[0,C_i]$ 的边。

不难发现这个其实就是一个有源汇网络最大流的问题，直接跑就可以了。

注意一下多测要清空。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int INF=1400;
int n,m,s,t,S,T,cnt;
int cur[INF],dep[INF];
ll W[INF],tot;
struct Node{ll v,w,id;};
vector<Node> mp[INF];
namespace Dinic{
	inline void add_edges(int u,int v,ll w){
		int p1=mp[u].size(),p2=mp[v].size();
		mp[u].push_back({v,w,p2}),mp[v].push_back({u,0,p1});
	}
	inline bool prepare(int x,int y){
		memset(cur,0,sizeof(cur)),memset(dep,-1,sizeof(dep));
		queue<int> q;q.push(x),dep[x]=0;
		while (!q.empty()){
			int u=q.front();q.pop();
			for (Node t:mp[u]){
				int v=t.v;
				if (dep[v]==-1&&t.w)dep[v]=dep[u]+1,q.push(v);
			}
		}
		return dep[y]!=-1;
	}
	inline ll maxflow(int u,ll limit,int ed){
		if (u==ed||!limit)return limit;
		ll res=0,len=mp[u].size()-1;
		for (int &i=cur[u];i<=len;i++){
			int v=mp[u][i].v;
			if (dep[v]==dep[u]+1&&mp[u][i].w){
				ll t_flow=maxflow(v,min(limit-res,mp[u][i].w),ed);
				if (t_flow){
					res+=t_flow;
					mp[u][i].w-=t_flow,mp[v][mp[u][i].id].w+=t_flow;
					if (res==limit)return res;
				}else dep[v]=-1;
			}
		}
		return res;
	}
	inline ll dinic(int x,int y){
		ll res=0;
		while (prepare(x,y)){
			memset(cur,0,sizeof(cur));
			res+=maxflow(x,1e14,y);
		}
		return res;
	}
}
namespace yixing{
	inline void init(){
		for (int i=1;i<=n+m+4;i++)mp[i].clear();
		memset(W,0,sizeof(W));
		tot=0;
		s=n+m+1,t=s+1,S=t+1,T=S+1;
	}
	inline void Main(){
		init();
		for (int i=1;i<=m;i++){
			int G;cin>>G;
			Dinic::add_edges(i+n,t,INT_MAX-G);
			W[i+n]+=G,W[t]-=G;
		}
		for (int i=1;i<=n;i++){
			int C,D;cin>>C>>D;
			Dinic::add_edges(s,i,D);
			for (int j=1;j<=C;j++){
				int T,L,R;cin>>T>>L>>R;
				T++;
				Dinic::add_edges(i,T+n,R-L);
				W[i]+=L,W[T+n]-=L;
			}
		}
		Dinic::add_edges(t,s,INT_MAX);
		for (int i=1;i<=t;i++){
			if (!W[i])continue;
			if (W[i]>0)Dinic::add_edges(i,T,W[i]),tot+=W[i];
			else if (W[i]<0)Dinic::add_edges(S,i,-W[i]);
		}
		if (Dinic::dinic(S,T)!=tot)return cout<<-1<<"\n\n",void();
		cout<<Dinic::dinic(s,t)<<"\n\n";
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	while (cin>>n>>m)yixing::Main();
	return 0;
}
```
