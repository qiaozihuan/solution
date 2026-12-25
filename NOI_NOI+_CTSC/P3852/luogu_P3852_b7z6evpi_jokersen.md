不用弦图的做法。

---

对原图建出圆方树。

由于最多只有三个点的环，因此原图的点双都是完全子图。

这意味着在所有同一方点连接的点中最多有一个被选。

考虑 DP，设 $f_{i,0/1}$ 考虑点 $i$ 的子树选的数量最大值。

* 若点 $i$ 为圆点，第二维的意义为它自己是否被选。
* 若点 $i$ 为方点，第二维的意义为在所有相连的点中是否有一个被选。

转移（$i$ 为圆点）：

$$
f_{i,0}=\sum_{p\in son_i}f_{p,1}\\
f_{i,1}=\sum_{p\in son_i}f_{p,0}+1
$$

$i$ 为方点：

$$
f_{i,0}=\sum_{p\in son_i}f_{p,0}\\
f_{i,1}=\sum_{p\in son_i}f_{p,0}+\max_{p\in son_i}\{f_{p,1}-f_{p,0}\}\\
$$

时间复杂度 $\mathcal O(n+m)$。

```cpp
#include<bits/stdc++.h>
#define N 405
using namespace std;
bitset<N>vis;
int n,m,ans,tot,dfn[N];
int idx,low[N],f[N][2];
vector<int>stk,G[N],s[N];
void tarjan(int x){
	dfn[x]=low[x]=++tot;
	stk.emplace_back(x);
	for(auto p:G[x]) if(!dfn[p]){
		tarjan(p),low[x]=min(low[x],low[p]);
		if(low[p]>=dfn[x]){
			s[++idx].clear();
			s[x].emplace_back(idx);
			s[idx].emplace_back(x);
			for(int v=0;v^p;)
				v=stk.back(),
				stk.pop_back(),
				s[v].emplace_back(idx),
				s[idx].emplace_back(v);
		}
	}else low[x]=min(low[x],dfn[p]);
}
void DP(int x){
	vis[x]=true;
	for(auto p:s[x])
		if(!vis[p]) DP(p);
	if(x<=n){
		f[x][1]=1;
		for(auto p:s[x]) 
			f[x][1]+=f[p][0],
			f[x][0]+=f[p][1];
	}
	else{
		int mx=0;
		for(auto p:s[x])
			f[x][0]+=f[p][0],
			mx=max(mx,f[p][1]-f[p][0]);
		f[x][1]=f[x][0]+mx;
	}
}
int main(){
	scanf("%d%d",&n,&m),idx=n;
	for(int i=1,u,v;i<=m;i++)
		scanf("%d%d",&u,&v),
		G[u].emplace_back(v),
		G[v].emplace_back(u);
	for(int i=1;i<=n;i++)
		if(!dfn[i]) tarjan(i);
	for(int i=1;i<=n;i++) if(!vis[i])
		DP(i),ans+=max(f[i][0],f[i][1]);
	printf("%d",ans);
	return 0;
}
```
