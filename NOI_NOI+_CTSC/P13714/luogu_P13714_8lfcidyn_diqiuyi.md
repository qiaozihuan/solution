$O(3^kk)$ 这么快吗。

考虑倒着操作，发现只会把确定的位置变成一个任取的位置，称它为 `?`。并且一个位置变成 `?` 后一直是 `?`。我们可以维护一个数，表示 $y$ 目前每一位是否为 `?`，记它为 $s$。如果这个操作是 or，那么要求 $b_i\subseteq y\cup s$，效果是 $s\gets s\cup b_i$。这相当于连了一条 $(s,s\cup b_i,d_i)$ 的边。and 也是类似的。然后显然每个 $s$ 都可以花费 $0$ 的代价到达它的子集。$b_i$ 可以去重，我们可以强制让 $s\cap b_i=\empty$，所以有 $O(3^k)$ 条边。

我们要到达的状态是 $x\oplus y$，跑一个最短路即可做到 $O(3^kk)$。

但是直接连边跑会 TLE，所以把边反着建就只用建 $O(2^k)$ 条边了，可以通过。
```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define uint unsigned int
#define pii pair<int,int>
#define io ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)
using namespace std;
int t,n,k,x,y,inf=(1<<30),a[65540],b[65540],c[65540],d[65540],ca[65540],cb[65540];
ll dis[65540];
vector<pair<int,int> > e[65540];
priority_queue<pair<ll,int>,vector<pair<ll,int>>,greater<pair<ll,int>>> q;
bitset<65536> vis;
int main(){
	io;
	cin>>t;
	while(t--){
		cin>>n>>k>>x>>y;
		int K=(1<<k);
		for(int i=0;i<K;i++) ca[i]=cb[i]=inf,dis[i]=1ll*inf*inf,e[i].clear(),vis[i]=0;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<=n;i++) cin>>b[i];
		for(int i=1;i<=n;i++) cin>>c[i],ca[a[i]]=min(ca[a[i]],c[i]);
		for(int i=1;i<=n;i++) cin>>d[i],cb[b[i]]=min(cb[b[i]],d[i]);
		for(int i=0;i<K;i++)
			if(cb[i]<inf){
				int al=(i&(y^K-1));
				if(al==i) continue;
				e[i].push_back({al,cb[i]});
			}
		int mb=(x^y);
		for(int i=0;i<K;i++)
			if(ca[i]<inf){
				int ri=(K-1^i),al=(ri&y);
				if(al==ri) continue;
				e[ri].push_back({al,ca[i]});
			}
		dis[mb]=0;
		q.push({0,mb});
		while(q.size()){
			int u=q.top().second;q.pop();
			if(vis[u]) continue;
			vis[u]=1;
			for(int i=0;i<k;i++){
				if(u&(1<<i)) continue;
				int v=(u^(1<<i));
				if(dis[v]>dis[u])
					dis[v]=dis[u],q.push({dis[v],v});
			}
			for(int j=u;;j=j-1&u){
				for(auto x:e[j]){
					int v=x.first|(u^j),w=x.second;
					if(dis[v]>dis[u]+w)
						dis[v]=dis[u]+w,q.push({dis[v],v});
				}
				if(!j) break;
			}
		}
		cout<<(dis[0]<1ll*inf*inf?dis[0]:-1)<<'\n';
	}
    return 0;
}
```
