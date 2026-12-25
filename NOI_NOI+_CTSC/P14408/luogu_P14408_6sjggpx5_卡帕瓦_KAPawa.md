鬼畜题目加鬼畜代码了有点。

首先，若两次区间翻转操作重合，那么重合部分相当于没变。那么若有两次反转操作 $[u,v]$ 和 $[v+1,w]$，那么 $[u,w]$ 区间会被翻转。同理，若有两次反转操作 $[u,v]$ 和 $[w+1,v]$，那么 $[u,w]$ 区间会被翻转。

不难想到对于每个操作 $[u,v]$，在 $u$ 和 $v+1$ 之间连一条边权为 $v-u+1$ 的边，最后成功的情况只有以下几种：

1. 翻转 $B$，翻转 $D$。
2. 翻转 $B\sim D$，翻转 $C$。
3. 翻转 $B\sim C$，翻转 $C\sim D$。

跑六遍最短路统计答案即可。为了看起来清楚我也是写了个很何意味的代码，但其实还是很短的。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=5e5+10;

ll a,b,c,d,k,n,l,r;
vector<pair<ll,ll> > e[N];
priority_queue<pair<ll,ll> > q;
bool vis[N];
ll dis[N],ans=0x3f3f3f3f3f3f3f3f;

inline void dijkstra(ll s){
	
	for(int i=0;i<=a+b+c+d+k+1;i++) dis[i]=0x3f3f3f3f3f3f3f3f,vis[i]=false;
	dis[s]=0,q.push({0,s});
	
	while(!q.empty()){
		
		ll u=q.top().second;q.pop();
		
		if(vis[u]) continue;
		vis[u]=true;
		
		for(auto [v,w]:e[u]) if(dis[u]+w<dis[v]) dis[v]=dis[u]+w,q.push({-dis[v],v});
	}
	
	return;
}

int main(){
	
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	
	cin>>a>>b>>c>>d>>k>>n;
	for(int i=1;i<=n;i++) cin>>l>>r,e[l].push_back({r+1,r-l+1}),e[r+1].push_back({l,r-l+1});
	
	{
		ll op=0;
		dijkstra(a+1),op+=dis[a+b+1];
		dijkstra(a+b+c+1),op+=dis[a+b+c+d+1];
		ans=min(ans,op);
	}
	
	{
		ll op=0;
		dijkstra(a+1),op+=dis[a+b+c+1];
		dijkstra(a+b+1),op+=dis[a+b+c+d+1];
		ans=min(ans,op);
	}
	
	{
		ll op=0;
		dijkstra(a+1),op+=dis[a+b+c+d+1];
		dijkstra(a+b+1),op+=dis[a+b+c+1];
		ans=min(ans,op);
	}
	
	cout<<(ans==0x3f3f3f3f3f3f3f3f?-1:ans)<<'\n';
	
	return 0;
}
```
:::
