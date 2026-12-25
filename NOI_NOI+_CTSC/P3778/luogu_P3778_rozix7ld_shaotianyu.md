### 题意

给定一个 $n$ 个点 $m$ 条边的带权有向图，存在 $k$ 种物品，对于每个物品，其在一些点上有买入价、卖出价。商人从某个点出发，在每个点可以购买或卖出一件物品，也可以选择什么都不做。但是身上携带的物品至多 $1$ 件。且商人行走的路线要求成环，问对于所有环，走完环的最大收益与路程比值的最大值。

其中，$n\le 100,k \le 1000$。

### 分析

由于 $n \le 100$，于是可以先对全图跑一次 floyd，找出两点之间 $i,j$ 距离最小值 $f_{i,j}$。然后考虑对一个环而言，会存在一些边走过去，既没有买入，又没有卖出。这样的边我们完全可以缩掉。即把 floyd 跑出来的 $f$ 数组看作图的邻接矩阵，且对于每一步 $u \to v$，在 $u$ 买入、在 $v$ 卖出某物品。

设 $h_{i,j}$ 表示在 $u$ 买入、在 $v$ 卖出某物品的最大收益，则 $h_{i,j}= \max_{t=1}^k S_{j,t}-B_{i,t}$。

考虑环 $v_1,v_2,v_3 \dots v_l$，则要求最大化 $\frac{\sum h_{v_i,v_{i+1}}}{\sum f_{v_i,v_{i+1}}}$，这就是一个经典的分数规划问题。

设 $\frac{\sum h_{v_i,v_{i+1}}}{\sum f_{v_i,v_{i+1}}}=r$，二分 $r$，如果 $r$ 是可行的，即存在

$$
\frac{\sum h_{v_i,v_{i+1}}}{\sum f_{v_i,v_{i+1}}} \ge r
$$

即存在 $\sum {(h_{v_i,v_{i+1}}-rf_{v_i,v_{i+1}})} \ge 0$

问题转化为，判断边权为 $h_{v_i,v_{i+1}}-rf_{v_i,v_{i+1}}$ 时，是否有一个正环，floyd 即可。

时间复杂度 $O(n^3 \log V+n^2k)$

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
#define int long long
#define mid (l+r)/2
using namespace std;
const int N=110,inf=1e9;

int n,m,t;
int f[N][N],g[N][N],h[N][N];
int b[N][N*10],s[N][N*10];

bool check(int r){
	rep(i,1,n) rep(j,1,n) g[i][j]=(i==j)?-inf:(h[i][j]-r*f[i][j]);
	rep(k,1,n) rep(i,1,n) rep(j,1,n) g[i][j]=max(g[i][j],g[i][k]+g[k][j]);
	rep(i,1,n) if(g[i][i]>=0) return 1;
	return 0;
}

int find(){
	int l=1,r=1e9,ans=0;
	while(l<=r){
		if(check(mid)) ans=max(ans,mid),l=mid+1;
		else r=mid-1;
	}
	return ans;
}

signed main(){
	cin>>n>>m>>t;
	rep(i,1,n) rep(j,1,n) if(i!=j) f[i][j]=inf;
	rep(i,1,n) rep(k,1,t) cin>>b[i][k]>>s[i][k],b[i][k]=(b[i][k]==-1)?inf:b[i][k],s[i][k]=(s[i][k]==-1)?0:s[i][k];
	while(m--){
		int u,v,x;cin>>u>>v>>x;
		f[u][v]=min(f[u][v],x);
	}
	rep(k,1,n) rep(i,1,n) rep(j,1,n) if(!f[i][j]||f[i][k]+f[k][j]<f[i][j]) f[i][j]=min(f[i][j],f[i][k]+f[k][j]);
	rep(i,1,n) rep(j,1,n) rep(k,1,t) if(b[i][k]!=inf)h[i][j]=max(h[i][j],s[j][k]-b[i][k]);
	cout<<find();
	return 0;
}
```
