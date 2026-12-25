拆点，将每条边的两边均弄出两个独立的点。

我们希望经过这个点可以得到 $\max(w_{in},w_{out})$ 的权值。考虑如何实现。

首先如果我们要从一个权值大的边进入，一个权值小的边出去，那么不会产生额外权值。

如果我们要从一个权值小的边进入大的边出去，额外权值是 $w_{out}-w_{in}$。

于是我们可以在每个点的相邻边暴力连边。

我们发现这样是不优的，考虑如何优化。我们发现，对于任意三条边 $w_i<w_j<w_k$，从 $i$ 进入 $j$ 出去的额外权值是 $w_j-w_i$，从 $i$ 进入 $k$ 出去的额外权值是 $w_k-w_i$。从 $j$ 进入 $k$ 出去的额外权值是 $w_k-w_j$。我们发现仅仅在 $i,j$ 之间连 $w_j-w_i$ 权值的边，$j,k$ 之间连 $w_k-w_j$ 权值的边是充足的，因为 $w_k-w_i=(w_j-w_i)+(w_k-w_j)$。

建图跑最短路即可。复杂度 $O((n+m)\log(n+m))$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
vector<pair<int,int>> vc[500005];
vector<pair<int,int>> tmp[500005];
int dist[500005],vis[500005];
signed main(){
	int n,m; cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,c; cin>>u>>v>>c;
		vc[i*2-1].push_back(make_pair(i*2,c));
		vc[i*2].push_back(make_pair(i*2-1,c));
		tmp[u].push_back(make_pair(c,i*2-1));
		tmp[v].push_back(make_pair(c,i*2));
		if(u==1) vc[0].push_back(make_pair(i*2-1,c));
		if(v==1) vc[0].push_back(make_pair(i*2,c));
		if(u==n) vc[i*2-1].push_back(make_pair(2*m+1,0));
		if(v==n) vc[i*2].push_back(make_pair(2*m+1,0));
	}
	for(int i=1;i<=n;i++){
		sort(tmp[i].begin(),tmp[i].end());
		for(int j=1;j<tmp[i].size();j++){
			vc[tmp[i][j-1].second].push_back(make_pair(tmp[i][j].second,tmp[i][j].first-tmp[i][j-1].first));
			vc[tmp[i][j].second].push_back(make_pair(tmp[i][j-1].second,0));
		}
	}
	memset(dist,1,sizeof(dist));
	dist[0]=0;
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> pq;
	pq.push(make_pair(0,0));
	while(!pq.empty()){
		int f=pq.top().second; pq.pop();
		if(vis[f]) continue; vis[f]=1;
		for(auto v:vc[f]){
			if(dist[f]+v.second<dist[v.first]){
				dist[v.first]=dist[f]+v.second;
				pq.push(make_pair(dist[v.first],v.first));
			}
		}
	} 
//	for(int i=0;i<=2*m+1;i++) cout<<dist[i]<<" ";
	cout<<dist[2*m+1];
	return 0;
}
```
