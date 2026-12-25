[Problem Link](https://www.luogu.com.cn/problem/P10682)

**题目大意**

> 给定 $n$ 个点 $m$ 条边的 DAG，求有多少种给每条边赋 $0/1$ 权值的方式使得任意两条起终点相同的路径权值和 $\bmod 2$ 都同余。
>
> 数据范围：$n,m\le 400$。

**思路分析**

很显然题目的要求就是对于任意两条 $u\to v$ 的路径，路径上所有边权异或和为 $0$，可以用高斯消元求解。

由于本题全填 $0$ 肯定是一组解，因此可以直接维护，不需要特判一些 Corner Case。

那么我们只要优化限制组数即可。

对每个起点 $u$ 分别考虑，根据经典结论，先求出一棵以 $u$ 为根的外向 dfs 树，设树上 $u\to v$ 的路径为 $T_u$，那么只要考虑恰经过一条非树边的环。

即对于一条非树边 $x\to y$，我们只要求 $T_x\oplus T_y\oplus w(x\to y)=0$，并且不难证明这是充分的。

对于任意一条路径，找到其中的第一条非树边 $x\to y$，根据限制，可以把到 $y$ 的路径等效成 $T_y$，递归进行此过程即可证明该路径合法。

那么此时总共只有 $\mathcal O(nm)$ 条限制，暴力插入并用  `bitset` 优化高斯消元维护。

时间复杂度 $\mathcal O\left(\dfrac{nm^3}\omega\right)$

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=405,MOD=1e9+7;
int n,m;
struct Edge { int v,id; };
vector <Edge> G[MAXN];
bool vis[MAXN];
bitset <MAXN> w,d[MAXN],x[MAXN];
void ins() {
	for(int i=1;i<=m;++i) if(w[i]) {
		if(!x[i].any()) return x[i]=w,void();
		else w^=x[i];
	}
}
void dfs(int u) {
	vis[u]=true;
	for(auto e:G[u]) {
		if(!vis[e.v]) d[e.v]=d[u],d[e.v].set(e.id),dfs(e.v);
		else w=d[u],w^=d[e.v],w.flip(e.id),ins();
	}
}
signed main() {
	scanf("%d%d",&n,&m);
	for(int i=1,u,v;i<=m;++i) scanf("%d%d",&u,&v),G[u].push_back({v,i});
	for(int i=1;i<=n;++i) {
		for(int u=1;u<=n;++u) d[u].reset(),vis[u]=false;
		dfs(i);
	}
	int ans=1;
	for(int i=1;i<=m;++i) if(!x[i].any()) ans=ans*2%MOD;
	printf("%d\n",ans);
	return 0;
}
```
