考虑最小割模型，将分隔到源点所在集合视作升级，否则为不升级。

记 $u$ 到 $v$ 流量为 $w$ 的边为 $(u\to v,w)$，源点为 $S$，汇点为 $T$。

先假设全部将收益为正的升级，对于每个升级了的点 $i$，若且它选择不升级，则要放弃 $s_i$ 的收益。

$\forall i,s_i\ge 0$ 连边 $(S\to i,s_i)$，意为若不选入 $S$ 所在集合（不升级）则减少 $s_i$ 的收益。

对于每个没升级的点 $i$，若且它选择升级，则要减少 $-s_i$ 的收益（由于流量不支持负数取反处理）。

$\forall i,s_i<0$ 连边 $(i\to T,-s_i)$，意为若不选入 $T$ 所在集合（升级）则减少 $-s_i$ 的收益。

对于点 $i$ 能通信到的点 $j$，它们必在同一集合内，连边 $(i\to j,\infty)$ 限制。

由最大流最小割定理可知建出来的图上的最大流就是最小减少的收益，用所有正收益和减去就是最大收益。

```cpp
#include<bits/stdc++.h>
#define sqr(x) ((x)*(x))
using namespace std;
namespace Network{
	const int N=505;
	struct edge{int x,w,id;};
	int maxflow;vector<edge>s[N];
	int n,S,T,gap[N],dep[N];queue<int>q;
	static void add(int u,int v,int w){
		n=max({n,u,v});
		int id1=s[u].size();
		int id2=s[v].size();
		s[u].push_back({v,w,id2});
		s[v].push_back({u,0,id1});
	}
	void bfs(){
		memset(gap,0,sizeof gap);
		memset(dep,-1,sizeof dep);
		gap[dep[T]=0]=1,q.push(T);
		while(!q.empty()){
			int x=q.front();q.pop();
			for(auto p:s[x]) if(!~dep[p.x])
				q.push(p.x),gap[dep[p.x]=dep[x]+1]++;
		}
	}
	int dfs(int x,int flow){
		if(x==T) return
			maxflow+=flow,flow;
		int res=0;
		for(auto &p:s[x])
			if(p.w&&dep[p.x]+1==dep[x]){
				int t=dfs(p.x,min(flow-res,p.w));
				p.w-=t,s[p.x][p.id].w+=t,res+=t;
				if(res==flow) return res;
			}
		gap[dep[x]]--,gap[++dep[x]]++;
		if(!gap[dep[x]-1]) dep[S]=n;
		return res;
	}
	int ISAP(int s,int t){
		S=s,T=t,maxflow=0,bfs();
		while(dep[S]<n) dfs(S,INT_MAX);
		return maxflow;
	}
};
using Network::add;
const int N=505;
int n,S,T,ans;
int a[N],r[N],x[N],y[N];
int main(){
	scanf("%d",&n),S=n+1,T=n+2;
	for(int i=1;i<=n;i++){
		scanf("%d%d%d%d",x+i,y+i,r+i,a+i);
		if(a[i]>0) add(S,i,a[i]),ans+=a[i];
		else add(i,T,-a[i]);
	}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			if(i^j&&sqr(x[i]-x[j])+sqr(y[i]-y[j])<=sqr(r[i]))
				add(i,j,INT_MAX);
	printf("%d",ans-Network::ISAP(S,T));
	return 0;
}
```
