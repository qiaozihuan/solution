唐氏做法。

先把相同的 $a_i,b_i$ 合并，然后有一个很弱智的 $O(4^k)$ 暴力，就是你直接建边跑最短路。

不过你发现有用的边总共只有 $O(3^k)$ 条，这是因为通过 $a$ 你只能到达子集，而通过 $b$ 只能到达超集，所以你对子集和超集分别求和就是 $O(3^k)$ 的。

所以考虑怎么优化建边，发现对于一个 $x$ 求出所有其能到达的 $y$ 不是很容易，但是我们可以对于一个 $y$ 求出所有能到达其的 $x$.

具体的，先只考虑 $\text{and}$ 操作。对于一个 $y$，$x \text{ and } a = y$ 的条件即为 $x$ 与 $a$ 都是 $y$ 的超集，且 $x / y$ 与 $a / y$ 交集为空，那么在枚举 $y$ 的超集，满足条件的 $a$ 即为 $y$ 的超集的一个子集，做一遍高维前缀 $\min$ 即可。

$\text{or}$ 的情况是和 $\text{and}$ 对称的。

这一部分总复杂度是 $O(3^kk)$ 的。

既然只有 $O(3 ^ k)$ 条边，那么使用 $O(m + n \log n)$ 的最短路算法即可在 $O(3^kk)$ 的复杂度内解决这到题。虽然不是十分优秀，但思维难度相对简单。

```cpp
#include<bits/stdc++.h>
#include <ext/pb_ds/priority_queue.hpp>
using namespace std;
using namespace __gnu_pbds;
#define fir first
#define sec second
#define mk make_pair
#define ll long long
using pairing_heap = __gnu_pbds::priority_queue<pair<ll,int>,greater<pair<ll,int >>,__gnu_pbds::pairing_heap_tag>;
const ll INF = 1e18,MX = 1 << 17;
ll dist[MX];bool vis[MX];
pairing_heap::point_iterator its[MX];
int U,k;
int a[MX],b[MX];ll c[MX],d[MX];
ll pa[MX],pb[MX],sa[MX],sb[MX];
bool dijkstra(int s,int t,int n){
	pairing_heap q;
	for(int i = 0;i < n;i++){dist[i] = INF;vis[i] = false;}
	dist[s] = 0;
	for(int i = 0;i < n;i++)its[i] = q.push(make_pair(dist[i],i));
	while(!q.empty()){
		int y = q.top().second;q.pop();
		vector<int > g;
		for(int i = U - y;;i = (U - y) & (i - 1)){g.push_back(y | i);sa[y | i] = pa[y | i];if(i == 0)break;}
		for(int i = 0;i < k;i++)
			if(!((y >> i) & 1))
				for(auto j : g)
					if(!((j >> i) & 1))sa[j + (1 << i)] = min(sa[j + (1 << i)],sa[j]);
		for(int tx = U - y;;tx = (U - y) & (tx - 1)){
			int x = tx | y;ll w = sa[(U - x) + y];
			if(dist[x] > dist[y] + w){
				dist[x] = dist[y] + w;q.modify(its[x],make_pair(dist[x],x));
			}
			if(tx == 0)break;
		}
		g.clear();
		for(int i = y;;i = y & (i - 1)){g.push_back(i);sb[i] = pb[i];if(i == 0)break;}
		for(int i = 0;i < k;i++)
			if(((y >> i) & 1))
				for(auto j : g)
					if(((j >> i) & 1))sb[j - (1 << i)] = min(sb[j],sb[j - (1 << i)]);
		for(int tx = y;;tx = y & (tx - 1)){
			int x = tx;ll w = sb[y - x];
			if(dist[x] > dist[y] + w){
				dist[x] = dist[y] + w;q.modify(its[x],make_pair(dist[x],x));
			}
			if(tx == 0)break;
		}
	}
	return dist[t] != INF;
} 
int main(){
	int T;cin >> T;
	while(T--){
		int n,x,y;cin >> n >> k >> x >> y;U = (1 << k) - 1;
		for(int i = 0;i < 1 << k;i++)pa[i] = pb[i] = INF;
		for(int i = 1;i <= n;i++)cin >> a[i];
		for(int i = 1;i <= n;i++)cin >> b[i];
		for(int i = 1;i <= n;i++)cin >> c[i];
		for(int i = 1;i <= n;i++)cin >> d[i];
		for(int i = 1;i <= n;i++){
			pa[a[i]] = min(pa[a[i]],c[i]);pb[b[i]] = min(pb[b[i]],d[i]);
		}
		bool flg = dijkstra(y,x,1 << k);
		if(flg)cout << dist[x] << '\n';
		else cout << -1 << '\n';
	}
	return 0;
}
```
