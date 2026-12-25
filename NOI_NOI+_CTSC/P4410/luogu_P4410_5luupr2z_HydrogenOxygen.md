蒟蒻的第一篇紫题题解！

:::info[tips]{open}
在做这题之前，建议先做 P2607 哦！
:::
# [题解：P4410 [HNOI2009] 无归岛](https://www.luogu.com.cn/problem/P4410)

这题，画画图就知道是一个大环和一些小三角环组成的**仙人掌**。\
仙人掌！我们想到了圆方树。\
既然有**一个**大环和**一些**三角环，大环肯定特殊，我们就给三角环建立圆方树，大环不建。\
这样我们就获得了一个**基环树**！在基环树上跑 DP 即可。

但是，怎么 DP？\
看题中，“没有一对生物是朋友”，想到同样是基环树，同样有“军团内没有矛盾的两人”的 [P2607 \[ZJOI2008\] 骑士](https://www.luogu.com.cn/problem/P2607)，觉得很像对吗？\
那就学着它，先树形 DP，但圆方树会多出来方点，咱就重新列一个 DP 定义：
- 对于圆点：
  - **`dp[0][i]`：不选它得到的最大战斗力；**
  - **`dp[1][i]`：选它得到的最大战斗力。**
- 对于方点：
  - **`dp[0][i]`：它的儿子一个也不选得到的最大战斗力；**
  - **`dp[1][i]`：只选一个它的儿子（多选就冲突了）得到的最大战斗力。**

转移方程：
- 对于圆点：$dp_{0,i}=\sum_{j\in son(i)}\max\{dp_{0,j},dp_{1,j}\},dp_{1,i}=a_i+\sum_{j\in son(i)}dp_{0,j}$
- 对于方点：$dp_{0,i}=\sum_{j\in son(i)}dp_{0,j},dp_{1,i}=\max_{j\in son(i)}\{dp_{0,i}-dp_{0,j}+dp_{1,j}\}$

然后，和 P2607 一样环上 DP。

再然后，就没有然后了。

:::success[AC code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+5;
vector<int>G[maxn],bf[maxn<<1];
int n,m,dp[2][maxn<<1],dfn[maxn],low[maxn],dfncnt,stk[maxn],tp,vdcc,rnd[2][2][maxn<<1];// 圆方树需要两倍空间
void Tarjan(int u,int fa){// Tarjan 构建圆方树
	dfn[u]=low[u]=++dfncnt;
	stk[++tp]=u;
	for(auto v:G[u]){
		if(v==fa)continue;
		if(dfn[v])
			low[u]=min(low[u],dfn[v]);
		else{
			Tarjan(v,u),
			low[u]=min(low[u],low[v]);
			if(low[v]>=dfn[u]){
				++vdcc;
				do bf[vdcc].push_back(stk[tp]),bf[stk[tp]].push_back(vdcc);
				while(stk[tp--]!=v);
				bf[vdcc].push_back(u),bf[u].push_back(vdcc);
			}
		}
	}
}
void ndp(int u,int fa){// 树形 DP
	if(u<=n){
		for(auto v:bf[u]){
			if(v==fa)continue;
			ndp(v,u);
			dp[0][u]+=max(dp[0][v],dp[1][v]);
			dp[1][u]+=dp[0][v];
		}
	}else{
		for(auto v:bf[u]){
			if(v==fa)continue;
			ndp(v,u);
			dp[0][u]+=dp[0][v];
		}
		dp[1][u]=-0x3f3f3f3f;
		for(auto v:bf[u]){
			if(v==fa)continue;
			dp[1][u]=max(dp[1][u],dp[0][u]-dp[0][v]+dp[1][v]);
		}
	}
}
int dponrnd1(int u){// 环上 DP1：选第一个
	rnd[0][0][0]=-0x3f3f3f3f;
	rnd[0][1][0]=dp[1][bf[u][0]];
	for(int i=1;i<bf[u].size();i++){
		int v=bf[u][i];
		rnd[0][0][i]=max(rnd[0][0][i-1],rnd[0][1][i-1])+dp[0][v];
		rnd[0][1][i]=max(rnd[0][0][i-1],rnd[0][0][i-1])+dp[1][v];
	}
	return max(rnd[0][0][bf[u].size()-1],rnd[0][0][bf[u].size()-1]);
}
int dponrnd2(int u){// 环上 DP2：不选第一个
	rnd[1][0][0]=dp[0][bf[u][0]];
	rnd[1][1][0]=-0x3f3f3f3f;
	for(int i=1;i<bf[u].size();i++){
		int v=bf[u][i];
		rnd[1][0][i]=max(rnd[1][0][i-1],rnd[1][1][i-1])+dp[0][v];
		rnd[1][1][i]=max(rnd[1][0][i-1],rnd[1][0][i-1])+dp[1][v];
	}
	return max(rnd[1][0][bf[u].size()-1],rnd[1][1][bf[u].size()-1]);
}
int main(){
	cin>>n>>m;
	vdcc=n;
	for(int i=1,u,v;i<=m;i++)cin>>u>>v,G[u].push_back(v),G[v].push_back(u);
	for(int i=1;i<=n;i++)cin>>dp[1][i];
	Tarjan(1,0);
	for(int i=n+1;i<=vdcc;i++){
		if(bf[i].size()>3){
			for(auto j:bf[i])ndp(j,i);//树形 DP
			cout<<max(dponrnd1(i),dponrnd2(i))<<"\n";//环上 DP
			return 0;
		}
	}
	ndp(1,0);
	cout<<max(dp[0][1],dp[1][1])<<"\n";
	return 0;
}
```
:::
