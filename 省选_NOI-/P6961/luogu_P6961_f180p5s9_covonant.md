先看数据范围，$2\leq n\leq 3000,1\leq m\leq 3000$，考虑枚举每一条边，让它是最短路上的第 $k$ 大的边(当然，如果不在最短路上，则对答案没有影响)，并把边权大于等于 $w_k$ 的边边权减掉 $w_k$，小于则直接设置为 $0$，此时贡献为 $dis_n+k\times w_k$。此时，会存在 $3$ 种情况 ：

- 若这条边刚好是实际的最短路上的第 $k$ 大边，则不会对答案产生影响，若最短路存在第 $k$ 大的边，**则此种情况一定存在**。
- 若这条边比实际的最短路上的第 $k$ 大边要大，则会有一些边权不该变为 $0$ 的边的边权变为 $0$。此时的答案偏大。
- 若这条边比实际的最短路上的第 $k$ 大边要小，则会有一些边权原本小于 $w_k$ 的边，贡献相当于 $w_k$。此时的答案仍偏大。

综上，只需枚举每一条边，跑最短路，同时记录贡献最小值，便能得到答案。注意，若最短路的长度不足 $k$，此时贡献则为原图的最短路。总时间复杂度 $O(m^2\log m)$。

code:

```cpp
#include<bits/stdc++.h>
#define LL long long
#define maxn 30005
#define maxm 60005
using namespace std;
LL n,m,k;
LL ans=1e17;
LL h[maxn],vis[maxn];
LL dis[maxn];
LL to[maxm],nxt[maxm],w[maxm],cnt;
priority_queue<pair<LL,LL> >q;
void addedge(LL a,LL b,LL c){
	//链式前向星  
	to[++cnt]=b;
	w[cnt]=c;
	nxt[cnt]=h[a];
	h[a]=cnt;
}
LL dijkstra(LL x){
	memset(dis,0x7f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	dis[1]=0;
	q.push({0,1});
	while(!q.empty()){
		LL u=q.top().second;
		q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(LL i=h[u];i;i=nxt[i]){
			LL t=to[i];
			LL v=max(0ll,w[i]-x);
			if(dis[t]>dis[u]+v){
				dis[t]=dis[u]+v;
				q.push({-dis[t],t});
			}
		}
	}
	return dis[n]+k*x;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m>>k;
	for(LL i=1;i<=m;i++){
		LL x,y,z;
		cin>>x>>y>>z;
		//双向边 
		addedge(x,y,z);
		addedge(y,x,z); 
	}
	for(LL i=0;i<=m*2;i+=2){//注意这里！
		//尝试将第 i 条边设置为第k大的边
		ans=min(ans,dijkstra(w[i])); 
	}
	cout<<ans<<"\n";
	return 0;
}

```
