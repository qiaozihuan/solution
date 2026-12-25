## 思路
考虑将问题进行如下转化：

对于每一个房子，让它属于它不该属于的人的代价即为对应人给它的出价（如原本南南出价为 $a$ 的房子，现在要将它给强强的代价就为 $a$）。两个房子之间的墙的造价即为让这两个房子属于不同的人的代价。最后，算出需要的总代价，再用所有房子的总价值减去这个总代价即为答案。

于是这道题就变成了 [P2057](https://www.luogu.com.cn/problem/P2057) ~~（所以这题为什么是紫的）~~，将所有南南想买的房子与超源连流量为其出价的边，强强想买的房子与超汇连，相邻房子间连流量为它们之间的墙的造价的边，然后求出最小割即为上文的总代价。

## 完整代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=205,NN=400005;
const ll inflow=1e18;
struct Dinic{
	struct edge{int u,v,c,nxt;}E[NN*2];
	int head[NN],head_[NN],dis[NN],cnt,S,T;
	Dinic(){memset(head,-1,sizeof head);}
	void addedge(int u,int v,int c){
		E[cnt]={u,v,c,head[u]},head[u]=cnt++;
		E[cnt]={v,u,0,head[v]},head[v]=cnt++;
	}
	bool bfs(){
		memset(dis,-1,sizeof(dis));
		queue<int>q;q.push(S);dis[S]=0;
		while(!q.empty()){
			int u=q.front();q.pop();
			for(int i=head[u];~i;i=E[i].nxt)
				if(E[i].c>0&&dis[E[i].v]==-1){
					dis[E[i].v]=dis[u]+1,q.push(E[i].v);
					if(E[i].v==T)return 1;
				}
		}
		return 0;
	}
	ll dfs(int u,ll f){
		if(u==T||f==0)return f;
		ll used=0;
		for(int &i=head_[u];~i;i=E[i].nxt)
			if(E[i].c&&dis[E[i].v]==dis[u]+1){
				ll w=dfs(E[i].v,min(f-used,(ll)E[i].c));
				used+=w,E[i].c-=w,E[i^1].c+=w;
				if(f==used)return used;
			}
		return used;
	}
	ll maxflow(ll ans=0){
		while(bfs())
			memcpy(head_,head,sizeof head),
			ans+=dfs(S,inflow);
		return ans;
	}
}dnc;
int n,m,a[N][N],b[N][N],c[N][N],ans;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;dnc.S=0,dnc.T=n*m+1;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			if(a[i][j]>=0)dnc.addedge(0,(i-1)*m+j,a[i][j]),ans+=a[i][j];
			else dnc.addedge((i-1)*m+j,n*m+1,-a[i][j]),ans-=a[i][j];
		}
	for(int i=1;i<n;i++)
		for(int j=1;j<=m;j++){
			cin>>b[i][j];
			dnc.addedge((i-1)*m+j,i*m+j,b[i][j]);
			dnc.addedge(i*m+j,(i-1)*m+j,b[i][j]);
		}
	for(int i=1;i<=n;i++)
		for(int j=1;j<m;j++){
			cin>>c[i][j];
			dnc.addedge((i-1)*m+j,(i-1)*m+j+1,c[i][j]);
			dnc.addedge((i-1)*m+j+1,(i-1)*m+j,c[i][j]);
		}
	cout<<ans-dnc.maxflow();
	return 0;
}
```
[AC记录](https://www.luogu.com.cn/record/262172587)
