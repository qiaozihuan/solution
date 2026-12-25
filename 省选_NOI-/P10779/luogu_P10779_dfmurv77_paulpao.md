### 题目描述

给定简单无向图 $G = (V, E)$，保证每条边属于且仅属于一个简单环，求 $G$ 的最大独立集大小。

对于 $100\%$ 的数据，$1\leq n\leq 5\times 10^4$，$1\leq m\leq 6\times 10^4$。

### Solution

思路和[仙人掌图 II](https://www.luogu.com.cn/problem/P4244) 类似。

仙人掌的题分为两步走：处理 DFS 树上的以及环上的。

对于树上的直径，我们回顾一下做法。定义 $dp_{u,0}$ 表示不选择 $u$ 以 $u$ 为根的最大独立集，$dp_{u,1}$ 表示选择 $u$ 以 $u$ 为根的最大独立集

仙人掌与树唯一的区别是多了一些环，我们通过 tarjan 算法判断一条边是否在环上，如果不在环上，直接采用树上直径的方法更新，如果在环上，我们采用环形 DP 处理。

由于 DFS 树的结构，一个环必定只有一条返祖边和很多树边，我们把返祖边两端中的”祖先“称为环顶，另一个端点称为环底，显然的，一个环底与一个环顶确定一个环，那么我们可以在 DFS 过程中预处理出以 $u$ 为环顶的每个环底，DFS 后分别处理每个环，转化为环形 DP 问题。

我们先把整个环取出来，化成一个环状序列 $lp$，这时挂在 $lp$ 上的子树的 $dp$ 值已经算好了，我们利用这些算出环顶结果即可继续往上转移，并且我们只关心环顶。下面考虑怎么处理环上问题，对于环顶，我们分类讨论他是否选择，如果选择，环上第 $L$ 与第 $2$ 个点都不能选（$L$ 是环长度）把环的结构断成链，然后做线性 DP。

线性 DP 转移是 $f_{i,0}=dp_{lp_i,0}+f_{i-1,0}$，$f_{i,1}=dp_{lp_i,1}+\max(f_{i-1,0},f_{i-1,1})$。其中 $f$ 是环上节点 $i$ 选或不选的最大独立集大小。具体细节见代码。

### Code

```cpp
#include<iostream>
#include<vector>
#include<deque>
#include<algorithm>
#include<cstring>
#include<cstdio>
using namespace std;
const int N=50005;
vector<int> r[N],cyc[N];
int n,m;
int ans=0;
int dp[N][2],pr[N];
int dfn[N],low[N],tot=0;
int a[N*2],b[N*2];
int f[N][2];
void solve(int top,int bot){
	vector<int> ring;
	
	for(int i=bot;i!=top;i=pr[i]){
		ring.push_back(i);
	}
	ring.push_back(top);
	reverse(ring.begin(),ring.end());
	
	int L=ring.size();
	for(int i=0;i<L;i++){
		a[i]=dp[ring[i]][0];
		b[i]=dp[ring[i]][1];
	}
	f[0][0]=a[0];
	f[0][1]=-1e9;
	for(int i=1;i<=L-1;i++){
		f[i][0]=max(f[i-1][0],f[i-1][1])+a[i];
		f[i][1]=f[i-1][0]+b[i];
	}
	dp[top][0]=max(dp[top][0],max(f[L-1][0],f[L-1][1]));
	f[0][0]=-1e9;
	f[0][1]=b[0];
	for(int i=1;i<=L-1;i++){
		f[i][0]=max(f[i-1][0],f[i-1][1])+a[i];
		if(i!=L-1&&i!=1)f[i][1]=f[i-1][0]+b[i];
	}
	dp[top][1]=max(dp[top][1],f[L-1][0]);
}
void tarjan(int u,int fa){
	//cout<<u<<endl;
	dfn[u]=low[u]=++tot;
	pr[u]=fa;
	dp[u][0]=0,dp[u][1]=1;
	for(int i=0;i<r[u].size();i++){
		int v=r[u][i]; 
		if(v==fa) continue;
		if(!dfn[v]){
			tarjan(v,u);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u]){
				dp[u][0]+=max(dp[v][0],dp[v][1]);
				dp[u][1]+=dp[v][0];
			}
			
		} 
		else if(dfn[v]<dfn[u]){
			low[u]=min(low[u],dfn[v]);
			cyc[v].push_back(u);
		}
	}
	for(int bo:cyc[u]){
		solve(u,bo);
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int a,b;
		cin>>a>>b;
		r[a].push_back(b);
		r[b].push_back(a);
	}
	tarjan(1,0);
	cout<<max(dp[1][0],dp[1][1])<<'\n'; 
	return 0;
} 
```
