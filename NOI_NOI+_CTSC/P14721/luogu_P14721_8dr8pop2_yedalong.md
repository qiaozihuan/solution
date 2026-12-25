瓶颈在于判定，我不会判定真是菜完了。

思考一只水豚可以管几个温泉。答案是两个，原因是如果管三个的话完全可以通过扔一个橘子把其引走使其管不到剩下的温泉。

那么接下来就简单了，发现 $n\le6000$，直接做一个树上背包即可。

说下背包的细节。考虑 $f_{i,j,0/1,0/1}$，表示以 $i$ 为根的子树，在这个子树中放置了 $j$ 个橘子，并且根节点没放置橘子/放置橘子，没放置橘子的话没被儿子管到/被儿子管到，放置橘子的话负责管儿子/管父亲。

根据定义写出转移式：
$$
\begin{aligned}
&f_{u,i+j,0,0}=f_{u,i,0,0}\times(f_{v,j,1,0}+f_{v,j,0,1})\\
&f_{u,i+j,0,1}=f_{u,i,0,1}\times(f_{v,j,1,0}+f_{v,j,0,1}+f_{v,j,1,1})+f_{u,i,0,0}\times f_{v,j,1,1}\\
&f_{u,i+j,1,0}=f_{u,i,1,0}\times(f_{v,j,1,0}+f_{v,j,0,1}+f_{v,j,1,1})+(f_{u,i,0,0}+f_{u,i,0,1})\times f_{v,j-1,0,0}\\
&f_{u,i,1,1}=f_{u,i-1,0,0}+f_{u,i-1,0,1}
\end{aligned}
$$
然后就结束了，空间记得稍微卡一下。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=6e3+5,mod=998244353;
int n,u,v,siz[N],dp2[N][2][2];//i,j,1/0,1/0 表示以 i 为子树，有 j 个水豚，根节点放/不放，不放的话根节点有/没有被其儿子的水豚覆盖，放的话根节点父亲有/没有被根的水豚覆盖 
/*
dp u,i,0,0=dp u,i-j,0,0 * (dp v,j,0,1 + dp v,j,1,0)
dp u,i,0,1=dp u,i-j,0,1 * (dp v,j,0,1 + dp v,j,1,0 + dp v,j,1,1) + dp u,i-j,0,0 * dp v,j,1,1
dp u,i,1,0=dp u,i-j,1,0 * (dp v,j,0,1 + dp v,j,1,0 + dp v,j,1,1) + (dp u,i-j,0,0 + dp u,i-j,0,1) * dp v,j-1,0,0
dp u,i,1,1=dp u,i-1,0,0 + dp u,i-1,0,1
*/ 
vector<int> edge[N],dp[N][2][2],ans;
void dfss(int u,int f){
	siz[u]=1;
	for(int v:edge[u]) if(v!=f) dfss(v,u),siz[u]+=siz[v];
}
void dfs(int u,int f){
	siz[u]=1;
	if(edge[u].size()-(f>0)==0){
		dp[u][0][0][0]=dp[u][1][1][1]=1;
		return;
	}
	dp[u][0][0][0]=1;
	for(int v:edge[u]){
		if(v==f) continue;
		dfs(v,u);
		memset(dp2,0,sizeof dp2);
		for(int i = 0;i<=siz[u];i++){
			for(int j = 0;j<=siz[v];j++){
				int tmp=(dp[v][0][1][j]+dp[v][1][0][j])%mod;
				(dp2[i+j][0][0]+=1ll*dp[u][0][0][i]*tmp%mod)%=mod;
				(dp2[i+j][0][1]+=(1ll*dp[u][0][1][i]*(tmp+dp[v][1][1][j])%mod+1ll*dp[u][0][0][i]*dp[v][1][1][j]%mod)%mod)%=mod;
				(dp2[i+j][1][0]+=(1ll*dp[u][1][0][i]*(tmp+dp[v][1][1][j])%mod+1ll*(dp[u][0][0][i]+dp[u][0][1][i])*(j?dp[v][0][0][j-1]:0)%mod)%mod)%=mod; 
			}
		}
		siz[u]+=siz[v];
		for(int i = 1;i<=siz[u];i++)
			dp[u][0][0][i]=dp2[i][0][0],
			dp[u][0][1][i]=dp2[i][0][1],
			dp[u][1][0][i]=dp2[i][1][0];
        dp[u][0][0][0]=0;
	}
	for(int i = siz[u];i>=1;i--) dp[u][1][1][i]=(dp[u][0][0][i-1]+dp[u][0][1][i-1])%mod;
} 
vector<int> solve(int N,vector<int> U,vector<int> V){
	n=N;
	for(int i = 0;i<n-1;i++) u=U[i],v=V[i],u++,v++,edge[u].push_back(v),edge[v].push_back(u);
	dfss(1,0);
	for(int i = 1;i<=n;i++)
		dp[i][0][0].resize(siz[i]+5,0),
		dp[i][1][0].resize(siz[i]+5,0),
		dp[i][0][1].resize(siz[i]+5,0),
		dp[i][1][1].resize(siz[i]+5,0);
	dfs(1,0);
//	for(int i = 1;i<=n;i++)
//		for(int j = 0;j<=siz[i];j++)
//			cout<<i<<' '<<j<<' '<<dp[i][0][0][j]<<' '<<dp[i][0][1][j]<<' '<<dp[i][1][0][j]<<' '<<dp[i][1][1][j]<<'\n';
	for(int i = 0;i<=n;i++) ans.push_back(((long long)dp[1][0][1][i]+dp[1][1][0][i]+dp[1][1][1][i])%mod);
	return ans;
}
