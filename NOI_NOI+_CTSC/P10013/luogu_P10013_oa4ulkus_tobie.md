[题目传送门](https://www.luogu.com.cn/problem/P10013)

关于这题的第一想法肯定是对于每个 $x$ 计算贡献。

对于一个点 $x$，在拓扑序中的位置应当在它的所有祖先之后，这引导我们将 $x$ 到 $1$ 的链单独提取出来进行dp。

令 $dp_{u,i}$ 表示当前考虑到 $u$，$x$ 前面有 $i$ 个数的方案数。那么有

$$dp_{fa_u,j+k}\leftarrow dp_{u,j}\times\binom{j+k-1}{j}\times\binom{siz_{fa_u}-j-k-1}{siz_v-j-1}\times C$$

其中 $C$ 表示 $fa_u$ 除去 $u$ 子树外的拓扑序数量。

转移一次的时间复杂度为 $siz_u\times(siz_{fa_u}-siz_u)$，对每个 $x$ 求出答案的时间复杂度为 $O(n^2)$，总时间复杂度为 $O(n^3)$，考虑优化。

可以发现，对于每个 $x$ 做dp时，是从 $x$ 开始dp，在根节点计算贡献，**同时每个 $x$ 的dp的转移具有很强的相似性**。

如果说我们能够按照传统树形dp的方法，从根节点开始dp，在每个节点计算贡献，那么时间复杂度就可以缩减到 $O(n^2)$，可以认为是对所有 $x$ 同时dp以减小复杂度。

那我们能把dp反过来做吗？其实是可以的。我们可以将dp状态的转移看做有向图，转移系数看做边，那么原先的dp相当于计算从 $dp_{x,\star}$ 出发，到达 $dp_{1,\star}$ 的所有路径的边权之积的和。那当我们将这个有向图反过来，那就等价于交换了起点和终点，得到：

$$dp_{u,j+k}\times\binom{j+k-1}{j}\times\binom{siz_{fa_u}-j-k-1}{siz_v-j-1}\times C\rightarrow dp_{v,j}$$

总时间复杂度为 $O(n^2)$

```cpp#include<iostream>
#include<cstdio>
using namespace std;
#define int long long
const int N=5009,mod=1000000007;
int n;
struct Edge{
	int nxt,to;
	Edge(){} Edge(int x,int y){nxt=x,to=y;}
}edge[N*2];
int head[N],edge_cnt=0;
void Add_edge(int u,int v){edge[++edge_cnt]=Edge(head[u],v);head[u]=edge_cnt;}
int c[N][N],jc[N];
void ycl(int n)
{
	for(int i=0;i<=n;i++)
	{
		c[i][0]=1;
		for(int j=1;j<=i;j++) c[i][j]=(c[i-1][j-1]+c[i-1][j])%mod;
	}
	jc[0]=1;
	for(int i=1;i<=n;i++) jc[i]=jc[i-1]*i%mod;
}
int ksm(int x,int y){int res=1;for(;y;y>>=1,x=x*x%mod) if(y&1) res=res*x%mod;return res;}
int siz[N],tpcnt[N];
void dfs1(int now,int fa)
{
	siz[now]=1;tpcnt[now]=1;
	for(int i=head[now],v;i;i=edge[i].nxt)
	if((v=edge[i].to)!=fa)
	{
		dfs1(v,now);
		siz[now]+=siz[v];
		tpcnt[now]=tpcnt[now]*tpcnt[v]%mod*ksm(jc[siz[v]],mod-2)%mod;
	}
	tpcnt[now]=tpcnt[now]*jc[siz[now]-1]%mod;
}
int dp[N][N],ans[N];
void dfs2(int u,int fa)
{
	ans[u]=dp[u][0]*tpcnt[u]%mod;
	for(int i=head[u],v;i;i=edge[i].nxt)
	if((v=edge[i].to)!=fa)
	{
		int fxk=tpcnt[u]*(jc[siz[v]]*jc[siz[u]-siz[v]-1]%mod)%mod*ksm(tpcnt[v]*jc[siz[u]-1]%mod,mod-2)%mod;
		for(int j=0;j<siz[v];j++)
		for(int k=1;k<=siz[u]-siz[v];k++)
		dp[v][j]=(dp[v][j]+dp[u][j+k]*c[j+k-1][j]%mod*c[siz[u]-j-k-1][siz[v]-j-1]%mod*fxk%mod)%mod;
		dfs2(v,u);
	}
}
signed main()
{
	scanf("%lld",&n);
	ycl(n);
	for(int i=2,f;i<=n;i++) scanf("%lld",&f),Add_edge(i,f),Add_edge(f,i);
	for(int i=0;i<n;i++) scanf("%lld",&dp[1][i]);
	dfs1(1,0);
	dfs2(1,0);
	for(int i=1;i<=n;i++) printf("%lld ",ans[i]);
}
```
