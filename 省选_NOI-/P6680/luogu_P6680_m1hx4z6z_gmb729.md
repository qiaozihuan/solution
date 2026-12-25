### 废话
---
有点简单...

### 正文
---

每次互相连边有些多余，不妨转化成将编号最小的点和其它点连边。

证明：我们可以从左往右考虑，对于每个点，不妨设与它相连且编号大于它的编号排序后的结果为 $x_1,x_2,\dots,x_n$，我们这种连边策略相当于延时连边，即在 $x_1$ 出队以前连接 $x_2,x_3,\dots,x_n$，$x_2$ 出队以前连接 $x_2,x_3,\dots,x_n$，每条应当连的边都被连上了至少一次，故存在充分性，所以正确。

直接连边复杂度是 $O(n^2)$，启发式合并复杂度是 $O(m\log n)$，set 的复杂度是 $O(\log n)$，总共 $O(m\log^2 n)$。

### code
---
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,f[200005],ans;
set<int> g[200005];
signed main(){
	cin>>n>>m;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		if(u>v)swap(u,v);
		g[u].insert(v);
	}
	for(int i=1;i<=n;i++){
		if(!g[i].size())continue;
		ans+=g[i].size();
		int u=*g[i].begin(),v=i;g[v].erase(g[v].begin());
		if(g[u].size()<g[v].size())swap(g[u],g[v]);
		for(auto it:g[v])g[u].insert(it);
	}
	cout<<ans;
	return 0;
}
```
