分享一种不要圆方树的思路。

#### 思路分析

和仙人掌直径不同，此题可以取两点最长路径，考虑 dfs 生成树，它有一个比较好的性质是没有横叉边，便于考虑。

考虑一条路径是怎样的，发现它形如从一个点 $u$ 然后走一些边再回到 $u$ 然后再走到一个点 $v$ 并且不回头。


考虑 dp，具体地，设 $g_u$ 和 $f_u$ 分别为从 $u$ 出发回以及不回到点 $u$ 的长度最大值，$g$ 转移易，重点看 $f$。

发现 $f$ 的转移有两种，一种是从点 $u$ 走一条边到一个很远的点然后再往上走，一种是直接往下走一格。两种情况的长度都易得，而再不回头之前可以先走回头的路径，这个代价可以通过维护 $f-g$ 的最大值加上所有 $g$ 之和得到。

时间复杂度为 $\mathcal{O}(n)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=2e4+10;
const int M=110;
const int K=21;
const int inf=1e9;
const int mod=998244353;
vector<int>e[N],T[N];
int g[N],f[N],dp[N];
int low[N],dfn[N],td;
int n,m,a,b;
int fa[N],dep[N];
int kg[N],kf[N];
void dfs(int u,int p){
	td++;
	dep[u]=dep[p]+1;
	fa[u]=p;
	low[u]=dfn[u]=td;
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (v==p) continue;
		if (!dfn[v]){
			dfs(v,u);
			kf[v]=f[v]+1;
		}
	}
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (dep[v]==dep[u]+1 || dep[v]<dep[u]) continue;
		int px=v,x=v,ppx=v,zg=0;
		int v2=x;
		while (fa[v2]!=u) v2=fa[v2];
		while (x!=u){
			px=x;
			zg+=g[x];
			F(j,0,(int)e[px].size()-1){
				int vv=e[px][j];
				if (vv==ppx || dep[vv]!=dep[px]+1) continue;
				kf[v2]=max(kf[v2],zg+dp[vv]+dep[v]-dep[px]+1);
			}
			if (fa[x]!=u){
				ppx=x;
			} 
			x=fa[x];
		}
		kg[px]=zg+dep[v]-dep[u]+1;
		g[u]+=kg[px];
	}
	F(i,0,(int)e[u].size()-1){
		int v=e[u][i];
		if (dep[v]!=dep[u]+1) continue;
		dp[v]=max(dp[v],kf[v]-kg[v]);
		f[u]=max(f[u],g[u]+dp[v]);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	F(i,1,m){
		cin>>a>>b;
		e[a].pu(b);
		e[b].pu(a);
	}
	dfs(1,0);
	cout<<f[1];
	return 0;
}
```
