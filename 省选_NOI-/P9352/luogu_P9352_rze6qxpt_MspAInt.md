[题目传送门](https://www.luogu.com.cn/problem/P9352)

第一次在 linux 上写题！

看完题面第一反应是搞一个最优的扔障碍策略，然后手玩了半个小时无果，糗大了。

考虑 dp。$dp_u$ 表示从 $u$ 出发一路堵能跑的最远距离。把 $u$ 堵上了喵喵就会跑到能到的最高节点 $pos_u$，这个点是固定的，可以从儿子 $v$ 的 $pos_v$ 得到。于是 $dp_u=\underset{v\in son_u}{\max}\{dp_{pos_v}+\operatorname{dist}(u,pos_v)\}$。

就这样吗？

喵喵是可以在树上反复横跳的，而且**显然其访问的点权序列必须单调下降**，所以以上都假了。

和 CF87D 类似的，考虑改变 dp 方式。我们对点权建边，按照点权从小到大用上面的方程转移，这样就能保证转移合法。取最高点有些麻烦，这里我参考了题解区的并查集做法，把一个集里最大的点权作为根，连带着父亲都考虑到了。最后把所有相邻点加入到 $u$ 的并查集里继续 dp。

答案就是 $dp_n$。

Code:（$\Theta(n\log n)$）

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const int N=2e5+10;
int n,h[N],f[N][19],dep[N],fa[N];
LL dp[N];
vector<int>e[N];
int getfa(int k){
	return k==fa[k]?k:(fa[k]=getfa(fa[k]));
}
void merge(int x,int y){
	if(x>y)swap(x,y);
	fa[x]=y;
	return;
}
void dfs(int u){
	dep[u]=dep[f[u][0]]+1;
	for(int i=1;(1<<i)<=dep[u];i++)
		f[u][i]=f[f[u][i-1]][i-1];
	for(int v:e[u])
		if(v!=f[u][0])f[v][0]=u,dfs(v);
	return;
}
int lca(int x,int y){
	if(dep[x]<dep[y])swap(x,y);
	for(int i=18;i>=0;i--)
		if(dep[f[x][i]]>=dep[y])x=f[x][i];
	if(x==y)return x;
	for(int i=18;i>=0;i--)
		if(f[x][i]!=f[y][i])x=f[x][i],y=f[y][i];
	return f[x][0];
}
int dis(int x,int y){
	return dep[x]+dep[y]-(dep[lca(x,y)]<<1);
}
signed main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		scanf("%d",&h[i]);
	for(int i=1,x,y;i<n;i++)
		scanf("%d%d",&x,&y),e[h[x]].push_back(h[y]),e[h[y]].push_back(h[x]);
	dfs(n);
	for(int i=1;i<=n;i++)fa[i]=i;
	for(int u=1;u<=n;u++)
		for(int t:e[u]){
			int v=getfa(t);
			if(v<u)
				merge(u,v),dp[u]=max(dp[u],dp[v]+dis(u,v));
		}
	printf("%lld\n",dp[n]);
	return 0;
}
```

[record](https://www.luogu.com.cn/record/123285292)
