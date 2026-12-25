## 思路

考虑 DP，设 $f_{i,j}$ 表示在 $i$ 为根的子树中，将子树内的数映射到 $1\sim sz_i$，$i$ 填的数为 $j$ 的方案数。

将 $u$ 的一个儿子 $v$ 合并到子树中。设从 $f_{u,i}$ 转移到了 $f_{u,j}$，则需要从 $sz_v$ 个数中前 $j-i$ 个填入 $i$ 之前，剩下 $sz_v-j+i$ 个数填在 $i$ 之后。这部分的方案数显然为 $\binom{j-1}{i-1}\binom{sz_u+sz_v-j}{sz_u-j}$。

此时考虑 $a_u>a_v$ 意味着什么，其实就是 $v$ 在其子树中的排名小于等于 $j-i$，也就是说还有一部分转移的系数为 $\sum\limits_{k=1}^{j-i}f_{v,k}$，$a_u<a_v$ 的情况同理。

注意到可以前缀和优化这个过程，且 $j\le i+sz_v$，根据树上背包的复杂度分析，时间复杂度为 $O(n^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3005,mod = 1e9+7;
int n,c[N][N],f[N][N],sz[N];
char ch[N];
vector<int> g[N];
void dfs(int u,int fa)
{
	f[u][1] = 1,sz[u] = 1;
	for(auto v:g[u])
	{
		if(v==fa) continue;
		dfs(v,u);
		for(int i = sz[u];i;i--)
		{
			int tmp = f[u][i];
			f[u][i] = 0;
			for(int j = 0;j<=sz[v];j++)
			{
				int now = tmp*c[i+j-1][i-1]%mod*c[sz[u]+sz[v]-(i+j)][sz[u]-i]%mod;
				if(ch[v]=='<') now = now*(f[v][sz[v]]-f[v][j]+mod);
				else now = now*f[v][j];
				(f[u][i+j]+=now)%=mod;
			}
		}
		sz[u]+=sz[v];
	}
	for(int i = 1;i<=sz[u];i++)
		f[u][i] = (f[u][i-1]+f[u][i])%mod; 
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	c[0][0] = 1;
	for(int i = 1;i<N;i++)
	{
		c[i][0] = 1;
		for(int j = 1;j<N;j++) 
			c[i][j] = (c[i-1][j-1]+c[i-1][j])%mod;
	}
	cin>>n;
	for(int i = 2,x;i<=n;i++)
		cin>>x>>ch[i],g[x].push_back(i);
	dfs(1,0);
	cout<<f[1][n];
	return 0;
}
```
