# P5243 [USACO19FEB] Moorio Kart P题解
首先，发现 $n$ 最大只有1500，可以考虑通过暴力dfs的方式求出每个连通块内的所有路径长，这样我们就将问题转换为了有$k$个集合，从每个集合中选出恰好一个数，求和后再加上 $kx$ 后大于等于 $y$ 的方案数。

考虑通过 dp 求解，设 $A_i$ 表示第 $i$ 个连通块内所有路径长所构成的集合，$cnt_{i,j}$ 表示在 $A_i$ 中，路径长为 $j$ 的路径数量，$sum_{i,j}$ 表示在 $A_i$ 中，路径长为 $j$ 的路径长的和，$dp_{i,j}$ 表示已在前 $i$ 个区间进行选择，累加和为 $j$ 的方案数，$f_{i,j}$ 表示已在前表示已在前 $i$ 个区间进行选择，累加和为 $j$ 的所有方案的累加和。则有下面转移方程。
$$
dp_{i,j} \gets \sum_{l \in A_i} dp_{i-1,j-l}
$$
$$
f_{i,j} \gets \sum_{l \in A_i} dp_{i-1,j-l} \times sum_{i,l} + f_{i-1,j-l} \times cnt_{i,l}
$$
边界条件为 $dp_{0,xk} \gets 1$，$f_{0,xk} \gets xk$。
因为环之间连边顺序不同也被视作不同的方案，同时环的逆时针方向与顺时针方向是对称的，所以答案为$\frac{（k-1)!}{2} \times  \sum_{i\ge y} f_{n,i}$
这里解释一下第二条转移方程，第一项是原本的方案数乘上当前选的路径长的累加和，第二项为原本的累加和乘上当前路径长的方案数。可能会有读者好奇，为什么不能第二条转移方程不能写为
$$
f_{i,j} \gets dp_{i,j} \times j
$$
这样目前固然也是正确的，但不利于接下来对时间复杂度的优化。

接下来让我们来分析时间复杂度。
首先，dfs 预处理出每个连通块内的路径大小的复杂度为 $O(n^2)$，最大路径长度约为 $O(nD)$，对于大小不超过 $\sqrt{n}$ 的连通块，路径总长度最d多有 $n\sqrt{n}$ 种，对于大小大于 $\sqrt{n}$ 的连通块，最多有 $\sqrt{n}$ 个，所以这类连通块总路径长度种数为 $O(\sqrt{n} nD)$，故 dp 状态数为 $O(\sqrt{n}nD)$，同时每个状态的转移需要枚举所有路径长度，故最终复杂度为 $O(\sqrt{n}n^2D^2)$，显然是不可行的，需要优化。
看上去，状态数相对更容易优化，考虑从减少状态数入手。既然我们最终只要求路径长度大于等于 $y$ 的路径长度和，所以路径长度大于 $y$ 的路径与路径长度等于 $y$ 的路径是等价的，可以将长度大于 $y$ 的路径视作长度等于 $y$ 的路径，采用类似状态压缩的技巧，将大于 $y$ 的路径长度压缩至 $y$，这样总状态数压缩至 $O(\sqrt {n} (n+y))$,转移复杂度压至 $O(y)$，总复杂度为 $O(\sqrt{n}(n+y)y)$。相信到了这里，读者对第二条转移方程的疑惑也就解开了。

附上代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
typedef unordered_map<int,int> umpii;
typedef unordered_map<ll,ll> umpll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef priority_queue<int,vector<int>,greater<int> > pqi;
typedef priority_queue<ll,vector<ll>,greater<ll> > pql;
# define mpr make_pair
#define FT first
#define SD second
#define pb push_back
const int inf=0x3f3f3f3f;
const double eps=1e-6;
const int mod=1e9+7;
const int N=1.5e3+5;
const int inv2=500000004;
int id[N],p[N];
ll cnt[N][2*N],val[N][2*N],dp[N][2*N][2],num,f=1,ans;
int n,m,x,y;
vector<pii > g[N];
int fnd(int x){
	return p[x]==x?x:p[x]=fnd(p[x]);	
}
void dfs(int u,int fa,int rt,ll wei){
	if(fa){
		cnt[id[fnd(rt)]][min(wei,1ll*y)]++;
		val[id[fnd(rt)]][min(wei,1ll*y)]+=wei;
		val[id[fnd(rt)]][min(wei,1ll*y)]%=mod;
	}
	for(auto x:g[u]){
		if(x.FT==fa) continue;
		dfs(x.FT,u,rt,x.SD+wei);
	}
}
int main(){
	scanf("%d%d%d%d",&n,&m,&x,&y);
	for(int i=1;i<=n;i++) p[i]=i;
	for(int i=1,u,v,w;i<=m;i++){
		scanf("%d%d%d",&u,&v,&w);
		g[u].pb(mpr(v,w));
		g[v].pb(mpr(u,w));
		p[fnd(u)]=fnd(v);
	}
	for(int i=1;i<=n;i++) if(fnd(i)==i) id[i]=++num;
	for(int i=1;i<=n;i++) dfs(i,0,i,0);
	dp[0][min(1ll*y,num*x)][0]=1;
	dp[0][min(1ll*y,num*x)][1]=num*x;
	for(int i=1;i<=num;i++){
		for(int j=0;j<=y;j++){
			if(cnt[i][j]==0) continue;
			for(int k=0;k<=y;k++){
				dp[i][min(y,j+k)][0]+=dp[i-1][k][0]*cnt[i][j];
				dp[i][min(y,j+k)][0]%=mod;
				dp[i][min(y,j+k)][1]+=dp[i-1][k][1]*cnt[i][j]+dp[i-1][k][0]*val[i][j];
				dp[i][min(y,j+k)][1]%=mod;
			}
		}
	}
	for(int i=1;i<num;i++) f=1ll*f*i%mod;
	ans=1ll*dp[num][y][1]*f%mod*inv2%mod;
	printf("%lld",ans);
	return 0;
}
```
