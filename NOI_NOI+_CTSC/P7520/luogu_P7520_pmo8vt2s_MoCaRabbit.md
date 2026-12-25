详细揭秘如何用 `bitset` 快速做出此题。

在一个询问 $(s,t)$ 里判断一个点 $v$ 支配集更新需要满足什么条件？

首先，更新支配集的路径绝对是从 $1$ 到 $s$，走 $s$ 到 $t$，再从 $t$ 走下去形成的。

第一条，对于从 $1$ 走到 $s$ 这段路：如果 $v$ 的支配集去掉 $v$ 后被 $s$ 的支配集包含，那么 $v$ 的支配集不会变化。

第二条，因为支配关系有传递性，所以 $t$ 到 $v$ 的每条路径上都有支配集没有改变的点，这个点的支配集就不能改变了。

然后用 `bitset` 预处理每个 $s$ 与每个 $v$ 是否满足第一条，用二维数组存起来，这样时间复杂度 $O(\dfrac{n^3}{w})$。

然后每次直接从 $t$ 搜索就行，不能碰到支配集不变的点。

做完了，时间复杂度 $O(nm+\dfrac{n^3}{w}+qm)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q;
vector<int>e[3010];
bitset<3010>d[3010],add[3010],vis;//受支配集 
inline void dfs(int x){
	if(vis[x]) return;
	vis[x]=1;
	for(int i=0;i<e[x].size();i++) dfs(e[x][i]);
}
signed main() {
	cin>>n>>m>>q;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		e[x].push_back(y);
	}
	for(int i=1;i<=n;i++){//求受支配集 
		vis.reset(),vis[i]=1,dfs(1);
		for(int j=1;j<=n;j++) if(!vis[j]) d[j][i]=1;
	}
	for(int i=1;i<=n;i++){
		d[i][i]=1;
		for(int j=1;j<=n;j++) add[i][j]=((d[i]|d[j])!=d[i]);
		d[i][i]=0;
	}
	while(q--){
		int s,t;
		cin>>s>>t,vis.reset();
		int cnt=0;
		for(int i=1;i<=n;i++) if(!add[s][i]) vis[i]=1,cnt--;
		dfs(t);
		for(int i=1;i<=n;i++) if(vis[i]) cnt++;
		cout<<cnt<<"\n";
	}
	return 0;
}
```
