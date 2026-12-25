$3$ 分钟会了。

区间反转，不妨差分，这样就会反转两个。我们发现只有 $a+1,a+b+1,a+b+c+1,a+b+c+d+1$ 这四个点需要反转。

考虑建图，在图上选一个边集。从答案入手，每次找到一个需要反转的，一定有对应的边。所以必须要两两消除掉，枚举分组，最短路即可。

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

namespace Firefly{

	int a,b,c,d,e,n,m;
	const int N=5e5+10;
	struct node{
		int u,v;
	}E[N];
	vector<int>g[N];
	int need[4];
	bool vis[N];
	bool isneed[N];
	int dis[6][N],tot;
	void dij(int s){
		priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>>pq;
		++tot;
		memset(dis[tot],0x3f3f3f3f,sizeof dis[tot]);
		memset(vis,0,sizeof vis);
		dis[tot][s]=0;
		pq.push({0,s});
		while(!pq.empty()){
			int u=pq.top().second;
			pq.pop();
			if(vis[u])continue;
			vis[u]=1;
			for(int v:g[u]){
				int w=abs(u-v);
				if(dis[tot][u]+w<dis[tot][v]){
					dis[tot][v]=dis[tot][u]+w;
					pq.push({dis[tot][v],v});
				}
			}
		}
	}
	
	void main(){
		cin>>a>>b>>c>>d>>e;
		n=a+b+c+d+e;
		need[0]=a+1;
		need[1]=a+b+1;
		need[2]=a+b+c+1;
		need[3]=a+b+c+d+1;
		cin>>m;
		for(int i=1;i<=m;i++){
			int u,v;
			cin>>u>>v;++v;
			g[u].push_back(v);
			g[v].push_back(u); 
		}
		dij(need[0]),dij(need[1]),dij(need[2]);
		int ans=min({dis[1][need[1]]+dis[3][need[3]],dis[1][need[2]]+dis[2][need[3]],dis[1][need[3]]+dis[2][need[2]]});
		cout<<(ans>1000000000000000?-1:ans)<<'\n';
	}
}
signed main(){
	freopen("cards.in","r",stdin);
	freopen("cards.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}


```
