题意：一棵树上有一些物品，做多重背包且选的物品点必须是树上的连通块。点数 500，背包体积 4000。**注意每种物品最多 100 个，体积最多 4000，即物品总体积很大。**

看到连通块考虑是否可以在最浅点树形 DP。很遗憾，物品总体积很大，直接做合并两棵子树是 $\Theta(v^2)$，但是背包体积很小有一些启发。

看到连通块想到点分治（不知道题解怎么想到的），因为连通块可以像路径一样经过或不经过重心来区分再向下分治。我们考虑在一棵分治子树内如何 `DP`。

（以下是这种思路可能的来源，可以跳过直接看如何 `DP`）肯定要选根，然后考虑第一棵子树的根选不选，不选则只用考虑其它子树，选则继续望下考虑。发现不同子树并不干扰，于是可以按照 $dfn$ 序从大到小 `DP`。

按照 $dfn$ 序从大到小 `DP`。记 $l_i,r_i$ 表示 $i$ 子树 $dfn$ 区间的左右端点，$pos$ 是满足 $pos_{l_i}=i$ 的数组。记 $f_{i,j}$ 表示从后往前考虑到 $pos_i$，体积为 $j$，且选一个点必选所有祖先当中 $dfn$ 大于等于 $i$ 的点。如果选 $pos_i$，从 $f_{i+1}$ 传过来+单调队列优化即可（注意**一定要选**），否则继承 $f_{r_{pos_i}+1}$。分治子树内复杂度 $\Theta(nv)$，加上点分治的 $\log$ 总复杂度为 $\Theta(nv\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 510, M = 4010;

int n, m, vis[N], sz[N], mx[N], rt, w[N], c[N], d[N], f[N][M], sd[N], ans, l[N], r[N], pos[N], dfn, q[M], h, t;
vector<int>g[N];

void grt(int x, int fa, int t)
{
	sz[x] = 1, mx[x] = 0;
	for(auto j:g[x]) if(j!=fa&&!vis[j])
		grt(j,x,t), sz[x] += sz[j], mx[x] = max(mx[x],sz[j]);
	mx[x] = max(mx[x],t-sz[x]);
	if(mx[x]<mx[rt]) rt = x;
}

void getdfn(int x, int fa)
{
	pos[l[x]=++dfn] = x;
	for(auto j:g[x]) if(j!=fa&&!vis[j]) getdfn(j,x);
	r[x] = dfn;
}

void slv(int x)
{
	vis[x] = 1;
	dfn = 0, getdfn(x,0);
	int i, j, k;
	for(i=0;i<=m;i++) f[dfn+1][i] = 0;
	for(i=dfn;i;i--)
	{
		for(j=0;j<=m;j++) f[i][j] = f[r[pos[i]]+1][j];
		for(j=0;j<c[pos[i]];j++)
		{
			h = 1, t = 0;
			for(k=j;k<=m;k+=c[pos[i]])
			{
				while(h<=t&&q[h]<k-c[pos[i]]*d[pos[i]]) h++;
				if(h<=t) f[i][k] = max(f[i][k],f[i+1][q[h]]+(k-q[h])/c[pos[i]]*w[pos[i]]);
				while(h<=t&&f[i+1][q[t]]+(k-q[t])/c[pos[i]]*w[pos[i]]<=f[i+1][k]) t--;//必须选所以要后插入 
				q[++t] = k;
			}
		}
	}
	ans = max(ans,f[1][m]);
	for(auto j:g[x]) if(!vis[j]) rt = 0, grt(j,0,sz[j]), slv(rt);
}

int Main()
{
	int a, b, i;
	cin>>n>>m;
	for(i=1;i<=n;i++) cin>>w[i];
	for(i=1;i<=n;i++) cin>>c[i];
	for(i=1;i<=n;i++) cin>>d[i];
	for(i=1;i<=n;i++) g[i].clear(), vis[i] = 0;
	for(i=1;i<n;i++) cin>>a>>b, g[a].emplace_back(b), g[b].emplace_back(a);
	mx[0] = 1e9, ans = rt = 0, grt(1,0,n);
	slv(rt);
	cout<<ans<<'\n';
	return 0;
}
int main(){ios::sync_with_stdio(0);int t;cin>>t;while(t--)Main();return 0;}
```
