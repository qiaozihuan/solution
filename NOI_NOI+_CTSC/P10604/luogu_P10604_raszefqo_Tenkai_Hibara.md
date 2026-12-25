给出一个神秘做法。

注意到这道题的 $n$、$k$ 和 $w$ 都很小，尤其是 $w$ 更小，我们可以动一动歪脑筋。

具体地，对于每一个点，我们跑一遍 bfs，加上原点松弛 $k+1$ 次之后就可以得到第 $k$ 短的路径。

这样直接做是 $O(nkw)$ 的，上一个 `bitset` 随便优化一下就可以把 $w$ 压掉，这样我们就得到了一个 $O(nk)$ 的做法。

但是不知道出于什么原因我的代码跑得很慢（初步估计可能是 `_Find_next()` 的常数很大），所以喜提真正意义上的最短并且最劣解，仅供看客一笑。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;

constexpr int N=1.5e4+9,M=1.5e5+9;
short n,k,top[M],nxt[N];
bitset<N> vis;
bitset<M> buctag;
vector<pair<short,short>> adj[N];

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>k;
	for(int i=1,u,v,w;i<=n-1;i++){
		cin>>u>>v>>w;
		adj[u].emplace_back(v,w);
		adj[v].emplace_back(u,w);
	}
	for(int i=1;i<=n;i++){
		int kcnt=k+1,u=i,w=buctag[1]=1;
		top[1]=i;
		while(kcnt--){
			if(!buctag[w]) w=buctag[w+1]?w+1:buctag._Find_next(w);
			u=top[w];
			vis[u]=1;
			buctag[w]=top[w]=nxt[u];
			for(auto [v,dw]:adj[u]){
				if(vis[v]) continue;
				buctag[w+dw]=1;
				nxt[v]=top[w+dw];
				top[w+dw]=v;
			}
		}
		cout<<w-1<<'\n';
		buctag=0;
		vis=0;
		memset(top,0,sizeof(top));
		memset(nxt,0,sizeof(nxt));
	}
	return 0;
}
```

::::
