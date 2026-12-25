### [P4657 [CEOI2017] Chase](https://www.luogu.com.cn/problem/P4657)

暴力很好想，令 $dp_{i,j}$ 表示以某个点为根，到 $i$ 的路途中放了 $j$ 个磁铁的最大差值。显然在一个节点放一个磁铁可以获得它所有儿子的 $f$ 之和的差值。那么转移方程为 $dp_{i,j}=\max (dp_{fa,j},dp_{fa,j-1}+s_{i})$，其中 $s_{i}$ 表示 $i$ 的所有儿子的 $f$ 之和。但是这样的复杂度是 $O(n^2v)$ 的，不能接受。

转移的 $O(nv)$ 不太好优化，只能优化枚举的复杂度，因此我们只能固定一个根节点，不妨令它为 $1$ 号节点。既然不能枚举起点，那么我们只能去考虑路径。显然，最终答案的路径要么是一直向上或者一直向下，要么就在一个节点拐弯，套路地，我们考虑这个拐点。这样的话我们就要知道向下的最大值和从下面上来的最大值。于是令 $f_{i,j,0/1}$ 表示从 $i$ 到 $i$ 的子树中的某个点，放了 $j$ 个磁铁的最大差值。这里默认 $i$ 是从一个节点走过来的，即它不是起点。令 $g_{i,j,0/1}$ 表示从 $i$ 的子树中的某个点到 $i$，放了 $j$ 个磁铁的最大差值。

转移就是: 

$$f_{i,j,0}=\max(f_{son,j,0},f_{son,j,1})$$

$$g_{i,j,0}=\max(g_{son,j,0},g_{son,j,1})$$

这两个和好理解，因为 $i$ 不放磁铁，所以直接继承就可以。

$$f_{i,j,1}=\max(f_{son,j-1,0},f_{son,j-1,1})+s_{i}$$

$$g_{i,j,1}=\max(g_{son,j-1,0},g_{son,j-1,1})+s_{i}-a_{son}+a_{fa}$$

这里的 $a$ 就是铁球个数。这两个也很好理解。因为 $i$ 要放，所以加上在 $i$ 放的贡献。从 $i$ 下去贡献还是 $s_{i}$，但是从下面上来贡献就要稍微改变一下。

初始的时候把 $g_{i,1,1}$ 赋成 $s_{i}+a_{fa}$，表示从 $i$ 走到 $i$。那为什么不把 $f_{i,1,1}$ 也赋成这个呢？因为前面说了，默认 $i$ 不是起点。并且，我们还要把 $f_{i,0,1}$ 和 $g_{i,0,1}$ 赋成负无穷，因为这是不合法的状态。

下面考虑更新答案。前面说了，我们考虑道路的拐点，因此我们在合并子节点的时候去更新答案。更新答案的方式有两种：

$$ans=\max(f_{i,x,0},f_{i,x,1}+a_{fa}-a_{son})+\max(g_{son,y,0},g_{son,y,1}),\forall x+y \leq v$$

$$ans=\max(g_{i,x,0},g_{i,x,1})+\max(f_{son,y,0},f_{son,y,1}),\forall x+y \leq v$$

第一种是从当前这个儿子的子树里上来，然后下到之前的某个儿子的子树中。因为是从儿子上来的，所以放磁铁的收益要变一下。第二种是从之前的某个儿子的子树里上来，然后下到当前的儿子的子树里。但是我们会发现，这样需要枚举 $x,y$，时间复杂度就变成 $O(v^2)$ 的了，无法接受。于是我们可以倒序枚举 $y$，这样的话就可以不断更新关于 $x$ 的前缀最大值，复杂度变为 $O(v)$。

code
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+10,M=110;
int n,m;
ll ans;
int a[N];
ll f[N][M][2],g[N][M][2];
vector<int> to[N];
void dfs(int x,int fa)
{
	f[x][0][1]=g[x][0][1]=-1e16;
	ll sum=0;
	for (int y:to[x])
    {
		if (y==fa) continue;
		dfs(y,x);
		sum+=a[y];
	}
	g[x][1][1]=sum+a[fa];
	for (int y:to[x])
    {
		if (y==fa) continue;
		ll maxf=-1e16,maxg=-1e16;
		for (int j=m;j>=0;--j)
        {
			maxf=max(maxf,max(f[x][m-j][0],f[x][m-j][1]+a[fa]-a[y]));
			maxg=max(maxg,max(g[x][m-j][0],g[x][m-j][1]));
			ans=max(ans,maxg+max(f[y][j][0],f[y][j][1]));
			ans=max(ans,maxf+max(g[y][j][0],g[y][j][1]));
		}
		for (int j=1;j<=m;++j)
        {
			f[x][j][0]=max(f[x][j][0],max(f[y][j][0],f[y][j][1]));
			g[x][j][0]=max(g[x][j][0],max(g[y][j][0],g[y][j][1]));
			f[x][j][1]=max(f[x][j][1],max(f[y][j-1][0],f[y][j-1][1])+sum);
			g[x][j][1]=max(g[x][j][1],max(g[y][j-1][0],g[y][j-1][1])+sum-a[y]+a[fa]);
		}
	}
}
int main()
{
	scanf("%d%d",&n,&m);
	for (int i=1;i<=n;++i) scanf("%d",&a[i]);
	for (int i=1;i<n;++i)
    {
        int u,v;
		scanf("%d%d",&u,&v);
		to[u].push_back(v);
		to[v].push_back(u);
	}
	dfs(1,0);
	printf("%lld\n",ans);
    return 0;
}
```
