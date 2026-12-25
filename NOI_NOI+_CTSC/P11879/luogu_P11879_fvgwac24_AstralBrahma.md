呕，恶心死人的网络流建图，作为一个蒟蒻，怎么能驾驭这种高级的玩意呢？

---
根据 [Alex_Wei](https://www.luogu.com.cn/user/123294)  所言“最小化问题考虑最小割”。所以说这道题我们考虑如何转化成最小割。

我认为，我们应该先思考删去一条边，它的含义是什么。那么很显然，在这道题中，就应该是学习的代价 $x_i$ 或者 $b_i$。

然后我们思考如何建图，由于这道题是没有一个标准的源点或者汇点的，所以说我们一定要建立一个超级源点和一个超级汇点。

考虑说最小割的意义：既然是割，那么就会把图给分成多个不连通的，那么思考如何适配这个东西。

不难想到，这道题就是把 $X$ 给孤立出来就算完成，不能有任何一条流达到。

对于任何一个点而言，有两种情况，我们考虑一下约束：一种是 $a_i+\sum {\text{前置}}$，还有一种就是 $b_i$，二者应该取一个 $\min$，那么就不难想到拆点。

把一个点 $x_i$ 拆成 $x_i$ 和 $x_{i+n}$，其中 $x_i$ 不能算作严格意义上的 $x_i$，其只是一个点，而 $x_{i+n}$ 则是真正意义上的，具有决定性因素的点。如果说将 $x_{i+n}$ 分割到了另一部分，就也作数。

那么就很显然了，如果割 $x_i\rightarrow x_{i+n}$ 这条边，也可以将 $x_{i+n}$ 给放到另外一部分，那么这个其实就是直接对着 $x_i$ 直接进行学习，所以说这条边就应该是 $b_i$ 的边权。

然后考虑 $a_i$，这个是有依赖的，那么我们考虑这个依赖怎么做。对于一对 $x\rightarrow y$ 的依赖，很显然是不可以将二者断开的，又因为 $x_n$ 才是有用的点，所以说 $x_n\rightarrow y$ 连正无穷的边，同理我们应该从 $S$ 向 $x$ 连一条长度为 $a_i$ 的边，用来满足学习的条件。

基本上就这样了，具体的看代码吧。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll INF=1e5+10,MAXN=1e9+10;
int n,m,s,t,X;
int cur[INF],dep[INF];
struct Node{ll v,w,id;};
vector<Node> mp[300];

namespace Dinic{
	inline void add_edge(int u,int v,ll w){
		int p1=mp[u].size(),p2=mp[v].size();
		mp[u].push_back({v,w,p2}),mp[v].push_back({u,0,p1});
	}
	inline bool prepare(){
		memset(cur,0,sizeof(cur)),memset(dep,-1,sizeof(dep));
		queue<int> q;q.push(s),dep[s]=0;
		while (!q.empty()){
			int u=q.front();q.pop();
			for (Node x:mp[u]){
				int v=x.v;
				if (dep[v]==-1&&x.w)dep[v]=dep[u]+1,q.push(v);
			}
		}
		return dep[t]!=-1;
	}
	inline ll maxflow(int u,ll limit){
		if (u==t||!limit)return limit;
		ll res=0,len=mp[u].size()-1;
		for (int &i=cur[u];i<=len;i++){
			int v=mp[u][i].v;
			if (dep[v]==dep[u]+1&&mp[u][i].w){
				ll t_flow=maxflow(v,min(limit-res,mp[u][i].w));
				if (t_flow){
					res+=t_flow;
					mp[u][i].w-=t_flow,mp[v][mp[u][i].id].w+=t_flow;
					if (res==limit)return res;
				}else dep[v]=-1;
			}
		}
		return res;
	}
	inline void dinic(){
		ll ans=0;
		while (prepare()){
			memset(cur,0,sizeof(cur));
			ans+=maxflow(s,4e14);
		}
		cout<<ans<<"\n";
	}
}
namespace yixing{
	inline void Main(){
		cin>>n>>m;
		s=0,t=2*n+1;
		for (int i=1;i<=m;i++){
			int u,v;cin>>u>>v;
			Dinic::add_edge(u+n,v,MAXN);
		}
		for (int i=1;i<=n;i++){
			int a;cin>>a;
			Dinic::add_edge(s,i,a);
		}
		for (int i=1;i<=n;i++){
			int b;cin>>b;
			Dinic::add_edge(i,i+n,b);
		}
		cin>>X;
		Dinic::add_edge(X+n,t,MAXN);
		Dinic::dinic();
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
