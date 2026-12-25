### [P2465 [SDOI2008] 山贼集团 - 洛谷](https://www.luogu.com.cn/problem/P2465)

~~感觉思路非常简单自然啊，评高了吧。~~

#### solution

$P\le 12$，考虑状压。

设 $w_s$ 为一个点同时被集合为 $s$ 的分部选择的贡献。注意这里不能只计算恰好选择 $s$ 的贡献，因为如果选了 $s$，那么 $s$ 的子集肯定也都被满足了，需要加上这部分贡献。枚举子集累加贡献简单预处理。

设 $dp_{u,s}$ 为 $u$ 的子树内（包括本身）放置的分部集合为 $s$，只考虑 $u$ 的子树内村庄的贡献，可以得到的最大价值。

对于 $u$，将一个儿子 $v$ 的贡献加入的转移为：

$$
dp_{u,x\cup y}\gets dp_{u,x}+dp_{v,y}
$$

枚举 $x\cup y$，枚举它的子集，复杂度 $O(3^P)$。

注意到这里并未计算这些分部对于 $u$ 本身的贡献，所以还要 $dp_{u,s}\gets dp_{u,s}+w_s$。

初始化即把 $s$ 中的点全部放在 $u$：$dp_{u,s}=\sum _{x\in s} a_{u,x}$。

对于每个点只往上转移一次，转移次数是 $O(N)$ 的。

于是总时间复杂度 $O(N 3^P)$。

#### code

注意一些集合的枚举顺序。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=104,maxp=13,maxs=(1<<12)+528;
inline void chkx(int &x,int y){x=max(x,y);}
int n,P,m,state,fus;
struct Edge{int to,nxt;}edg[maxn<<1];
int hd[maxn],tt;
inline void add(int u,int v){edg[++tt]={v,hd[u]};hd[u]=tt;}
int w[maxs];
int dp[maxn][maxs];
void dfs(int u,int fa){
	for(int e=hd[u],v;e;e=edg[e].nxt){
		v=edg[e].to;if(v==fa) continue;
		dfs(v,u);
		for(int s=fus;s;s--){
			for(int j=s;j;j=(j-1&s))
				chkx(dp[u][s],dp[u][s^j]+dp[v][j]);
		}
	}
	for(int s=1;s<state;s++) dp[u][s]+=w[s];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>P;state=(1<<P);fus=state-1;
	for(int i=1,u,v;i<n;i++){cin>>u>>v,add(u,v),add(v,u);}
	for(int i=1,val;i<=n;i++){
		for(int j=1;j<=P;j++){
			cin>>val;
			dp[i][1<<j-1]-=val;
		}
		for(int s=state-1;s>0;s--){
			int rea=0;
			for(int j=s;j;j=(j-1&s)) rea+=dp[i][j];
			dp[i][s]=rea;
		}
	}
	cin>>m;
	for(int i=1,val,c,s;i<=m;i++){
		cin>>val>>c;s=0;
		for(int j=1,b;j<=c;j++){cin>>b;s|=(1<<b-1);}
		w[s]+=val;
	}
	for(int s=fus;s>0;s--){
		int rew=0;
		for(int j=s;j;j=(j-1&s)) rew+=w[j];
		w[s]=rew;
	}
	dfs(1,0);
	cout<<dp[1][fus]<<'\n';
	return 0;
}
```
