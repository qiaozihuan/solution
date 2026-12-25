网络流的精髓在于建图。建图是人类智慧。

---

令当前队伍为 $x$。

**引理 1**：如果说 $x$ 把所有与其有关的比赛全部都赢下了，却还是小于某支队伍初始胜利的次数，那么就说明 $x$ 是一定不能夺冠的。


**引理 2**：如果说把与当前队伍 $x$ 有关的比赛全部删去，剩下的比赛可以刚好完全打完（保证没有一家球队胜利的场数大于当前球队 $x$ 能赢的最大数），那么就说明 $x$ 就可以通过赢得与其有关的所有比赛来获得胜利。

现在关键点就是如何判别剩下的比赛能不能打完，同时还要保证没有一家球队胜利的场数大于当前球队 $x$ 能赢的最大数。

---
考虑如何建图：

不难想到一定要把比赛单独领出来作为节点，同时还要建立超级源点（$s$）和超级汇点（$t$）分别连向比赛节点和队伍节点。

我们令 $maxn$ 表示当前队伍 $x$ 最多胜利的次数。

（注：下述的前提为 $i,j\ne x$）

对于 $i$ 和 $j$ 两支队伍的比赛，假设其比赛编号为 $id$，由于二者至少要打 $a_{ij}$ 场比赛，所以说一定会从 $s$ 到 $id$ 连一条流量为 $a_{ij}$ 的边，我们可以理解成胜利的次数，而这个胜利的次数是由 $i$ 和 $j$ 来分配的，所以说 $id$ 也要向 $i$ 和 $j$ 连边，由于胜利的次数无上限，所以说可以把这条边的流量连成 $a_{ij}$ 或者直接设为正无穷。

最后每一支队伍也要向 $t$ 连边，由于我们要限制每支队伍胜利的次数不能大于 $maxn$，所以说这条边的流量一定为 $maxn-w_i$。

对于这样建立的一个图，如果说跑出来的最大流是等于总共的场数除以二的，那么就说明可以打完，从而说明 $x$ 是可以夺冠的。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int INF=1000;

int n,w[INF],d[INF],a[INF][INF];
int s,t,cur[INF],dep[INF];
bool flag=1;
ll ans,tot;
struct Node{ll v,w,id;};
vector<Node> mp[INF];

namespace Dinic{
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
		ans=0;
		while (prepare()){
			memset(cur,0,sizeof(cur));
			ans+=maxflow(s,1e16);
		}
	}
	inline void add_edge(int u,int v,int w){
		int p1=mp[u].size(),p2=mp[v].size();
		mp[u].push_back({v,w,p2}),mp[v].push_back({u,0,p1});
	}
	inline void build(int x){
		ll maxn=w[x];tot=0;//表示赢得的最多的场次
		for (int i=s;i<=t;i++)mp[i].clear();
		for (int i=1;i<=n;i++)maxn+=a[x][i];
		for (int i=1;i<=n;i++)if (w[i]>maxn)return flag=0,void();
		int game=0;
		for (int i=1;i<=n;i++){
			if (i==x)continue;
			for (int j=i+1;j<=n;j++){
				if (j==x||!a[i][j])continue;
				game++;
				add_edge(s,game,a[i][j]);
				add_edge(game,i+n*n,INT_MAX);
				add_edge(game,j+n*n,INT_MAX);
				tot+=a[i][j];
			}
			add_edge(i+n*n,t,maxn-w[i]);
		}
	}
	
}
namespace yixing{
	inline void Main(){
		cin>>n;
		for (int i=1;i<=n;i++)cin>>w[i]>>d[i];
		for (int i=1;i<=n;i++)for (int j=1;j<=n;j++)cin>>a[i][j];
		s=0,t=n+n*n+1;
		for (int i=1;i<=n;i++){//枚举当前点是否有可能成为冠军
			flag=1;
			Dinic::build(i);
			if (!flag)continue;
			Dinic::dinic();
			if (ans==tot)cout<<i<<" ";
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
