注意到任何时候解锁的点（可以前往的国家）构成了一个区间。

所以要求能抵达所有点等价于能抵达点 $1$ 与点 $n$。

假若只要求抵达点 $1$ 的答案，显然不会走重复的点，于是 $i$ 向 $[l_i,r_i]$ 连边后变为一个最短路问题。

要求抵达点 $1$ 与点 $n$ 的话，不难想到路径一定是先走共同的一段再分叉然后分别走向点 $1$ 与点 $n$，分叉之后的路径不交，因为如果有交则可以延后分叉点减小代价。

考虑建立反图，求解每个点到点 $1$ 与点 $n$ 的最短路，然后再枚举分叉点，一个点作为分叉点时从这个点往后的路径代价就是这个点到点 $1$ 与到点 $n$ 的距离之和，求解每个点真正的答案考虑将每个点作为分叉点的代价作为这个点的权值，在反图上再跑一遍多源最短路即可。

时间复杂度 $O(n \log^2 n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
//#define lowbit(x) (x&(-x))
//#define bp push_back
//#define sz size
//#define cl clear
const int maxn = 2e5+114;
int id[maxn];
vector< pair<int,int> > E[maxn<<2];
void build(int cur,int lt,int rt){
	if(lt==rt){
		id[lt]=cur;
		return ;
	}
	int mid=(lt+rt)>>1;
	build(cur<<1,lt,mid);
	build(cur<<1|1,mid+1,rt);
	E[cur<<1].push_back(make_pair(cur,0));
	E[cur<<1|1].push_back(make_pair(cur,0));	
}
int dis[maxn<<2],sum[maxn<<2],vis[maxn<<2];
void link(int cur,int lt,int rt,int l,int r,int c){
	if(rt<l||r<lt) return ;
	if(l<=lt&&rt<=r){
		E[cur].push_back(make_pair(c,1));
		return ;
	}
	int mid=(lt+rt)>>1;
	link(cur<<1,lt,mid,l,r,c);
	link(cur<<1|1,mid+1,rt,l,r,c);
}
const int inf = 1e8;
int n;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	build(1,1,n);
	for(int i=1;i<=n;i++){
		int l,r;
		cin>>l>>r;
		link(1,1,n,l,r,id[i]);
	}
	for(int i=0;i<(maxn<<2);i++) dis[i]=inf;
	dis[id[1]]=0;
	deque<int> q;
	q.push_front(id[1]);
	while(q.size()>0){
		int u=q.front();
		q.pop_front();
		if(vis[u]==1) continue;
		vis[u]=1;
		for(pair<int,int> nxt:E[u]){
			int v=nxt.first,w=nxt.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				if(w==0) q.push_front(v);
				else q.push_back(v);
			}
		}
	}
	dis[id[1]]=1;
	for(int i=1;i<=n;i++) sum[id[i]]=dis[id[i]];
	for(int i=0;i<(maxn<<2);i++) dis[i]=inf;
	memset(vis,0,sizeof(vis));
	dis[id[n]]=0;
	q.push_front(id[n]);
	while(q.size()>0){
		int u=q.front();
		q.pop_front();
		if(vis[u]==1) continue;
		vis[u]=1;
		for(pair<int,int> nxt:E[u]){
			int v=nxt.first,w=nxt.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				if(w==0) q.push_front(v);
				else q.push_back(v);
			}
		}
	}
	dis[id[n]]=1;
	for(int i=1;i<=n;i++){
		sum[id[i]]=min(inf,sum[id[i]]+dis[id[i]]-1);
	}
	for(int i=0;i<(maxn<<2);i++) dis[i]=inf;
	for(int i=1;i<=n;i++) dis[id[i]]=sum[id[i]];
	memset(vis,0,sizeof(vis));
	priority_queue< pair<int,int> > Q;
	for(int i=1;i<=n;i++) Q.push(make_pair(-dis[id[i]],id[i]));
	while(Q.size()>0){
		int u=Q.top().second;
		Q.pop();
		if(vis[u]==1) continue;
		vis[u]=1;
		for(pair<int,int> nxt:E[u]){
			int v=nxt.first,w=nxt.second;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				Q.push(make_pair(-dis[v],v));
			}
		}
	}
	int m;
	cin>>m;
	for(int i=1;i<=m;i++){
		int x;
		cin>>x;
		cout<<(dis[id[x]]<inf?dis[id[x]]:-1)<<'\n';
	}
	return 0;
}
```
