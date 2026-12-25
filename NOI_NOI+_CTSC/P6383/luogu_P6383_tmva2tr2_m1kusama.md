首先注意到每个点的父节点编号都大于他的编号这个性质。

手玩一下性质，观察下图：
![](https://cdn.luogu.com.cn/upload/image_hosting/8neqfp6m.png)

考虑断掉边 $(5,7)$，那么原图被分成了两个联通块，其中 $5,2,1$ 所在的联通块的最大点是 $5$，另一个联通块的最大点是 $7$。那么在新生成的图中就有 $(5,7)$ 这条边。

再割一条试试。这次断掉边 $(3,6)$，发现新生成的图中要连 $(3,7)$ 这条边。

发现规律：根据上文性质，每个联通块都是深度最小的点之间连边。给边定向，规定深度大的点向深度小的点连边，那么一个点可以连的边只能是祖先节点。

但是发现这个限制太松了。再深挖性质，发现这样一种情况是非法的：

![](https://cdn.luogu.com.cn/upload/image_hosting/zr4co4ph.png)

发现无论什么删边顺序都不能使得这两条相交的边同时出现。

考虑证明：

若 $(1,3)$ 边出现，那么 $(1,2)$ 这条边就得先于 $(2,3)$ 删除。

若 $(2,4)$ 边出现，那么 $(2,3)$ 这条边就得先于 $(3,4)$ 删除。

所以 $(1,2)$ 要先于所有边删除，那么必定出现 $(1,4)$ 这条边，矛盾。
 
得出结论：在新图上，若一个点 $u$ 向祖先节点 $f$ 连边，那么 $u$ 的后代 $v$ 必不能向处于 $u$ 到 $f$ 链上的点连边。

那么新树生成的方案数就转化为了合法的连边方案数。

设 $dp_{i,j}$ 表示 $i$ 点向祖先连边，只有 $j$ 个点可连。

考虑枚举 $i$ 向 $k$ 连边，那么后代能连的点只有 $(dep_k-1)+1$。其中 $+1$ 是因为后代还可以连 $i$。

写出转移：
$$dp(x,i)=\prod_{y \in xson}\sum_{k=0}^{i-1} dp(y,i-j)$$

使用前缀和优化上式后半部分的求和，时间复杂度 $O(n^2)$。

代码参考：

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
using namespace std;
const int N=3e3+10,mod=998244353;
int M(int x){
	if(x>=mod)return x%mod;
	if(x<0)return (x%mod+mod)%mod;
	return x;
}
int n,ans=1;
vector<int>e[N];
int dp[N][N];
int sum[N][N];
void dfs(int now,int fa){
	for(int i=1;i<=n;i++)dp[now][i]=1;
	if(now==n)dp[now][0]=1;
	for(auto it:e[now]){
		if(it==fa)continue;
		dfs(it,now);
		for(int i=1;i<=n;i++){
			dp[now][i]=M(dp[now][i]*sum[it][i+1]);
		}
	}
	sum[now][1]=dp[now][1];
	for(int i=2;i<=n;i++){
		sum[now][i]=M(dp[now][i]+sum[now][i-1]);
	}
}

void solve(){
	cin>>n;
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(n,0);
	for(auto it:e[n])ans=M(ans*dp[it][1]);
	cout<<ans;
}
signed main(){
//	freopen("reflection.in","r",stdin);
//	freopen("reflection.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	int T=1;
//	cin>>T;
	while(T--)solve();
}
```
