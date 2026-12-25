小清新思维题。

原问题不是很好做，转化成求最大的 $k$ 使得存在 $H$ 为 $G$ 的超图，满足 $H$ 是 $k$ 边连通的，$H$ 中移除 $G$ 中所有边之后不连通。

考虑 $H$ 一定可以写成 $G\cup H'$ 的形式，其中 $H'$ 不连通。$H'$ 不连通，等价于可以把 $H'$ 的点集划分成两个集合 $S,T$，满足 $S,T$ 之间没有边。然后我们考虑假设已经分配好 $G$ 中每个点位于 $S,T$ 中的某个之后的 $k$ 最大是多少。

记 $cross(S,T)$ 表示在 $G$ 中，$S,T$ 之间的边数。

显然 $k\leq cross(S,T)$，因为删除所有 $G$ 中 $S,T$ 之间的边后 $H$ 显然不连通。

只需要让 $H'$ 在 $S,T$ 中的部分都是一个 $\geq k+2$ 阶的完全图即可取到这个上界，显然可以做到，所以 $k=cross(S,T)$。

于是现在问题就变成，最大化 $cross(S,T)$，这等价于删去 $G$ 中的一些边，使得其成为一个二分图，最大化剩余边数。显然每个奇环都必须被删至少一条边，又因为 $G$ 是仙人掌，任意两个简单环不相交，于是直接边数减奇环数即可，dfs 一遍即可求出。

因为最开始的那个转化所以最后还要加一。

代码很简短。

```cpp
#include<bits/stdc++.h>
#define N 100009
using namespace std;
basic_string<int> g[N];
int dep[N];
int n,m;
void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	for(int v:g[u]){
		if(v==fa)continue;
		if(dep[v]){
			if(((dep[u]^dep[v]^1)&1)&&dep[v]<dep[u])--m;
		}
		else dfs(v,u);
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1,x,y;i<=m;i++)cin>>x>>y,g[x]+=y,g[y]+=x;
	for(int i=1;i<=n;i++)if(!dep[i])dfs(i,0);
	cout<<m+1<<"\n";return 0;
} 
```
