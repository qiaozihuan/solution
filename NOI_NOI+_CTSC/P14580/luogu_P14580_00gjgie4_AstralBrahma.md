最为简单直接的题解。

---

我们思考有最小流的前提是什么？是不是有可行流。所以说我们肯定要先判断这个图有没有可行流。

然后我们思考最小流如何形成，我们现在跑出来的可行流中可能会有很多废的，我们思考如何将这些边给删掉。

注意到是有反悔边的存在，所以说我们可以直接从 $t$ 向 $s$ 跑最大流，利用反悔边将能退回去的边全部退回去，从而得到答案。

考虑令原本的从 $s$ 到 $t$ 的可行流的大小为 $f_0$，退回去的大小为 $f_1$，那么答案就为 $f_0-f_1$。

注意一下，原本为了将有源汇问题转换成无源汇问题，我们从 $t$ 到 $s$ 连了一条容量为正无穷的边，此处跑最大流就很显然要把这条边给删去了。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int INF=1e3+10;

int n,m,s,t,S,T;
int cur[INF],dep[INF];
ll W[INF],tot;
struct Node{ll v,w,id,eid;};
vector<Node> mp[INF];

namespace Dinic{
	inline void add_edge(int u,int v,ll w,int eid){
		int p1=mp[u].size(),p2=mp[v].size();
		mp[u].push_back({v,w,p2,eid}),mp[v].push_back({u,0,p1,eid});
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
		ll len=mp[u].size()-1,res=0;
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
	inline void Main(){
		cin>>n>>m>>s>>t;
		S=n+1,T=n+2;
		for (int i=1;i<=m;i++){
			int u,v,l,r;cin>>u>>v>>l>>r;
			Dinic::add_edge(u,v,r-l,i);
			W[u]+=l,W[v]-=l;
		}
		Dinic::add_edge(t,s,INT_MAX,m+1);
		for (int i=1;i<=n;i++){
			if (!W[i])continue;
			if (W[i]>0)Dinic::add_edge(i,T,W[i],m+1),tot+=W[i];
			else if (W[i]<0)Dinic::add_edge(S,i,-W[i],m+1);
		}
		if (Dinic::dinic(S,T)!=tot)return cout<<"N\n",void();
		ll can=0;
		for (Node &edge:mp[t]){
			if (edge.eid==m+1){
				can=mp[edge.v][edge.id].w;
				edge.w=mp[edge.v][edge.id].w=0;
				break;
			}
		}
		cout<<can-Dinic::dinic(t,s)<<"\n";
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
