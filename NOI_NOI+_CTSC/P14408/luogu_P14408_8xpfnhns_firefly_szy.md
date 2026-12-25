图论建模。模拟赛难以想出，补题来写篇题解。

## 思路
不难发现，一个区间翻转过偶数次后，就相当于没变化。

我们需要把所有 `O` 的卡牌变成 `I`，这意味着我们需要对每一个 `O` 的卡牌进行奇数次翻转。


设位置 $i$ 被翻转次数的奇偶性为 $p_i$，则要求 `O` 位置 $p_i=1$，`I` 位置 $p_i=0$。

考虑差分，令 $d_i = p_i \oplus p_{i-1}$，其中 $p_0=p_{n+1}=0$。一次对区间 $[L,R]$ 的翻转，等价于在差分数组上翻转 $d_L$ 和 $d_{R+1}$ 两个点。

于是问题可以转化：

有 $n+1$ 个点，每段的分界点目标值为 1。分界点下标即 $A+1$，$A+B+1$，$A+B+C+1$，$A+B+C+D+1$。

每次操作选一条边 $(L, R+1)$，代价为 $R-L+1$，把两端点同时翻转。求把所有目标点翻成 0 的最小代价。

我会最短路！

考虑如何进行建图，对每个操作 $(L,R)$，在 $L$ 与 $R+1$ 之间连一条无向边，边权为 $R-L+1$。

在图上把这 4 个点两两配对，之间求最短路，这样得到的就是最小代价了。

## 代码

```cpp
// code by Umbrella.
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define pii pair<int,int>
#define fir first
#define sec second
#define pb push_back
namespace Umbrella{
	int n,x[6],m;
	vector<pii> e[500010];
	int vis[500010],dis[500010];
	struct Node{
		int t,d;
		bool operator<(const Node& other)const {
			return d>other.d;
		}
	};
	void dij(int s){
		rep(i,0,n+1){
			dis[i]=1e18;
			vis[i]=0;
		}
		priority_queue<Node> pq;
		pq.push({s,0});
		dis[s]=0;
		while(pq.size()){
			int u=pq.top().t;
			pq.pop();
			if(vis[u]) continue;
			vis[u]=1;
			for(auto [v,w]:e[u]){
				if(dis[u]+w<dis[v]){
					dis[v]=dis[u]+w;
					pq.push({v,dis[v]});
				}
			}
		}
	}
	void solve(){
		rep(i,1,5){
			cin>>x[i];
			n+=x[i];
		}
		cin>>m;
		rep(i,1,m){
			int u,v; cin>>u>>v;
			e[u].pb({v+1,v-u+1});
			e[v+1].pb({u,v-u+1});
		}
		int ans=1e18,sum=0;
		dij(x[1]+1); sum+=dis[x[1]+x[2]+1];
		dij(x[1]+x[2]+x[3]+1); sum+=dis[x[1]+x[2]+x[3]+x[4]+1];
		ans=min(ans,sum);
		sum=0;
		dij(x[1]+1); sum+=dis[x[1]+x[2]+x[3]+1];
		dij(x[1]+x[2]+1); sum+=dis[x[1]+x[2]+x[3]+x[4]+1];
		ans=min(ans,sum);
		sum=0;
		dij(x[1]+1); sum+=dis[x[1]+x[2]+x[3]+x[4]+1];
		dij(x[1]+x[2]+1); sum+=dis[x[1]+x[2]+x[3]+1];
		ans=min(ans,sum);
		cout<<(ans==1e18?-1:ans);
	}
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int _T=1;
//	cin>>_T;
	while(_T--){
		Umbrella::solve();
	}
	return 0;
}

/*

地球上天空下

我们做一对傻瓜

你我生来时就注定天真而伟大

*/
```
