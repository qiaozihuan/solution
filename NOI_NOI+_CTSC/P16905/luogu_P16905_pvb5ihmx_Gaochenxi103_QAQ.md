很不错的一道题，但突破口没找到就很容易罚坐。
## 做法
发现根据性质 $2$，把 $1$ 当做根时按照深度分类。

然后按深度从小到大的顺序排列，同层之间可以交换位置。对于在同一个层中的点，这里提出一个关键的性质。

> 如果同层中存在 $(u,v)$，且 $u,v$ 之间距离大于 $K$。那么这层一定构造不出在 $K$ 意义下的合法排列顺序。

反之如果不存在 $(u,v)$，在确定合法连接上下层的点后。这层的其他点随便组合排列都可以了。

考虑性质 $1$ 如果满足。我们定义 $D$ 为每层中最远点对距离的最大值。

如果 $K<D$，那么这种情况下一点存在至少一层无法构造。答案为 $0$。

如果 $K\ge D+1$。因为层内最远距离为 $D$，那么相邻层点之间距离最大为 $D+1$。所以此时不需要刻意选择收尾连接点即可满足限制 $1$。因此，若第 $i$ 层点数为 $cnt_i$，那么答案就是 $\prod (cnt_i!)$。（如何计算 $D$ 后文会说）

剩下只有 $K=D$ 的情况了。那么实际上只用 $3$ 种不同的查询，$Q$ 的范围只是一个诈骗而已。

---

考虑计算 $K=D$ 的情况。

$K=D$，说明层内是一定合法的。那么在确定连接上下层的点后就可以随便排了。于是定义。

>$dp_{u,0}$ 表示点 $u$ 作为 $dep_u$ 层的开始节点，前 $dep_u-1$ 层的合法排列方案数。\
>$dp_{u,1}$ 表示点 $u$ 作为 $dep_u$ 层的终止节点，前 $dep_u$ 层的合法排列方案数。

考虑 $dp_{u,1}$。定义 $F_i$ 表示第 $i$ 层的点集。

