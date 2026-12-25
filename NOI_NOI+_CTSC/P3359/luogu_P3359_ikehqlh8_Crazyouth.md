## 分析

考虑倒着做，把删边转为加边。不难想到无论任何时候，整个图都是森林，对森林的每一棵树假定根节点，并令 $dist_i$ 表示 $i$ 到自己所在的树的根的距离。每次操作相当于合并两个连通块，此处需要启发式合并。

不妨假设连接的两个点为 $u,v$，边权为 $w$，且 $u$ 所在的树大小更小，假设当前需要操作的节点为 $u$ 树中某个点 $k$，那么它到 $v$ 树根的距离为 $dist_k\oplus dist_u\oplus w\oplus dist_v$，则新增的与之路径异或和为 $0$ 的节点个数便是 $v$ 树中与根的距离也为上式的节点个数，这个可以用 $n$ 个 map 维护。时间复杂度：$O(n \log^2 n)$。

需要注意的是：如果使用 vector 维护每棵树，在合并后需要清空 vector 并释放空间。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=100010;
int dist[N],bel[N],del[N],fr[N],to[N],wt[N],newdist[N];
long long ans[N];
vector<int> vc[N];
map<int,int> mp[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,lst;
	long long res=0;
	cin>>n;
	for(int i=1;i<n;i++) cin>>fr[i]>>to[i]>>wt[i];
	for(int i=1;i<n;i++) cin>>del[i];
	for(int i=1;i<=n;i++) bel[i]=i,vc[i].push_back(i),mp[i][0]=1;
	for(int i=n-1;i;i--)
	{
		ans[i]=res;
		int u=fr[del[i]],v=to[del[i]],w=wt[del[i]];
		if(vc[bel[u]].size()>vc[bel[v]].size()) swap(u,v);
		mp[bel[u]].clear();
		for(auto nd:vc[bel[u]])
		{
			newdist[nd]=dist[nd]^dist[u]^w^dist[v];
			res+=mp[bel[v]][newdist[nd]];
		}
		lst=bel[u];
		for(auto nd:vc[bel[u]])
		{
			mp[bel[v]][newdist[nd]]++;
			vc[bel[v]].push_back(nd);
			dist[nd]=newdist[nd];
			bel[nd]=bel[v];
		}
		vc[lst].clear();
		vc[lst].shrink_to_fit();
	}
	cout<<res<<'\n';
	for(int i=1;i<n;i++) cout<<ans[i]<<'\n';
}
