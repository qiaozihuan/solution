题解区怎么要么是生成函数，要么要转成括号串啊。

## 思路

因为阶段二和阶段三是独立的，所以问题可以转化为，令 $s$ 表示所有的 $Y$ 对应的标记点最小的标记方案数的和，$c$ 表示 $Y$ 的个数，则答案为 $\frac{s}{c2^n}$。

先考虑如何 $s$。

限制这棵树要标记多少个点的，肯定是这棵树很多个极小且不交的子树，每个子树都对应一个 $X$。考虑先求出每个 $X_i$ 的贡献，再用单点合并起来。

对于一个 $X_p$，设 $f_{u,i,0/1}$ 表示以 $u$ 为根的子树，有 $i$ 个点被标记，且是否存在标记点的不在没有被其他同构的树覆盖的子树内。初始时 $f_{u,1,1}=f_{u,0,0}=1$。

转移就是合并儿子 $v$，具体的，$f_{u,i,x}\times f_{v,j,y}\to f'_{u,i+j,x\vee y}$。

合并完所有的儿子后，若当前子树和其他的某个 $X_{q}$ 同构，此时 $i<c_q$ 的不合法，$i=c_q$ 时第三维恒为 $0$。

求 $f$ 的复杂度是 $O(n^2)$，并且需要判断 $O(n^2)$ 次子树是否同构。

令待选集合由很多个二元组 $(x,y)$ 组成，表示有一个大小为 $x$ 的树，且放标记点的方案数为 $y$。

首先待选集合里肯定有 $(sz_p,f_{rt_p,c_p,1})$。

若状态的第三维是 $0$，说明 $Y$ 的拆分方式不包含 $X_p$。但对于 $j<c_p$ 的情况，这是不合法的，需要去掉，加入 $(sz_p,-f_{rt_p,j,0})$ 即可。

容易证明，待选集合中所有大小相同的树是可以合并在一起的，直接把方案数相加即可。所以待选集合只有 $O(n)$ 个树。

现在我们要做的，就是在待选集合里有顺序的选择一些树（每棵树可以选多次），然后再用单点把这些树合起来，求方案数。

设 $g_{i,0/1}$ 表示，大小为 $i$，是否加入了一个单点的方案数。初始时对于待选集合里的 $(x,y)$，有 $g_{x,0}=y$。

转移时，可以给当前树的根加入一个父亲，或者把另一个子树合并到当前的树上（此时树必须有一个单点）。所以转移如下：

$$
g_{i,0}+g_{i,1}\to g_{i+1,1}\\
g_{i,1}\times (g_{j,0}+g_{j,1})\times[i>1]->g_{i+j,1}
$$

最后的答案即为 $g_{n,0}+g_{n,1}$，具体实现的时候需要注意一下转移顺序。

最后考虑如何求 $c$，也非常简单，求一次待选集合为空的方案数即可。

时间复杂度 $O(n^3)$，如果写了树哈希做到 $O(1)$ 判断树同构的话就是 $O(n^2)$ 的。

注意给出的 $X$ 可能有同构的。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 405,mod = 998244353;
inline int qpow(int x,int y)
{
	int res = 1;
	while(y)
	{
		if(y&1) res = res*x%mod;
		y>>=1;
		x = x*x%mod;
	}
	return res;
}
int n,k,c[N],rt[N],ok[N];
vector<int> g[N];
bool dfs(int u1,int u2)
{
	if(g[u1].size()!=g[u2].size()) return 0;
	for(int i = 0;i<g[u1].size();i++)
		if(!dfs(g[u1][i],g[u2][i])) return 0;
	return 1;
}
int id,f[N][N][2],sz[N],tmp[N][2];
void dfs(int u)
{
	f[u][0][0] = f[u][1][1] = sz[u] = 1;
	for(auto v:g[u])
	{
		dfs(v);
		for(int i = 0;i<=sz[u];i++)
			for(int x = 0;x<2;x++)
				for(int j = 0;j<=sz[v];j++)
					for(int y = 0;y<2;y++)
						(tmp[i+j][x|y]+=f[u][i][x]*f[v][j][y])%=mod; 
		sz[u]+=sz[v];
		for(int i = 0;i<=sz[u];i++)
			for(int x = 0;x<2;x++)
				f[u][i][x] = tmp[i][x],tmp[i][x] = 0;
	}
	for(int i = 1;i<=k;i++)
	{
		if(i==id||!ok[i]) continue;
		if(dfs(rt[i],u))
		{
			for(int j = 0;j<c[i];j++)
				for(int x = 0;x<2;x++)
					f[u][j][x] = 0;
			(f[u][c[i]][0]+=f[u][c[i]][1])%=mod;
			f[u][c[i]][1] = 0;
		}
	}
}
int h[N][2];
inline int solve()
{
	for(int i = 1;i<=n;i++) h[i][1] = 0;
	h[1][1] = 1;
	for(int i = 1;i<=n;i++)
	{
		for(int j = 2;j<i;j++)
			(h[i][1]+=h[j][1]*(h[i-j][0]+h[i-j][1]))%=mod;
		(h[i+1][1]+=h[i][0]+h[i][1])%=mod;
	}
	return (h[n][0]+h[n][1]);
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	int cnt = 0;
	for(int i = 1,len;i<=k;i++)
	{
		cin>>len>>c[i];
		rt[i] = cnt+1;
		for(int j = 1,x,y;j<=len;j++)
		{
			cin>>x;
			while(x--) cin>>y,g[cnt+j].push_back(cnt+y);
		}
		cnt+=len;
		ok[i] = 1;
		for(int j = 1;j<i;j++)
			if(ok[j]&&dfs(rt[j],rt[i]))
			{
				ok[i] = 0,c[j] = max(c[j],c[i]);
				break;
			}
	}
	for(int i = 1;i<=k;i++)
		if(ok[i])
		{
			id = i;
			dfs(rt[i]);
			for(int j = 0;j<c[i];j++)
				(h[sz[rt[i]]][0]+=mod-f[rt[i]][j][0])%=mod;
			(h[sz[rt[i]]][0]+=f[rt[i]][c[i]][1])%=mod;
		}
	int ans1 = solve();
	for(int i = 1;i<=n;i++) h[i][0] = 0;
	int ans2 = solve();
	cout<<ans1*qpow(ans2*qpow(2,n)%mod,mod-2)%mod;
	return 0;
}
```
