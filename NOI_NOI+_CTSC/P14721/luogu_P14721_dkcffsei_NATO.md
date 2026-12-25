简单题。

手玩下可以发现一个点不放海狸必须要用父亲或者任意一个儿子的海狸去搞它。

但是如果儿子的海狸要去搞儿子的儿子你这个儿子就不能搞这个空点了。

于是直接记录 $dp_{i,j,0/1,0/1}$，$i,j$ 表示 $i$ 这个子树放了 $j$ 个海狸，第一层 $0/1$ 表示 $i$ 是否放海狸，第二层 $0/1$ 若放海狸表示它是否需要填某个儿子，不放则表示是否需要钦定父亲点放海狸且来填它。

根据意义可以写出它们之间的转移，树上背包即可算出 $K\in[0,n]$ 的方案数。

时间复杂度 $O(n^2)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MOD=998244353;
ll n;
ll head[6005],cnt;
struct ed
{
	ll v,next;
}edge[12005];
void add(ll u,ll v)
{
	edge[++cnt].v=v;edge[cnt].next=head[u];head[u]=cnt;
	edge[++cnt].v=u;edge[cnt].next=head[v];head[v]=cnt;
}
ll dp[6005][6005][2][2],sz[6005];
ll ls[6005][2][2];
ll mol(ll x)
{
	return x>=MOD?x-MOD:x;
}
void dfs(ll id,ll fa)
{
	sz[id]=1;
	dp[id][1][1][0]=1;
	dp[id][0][0][1]=1;
	for(ll i=head[id];i;i=edge[i].next)
	{
		ll v=edge[i].v;
		if(v==fa)continue;
		dfs(v,id);
		memcpy(ls,dp[id],sizeof(dp[id]));
		memset(dp[id],0,sizeof(dp[id]));
		for(ll j=0;j<=sz[id];++j)
			for(ll k=0;k<=sz[v];++k)
			{
				dp[id][j+k][0][0]=mol(dp[id][j+k][0][0]+ls[j][0][1]*dp[v][k][1][0]%MOD);
				dp[id][j+k][0][0]=mol(dp[id][j+k][0][0]+ls[j][0][0]*mol(mol(dp[v][k][1][0]+dp[v][k][1][1])+dp[v][k][0][0])%MOD);
				dp[id][j+k][0][1]=mol(dp[id][j+k][0][1]+ls[j][0][1]*mol(dp[v][k][1][1]+dp[v][k][0][0])%MOD);
				dp[id][j+k][1][0]=mol(dp[id][j+k][1][0]+ls[j][1][0]*mol(dp[v][k][0][0]+mol(dp[v][k][1][0]+dp[v][k][1][1]))%MOD);
				dp[id][j+k][1][1]=mol(dp[id][j+k][1][1]+ls[j][1][1]*mol(dp[v][k][0][0]+mol(dp[v][k][1][0]+dp[v][k][1][1]))%MOD);
				dp[id][j+k][1][1]=mol(dp[id][j+k][1][1]+ls[j][1][0]*dp[v][k][0][1]%MOD);
			}
		sz[id]+=sz[v];
	}
}
std::vector<int> solve(int N, std::vector<int> U, std::vector<int> V)
{
	n=N;
	for(ll i=0;i<n-1;++i)add(U[i]+1,V[i]+1);
	dfs(1,0);
	vector<int>ans;
	for(ll i=0;i<=n;++i)ans.emplace_back(mol(dp[1][i][0][0]+mol(dp[1][i][1][1]+dp[1][i][1][0])));
	return ans;
}//至少要用 (n+1)/2 个点
//考虑记录本个点是否放置，是否钦定父亲必须放的方案数量 
```
