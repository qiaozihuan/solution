转换题意：对于一个已经确定的矩阵 $A$，求一个矩阵 $B$ 使得 $A-B$ 中每一行之和与每一列之和的最大值最小。

看到最大值最小，不难想到使用二分答案。同时也不难想到，值越大，越容易构造，所以说符合单调的性质，可以二分答案。

考虑如何检查当前的答案正确与否，考虑使用网络流。

注意到题目中的最大值都是在对着行和列做，所以说不难想到开两个数组来表示每一行之和与每一列之和。

那么考虑从超级源点 $s$ 向每一行建立一条 $[sumh_i-mid,sumh_i+mid]$ 的边，用来限制 $B$ 中的第 $i$ 行。

从每一列向超级汇点 $t$ 建立一条 $[suml_j-mid,suml_j+mid]$ 的边，用来限制 $B$ 中的第 $j$ 列。

现在考虑如何利用 $L$ 和 $R$。注意到其限制的是点而不是列或者是行，不难想到每一行向每一列建边，用来表示某一个点，那么这条边的上下界就是 $[L,R]$。

注意到这是一个有源汇的上下界网络流，直接跑就可以。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int INF=500;
int n,m,L,R,ans;
int s,t,S,T,cur[INF],dep[INF];
ll suml[INF],sumh[INF],flow,W[INF],tot;
struct Node{ll v,w,id;};
vector<Node> mp[INF];

namespace Dinic{
	inline void add_edge(int u,int v,ll w){
		int p1=mp[u].size(),p2=mp[v].size();
		mp[u].push_back({v,w,p2}),mp[v].push_back({u,0,p1});
	}
	inline bool prepare(){
		memset(cur,0,sizeof(cur)),memset(dep,-1,sizeof(dep));
		queue<int> q;q.push(S),dep[S]=0;
		while (!q.empty()){
			int u=q.front();q.pop();
			for (Node t:mp[u]){
				int v=t.v;;
				if (dep[v]==-1&&t.w)dep[v]=dep[u]+1,q.push(v);
			}
		}
		return dep[T]!=-1;
	}
	inline ll maxflow(int u,ll limit){
		if (u==T||!limit)return limit;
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
		flow=0;
		while (prepare()){
			memset(cur,0,sizeof(cur));
			flow+=maxflow(S,4e14);
		}
	}
}
namespace yixing{
	inline void init(){
		tot=0;
		for (int i=1;i<=T;i++)mp[i].clear();
		memset(W,0,sizeof(W));
	}
	inline bool check(int mid){
		init();
		for (int i=1;i<=n;i++){
			int l=sumh[i]-mid,r=sumh[i]+mid;
			Dinic::add_edge(s,i,r-l);
			W[s]+=l,W[i]-=l;
		}
		for (int i=1;i<=n;i++)for (int j=1;j<=m;j++){
			int l=L,r=R;
			Dinic::add_edge(i,j+n,r-l);
			W[i]+=l,W[j+n]-=l;
		}
		for (int j=1;j<=m;j++){
			int l=suml[j]-mid,r=suml[j]+mid;
			Dinic::add_edge(j+n,t,r-l);
			W[j+n]+=l,W[t]-=l;
		}
		Dinic::add_edge(t,s,INT_MAX);
		for (int i=1;i<=t;i++){
			if (!W[i])continue;
			if (W[i]>0)Dinic::add_edge(i,T,W[i]),tot+=W[i];
			else if (W[i]<0)Dinic::add_edge(S,i,-W[i]);
		}
		Dinic::dinic();
		return flow==tot;
	}
	inline void Main(){
		cin>>n>>m;
		s=n+m+1,t=s+1,S=t+1,T=S+1;
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				int x;cin>>x;
				sumh[i]+=x,suml[j]+=x;
			}
		}
		cin>>L>>R;
		int l=0,r=2e5+1000;
		while (l<=r){
			int mid=(l+r)>>1;
			if (check(mid))ans=mid,r=mid-1;
			else l=mid+1;
		}
		cout<<ans<<"\n";
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
