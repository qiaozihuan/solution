## 题解

一个状态不是很好想的 dp。

刚开始考虑以为是计数，不过有一些启发：发现一个水豚只能负责相邻的两个位置，由此可以设计出 dp 状态。

设置 $dp_{i,j,0/1/2}$。

-   $dp_{i,j,0}$：在 $i$ 的子树内，设置 $j$ 个水豚，且 $i$ 不被覆盖（等待父节点覆盖）。
-   $dp_{i,j,1}$：在 $i$ 的子树内，设置 $j$ 个水豚，且 $i$ 被覆盖（被子节点覆盖）。
-   $dp_{i,j,2}$：在 $i$ 的子树内，设置 $j$ 个水豚，且 $i$ 被覆盖，还可以额外覆盖一个（子节点和父节点都可以选择）。

跑一个树形背包。

考虑转移：

$$
\begin{aligned}
dp_{u,i+j,0} &= dp_{u,i,0} \times dp_{v,j,1} \\
dp_{u,i+j,1} &= dp_{u,i,0} \times dp_{v,j,2} + dp_{u,i,1} \times (dp_{v,j,1} + dp_{v,j,2}) + dp_{u,i,2} \times dp_{v,j,0} \\
dp_{u,i+j,2} &= dp_{u,i,2} \times (dp_{v,j,1} + dp_{v,j,2})
\end{aligned}
$$

-   $u$ 的状态为 $0$，说明只能找父节点覆盖，子节点不能拥有覆盖能力。
-   $u$ 的状态变为 $1$，第一种情况是原来状态为 $0$，然后被子节点覆盖；第二种情况是原来状态就为 $1$，此时不必要用子节点覆盖，但是也不能覆盖子节点；第三种情况是原来为 $2$，但是由于要覆盖子节点，变成了 $1$。
-   $u$ 的状态为 $2$，说明子节点不必被它覆盖。

最后

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6005,mod=998244353;
vector<int>gg[N];
int sz[N],f[N][N][3],g[N][3];
void dfs(int u,int fa){
	sz[u]=1;
	f[u][0][0]=1,f[u][1][2]=1;
	for(int v:gg[u]){
		if(v==fa)continue;
		dfs(v,u);
		for(int i=0;i<=sz[u];i++)g[i][0]=f[u][i][0],g[i][1]=f[u][i][1],g[i][2]=f[u][i][2],f[u][i][0]=f[u][i][1]=f[u][i][2]=0;
		for(int i=0;i<=sz[u];i++){
			for(int j=0;j<=sz[v];j++){
				f[u][i+j][0]=(f[u][i+j][0]+1ll*g[i][0]*f[v][j][1]%mod)%mod;
				f[u][i+j][1]=((f[u][i+j][1]+1ll*g[i][0]*f[v][j][2]%mod)%mod+1ll*g[i][1]*((f[v][j][1]+f[v][j][2])%mod)%mod+1ll*g[i][2]*f[v][j][0]%mod)%mod;
				f[u][i+j][2]=(f[u][i+j][2]+1ll*g[i][2]*((f[v][j][1]+f[v][j][2])%mod)%mod)%mod;
			}
		}
		sz[u]+=sz[v];
	}
}
vector<int>solve(int N,vector<int>U,vector<int>V){
	for(int i=0;i<N;i++){
		gg[i].clear();
		sz[i]=0;
		for(int j=0;j<=N;j++)f[i][j][0]=f[i][j][1]=f[i][j][2]=0;
	}
	for(int i=0;i<N-1;i++){
		gg[U[i]].push_back(V[i]);
		gg[V[i]].push_back(U[i]);
	}
	dfs(0,-1);
	vector<int>ans(N+1);
	for(int i=0;i<=N;i++)ans[i]=(f[0][i][1]+f[0][i][2])%mod;
	return ans;
}
```
