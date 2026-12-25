神仙 trick 题。

首先对于题面而言，每个点贪心的只会被填上 $0/1/c_u$ 的权值。

$0$：不选这个点，也不选它的子树。  
$1$：不选这个点，但会选它的子树。  
$c_u$：选这个点，有可能选它的子树。

不难想到树上背包，可是你会发现，再怎么优化也是 $O(nk^2)$。

但是他有个限制就是**只有选了父亲才能选其儿子节点**。

我们不妨把树的 dfn 序拍下来，从 dfn 小的到大的 dp。这样做是对的，因为儿子节点的 dfn 序一定大于其祖先节点的 dfn 序。

设 $dp_{i,j}$ 表示 dfn 序**小于** $i$ 的节点上放的奖金等于 $j$ 的最大积极性。对于节点 $u$，我们考虑贡献式的转移：

1. 填 $0$，跳过子树节点：$dp_{dfn_u+siz_u,j}=\max dp_{dfn_u,j}$。
2. 填 $1$，进入子树节点：$dp_{dfn_u+1,j+1}=\max dp_{u,j}$。
3. 填 $c_u$，该点有贡献，并进入子树：$dp_{dfn_u+1,j+c_u}=\max dp_{u,j}+p_u$。

注意，要**在 dfn 上从小到大枚举**进行 dp。dp 的初始值，除了$dp_{1,0}=0$ 外，其他的都要设为 $-\infin$。最后的答案为 $\max_{0\le j\le k} dp_{n+1,j}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5005;
int n,c[N],p[N],k;
int dp[N][N];
int dfn[N],siz[N],seg[N],tot;
vector<int>e[N];
void upd(int &x,int y){
	if(y>x) x=y;
}
void dfs(int u){
	siz[u]=1,dfn[u]=++tot;
	seg[tot]=u;
	for(int v:e[u]){
		dfs(v);
		siz[u]+=siz[v];
	}
}
int main(){
	cin>>n>>k;
	for(int i=2,x;i<=n;i++){
		cin>>x;
		e[x].push_back(i);
	}
	for(int i=1;i<=n;i++) cin>>p[i];
	for(int i=1;i<=n;i++) cin>>c[i];
	dfs(1);
	memset(dp,-0x3f,sizeof(dp));
	dp[1][0]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=k;j++){
			upd(dp[i+siz[seg[i]]][j],dp[i][j]);
			if(j+1<=k) upd(dp[i+1][j+1],dp[i][j]);
			if(j+c[seg[i]]<=k) upd(dp[i+1][j+c[seg[i]]],dp[i][j]+p[seg[i]]);
		}
	}
	int ans=0;
	for(int i=0;i<=k;i++) upd(ans,dp[n+1][i]);
	cout<<ans;
	return 0;
}
```