$$
\left\{\begin{matrix}
dp_{u,1}=dp_{u,0} &cnt_{dep_u}=1\\ 
dp_{u,1}=\sum_{v\in F_{dep_u}\wedge v\ne u }dp_{v,0} &cnt_{dep_u}>1
\end{matrix}\right.
$$

可以用对于 $dp_{u,0}$ 的前缀和做到全局 $O(n)$ 算出 $dp_{u,1}$。

那么 $dp_{u,0}$ 怎么算。

对于上一行的点 $v$，如果 $(u,v)$ 距离不大于 $K$ 就可以转移。按照 dfn 序便利的树，每一层按照查询顺序排列。那么每个 $dep_u-1$ 层的点与 $u$ 的距离按照这个顺序就是一个单谷函数，$u$ 可以依赖转移的 $v$ 就是一个连续的区间。这里找到 $u$ 的 $dep_u-1$ 层的父亲，在它左右两次二分出区间边界即可。

然后区间和也可以用前缀和优化。

最后注意处理顺序是按照深度来的，所以用 BFS 层次处理。

因为用 dfn 序处理出了每一层的数组，方便计算 $dp_{u,0}$。于是顺便可以利用这个做到 $O(1)$ 求 LCA。于是复杂度就是 $O(n\log n)$ 的；不过时限很宽松，写正常 LCA 的 $O(n\log ^2n)$ 应该也可以通过。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;//dfn 要双倍 
const int mod=1e9+7;
int n,Q,tim,D,dfn[N],dep[N],lg2[N],idxto[N],stok[N][25],jc[N],idxf[N];
int dp[N][2];
//idxto[i] i 在 dfn 中的下标
//idxf[i] i 在 F 中的下标 
vector<int>G[N]; 
vector<int>F[N];//按照 dfn 序的层次点集 
vector<int>S[N];//每层的 dp 值前缀和 
bool vis[N];
void init(int u,int fa)
{
	dep[u]=dep[fa]+1;
	dfn[++tim]=u;
	idxto[u]=tim;
	F[dep[u]].push_back(u);
	idxf[u]=F[dep[u]].size()-1;
	for(auto v:G[u])
	{
		if(v==fa)continue;
		init(v,u);
		dfn[++tim]=u;
	}
}
int LCA(int u,int v)
{
	u=idxto[u];
	v=idxto[v];
	if(u>v)swap(u,v);
	int k=lg2[v-u+1];
	if(dep[stok[u][k]]<dep[stok[v-(1<<k)+1][k]])return stok[u][k];
	return stok[v-(1<<k)+1][k];
}
int K;
void DP(int u,int fa)
{
	int lst=dep[u]-1;
	int l=0,r=idxf[fa],L=r,R=r;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(dep[u]+dep[F[lst][mid]]-2*dep[LCA(u,F[lst][mid])]<=K)
		{
			L=mid;
			r=mid-1;
		}
		else l=mid+1;
	}
	l=idxf[fa],r=F[lst].size()-1;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(dep[u]+dep[F[lst][mid]]-2*dep[LCA(u,F[lst][mid])]<=K)
		{
			R=mid;
			l=mid+1;
		}
		else r=mid-1;
	}
	if(L)dp[u][0]=S[lst][R]-S[lst][L-1];
	else dp[u][0]=S[lst][R];
	dp[u][0]%=mod;
	dp[u][0]=(dp[u][0]+mod)%mod;
}
void solve()
{
	for(int i=1;i<=n;i++)G[i].clear();
	for(int i=1;i<=n;i++)S[i].clear();
	for(int i=1;i<=n;i++)F[i].clear();
	for(int i=1;i<=n;i++)dp[i][0]=dp[i][1]=vis[i]=0;
	tim=D=0;
	cin>>n>>Q;
	for(int i=1;i<n;i++)
	{
		int u,v;cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
	}
	init(1,0);
	for(int i=1;i<=tim;i++)stok[i][0]=dfn[i];
	for(int i=1;i<=20;i++)
	{
		for(int j=1;j<=tim;j++)
		{
			if(j+(1<<(i-1))>tim)continue; 
			if(dep[stok[j][i-1]]<=dep[stok[j+(1<<(i-1))][i-1]])stok[j][i]=stok[j][i-1];
			else stok[j][i]=stok[j+(1<<(i-1))][i-1];
		}
	}
	int mx=0,res=1;
	for(int i=1;i<=n;i++)
	{
		if(!F[i].size())break;
		mx=i;
		res=(res*jc[F[i].size()])%mod;
		D=max(D,dep[F[i][0]]+dep[F[i].back()]-2LL*dep[LCA(F[i][0],F[i].back())]);
	}
	K=D;
	dp[1][0]=1;
	queue<int>q;q.push(1);
	int lst=0;
	vis[1]=1;
	while(q.size())
	{
		int u=q.front();q.pop();
		if(dep[u]!=lst)
		{
			lst=dep[u];
			S[lst].clear();
			for(auto v:F[lst])
			{
				if(!S[lst].size())S[lst].push_back(dp[v][0]);
				else S[lst].push_back((S[lst].back()+dp[v][0])%mod);
			}
			if(F[lst].size()!=1)
			{
				for(auto v:F[lst])
				{
					dp[v][1]=(S[lst].back()-dp[v][0])*jc[F[lst].size()-2];
					dp[v][1]%=mod;
					dp[v][1]=(dp[v][1]+mod)%mod;;
				}
				S[lst].clear();
				for(auto v:F[lst])
				{
					if(!S[lst].size())S[lst].push_back(dp[v][1]);
					else S[lst].push_back((S[lst].back()+dp[v][1])%mod);
				}
			}
			else dp[F[lst].back()][1]=dp[F[lst].back()][0];
		}
		for(auto v:G[u])
		{
			if(vis[v])continue;
			DP(v,u);
		}
		for(auto v:G[u])
		{
			if(vis[v])continue;
			q.push(v);
			vis[v]=1;
		}
	}
	int ans=0;
	for(auto v:F[mx])ans=(ans+dp[v][1])%mod;
	while(Q--)
	{
		cin>>K;
		if(K<D)cout<<"0 ";
		else if(K>D)cout<<res<<" ";
		else cout<<ans<<" ";
	}
	cout<<"\n";
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	for(int i=2;i<N;i++)lg2[i]=1+lg2[i/2];
	jc[0]=1;for(int i=1;i<N;i++)jc[i]=(jc[i-1]*i)%mod;
	int T;cin>>T;
	while(T--)solve();
	return 0;
}
```
::::
