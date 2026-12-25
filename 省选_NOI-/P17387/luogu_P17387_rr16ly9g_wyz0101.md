把两局游戏的推进过程看作一个统一的全局顺序。定义非降序列 $b_1,b_2,\dots,b_{n_A}$，其中 $b_i$ 表示在访问游戏 $A$ 的站点 $i$ 之前已经访问了多少个游戏 $B$ 的站点。由于站点必须按顺序解锁，$b$ 是非降的，并且可以令 $b_1=1$。对于任意一件道具，如果 $A_i$ 被放到了 $B_y$，那么必须要求 $y\le b_i$；如果 $B_j$ 被放到了 $A_x$，那么必须要求 $b_x<j$。只要存在这样一个非降序列同时满足所有限制，游戏就能按这个顺序推进并最终获胜，否则就会产生循环依赖而失败。

为了对合法方案计数，我们取每个方案对应的字典序最小的 $b$ 序列，也就是当 $A_i$ 跨游戏放置时，$b_i$ 会被强制提升到该道具所在 $B$ 站点的编号，否则保持与前一项相同。这样每个合法方案恰好对应一个唯一的最小 $b$ 序列，从而避免了重复计数。

固定一个最小 $b$ 序列后，可以计算对应的方案数。对于游戏 $A$ 的道具，若 $b_i>b_{i-1}$，说明 $b_i$ 是被 $A_i$ 强制提升的，因此 $A_i$ 只能放在 $B_{b_i}$，方案数为 $1$；若 $b_i=b_{i-1}$，则 $A_i$ 可以放在游戏 $A$ 的前 $i-1$ 个站点中的任意一个，或者放在游戏 $B$ 的前 $b_i$ 个站点中的任意一个，共有 $(i-1)+b_i$ 种选择。

对于游戏 $B$ 的道具 $B_j$，它可以放在游戏 $B$ 的前 $j-1$ 个站点，或者放在游戏 $A$ 中满足 $b_x<j$ 的站点 $x$ 上。设这样的 $x$ 个数为 $C_j$，则 $B_j$ 的放置方案数为 $(j-1)+C_j$。于是固定 $b$ 序列时，总方案数就是所有这些因子的乘积。

接下来需要对所有可能的最小 $b$ 序列求和。由于 $b$ 是非降的，可以按照它的取值分段进行动态规划。设当前处理到取值 $v$，已经给前 $cnt$ 个游戏 $A$ 的站点分配了不超过 $v$ 的 $b$ 值。初始时 $v=1$，因为 $b_1=1$，所以值为 $1$ 的段至少有一个元素，如果这一段的长度为 $cnt$，那么 $A$ 部分的贡献是 $cnt!$，同时 $B_2$ 的贡献是 $cnt+1$，于是初始 $dp[cnt]=cnt!\times(cnt+1)$。

从值 $v$ 转移到 $v+1$ 时，假设之前已经分配了 $prev$ 个站点，现在新增 $cnt-prev$ 个站点给值 $v+1$。如果新增段长度为零，那么 $A$ 的因子是 $1$；否则新增段中的第一个站点由于 $b$ 值提升贡献为 $1$，后续每个站点的贡献是 $(i-1)+(v+1)$，这一段乘积化简后等于阶乘之比 $\frac{(v+cnt-1)!}{(v+prev)!}$。此外，处理完值 $v+1$ 后，道具 $B_{v+1}$ 对应的 $C$ 值等于已经分配的总站点数 $cnt$，因此还要乘上因子 $v+cnt$，但当 $v+1=n_B$ 时不再乘这个因子，因为已经到达了游戏 $B$ 的终点。

从 $dp[prev]$ 到 $ndp[cnt]$ 的贡献可以写成 $dp[prev]\times\frac{(v+cnt-1)!}{(v+prev)!}\times(v+cnt)$，其中 $prev\le cnt$，并且当 $prev=cnt$ 时该表达式退化为 $dp[cnt]\times(v+cnt)$。转移中的 $\sum_{prev\le cnt}\frac{dp[prev]}{(v+prev)!}$ 可以用前缀和优化，使得每个状态在常数时间内完成转移。最终答案就是处理完所有 $v$ 之后 $dp[n_A]$ 的值。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int maxn=6005;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int na,nb;
	ll mod;
	cin>>na>>nb>>mod;
	ll fac[maxn],ifc[maxn];
	fac[0]=1;
	for(int i=1;i<=na+nb;i++){
		fac[i]=fac[i-1]*i%mod;
	}
	ll inv=1,base=fac[na+nb],e=mod-2;
	while(e){
		if(e&1){
			inv=inv*base%mod;
		}
		base=base*base%mod;
		e>>=1;
	}
	ifc[na+nb]=inv;
	for(int i=na+nb;i>=1;i--){
		ifc[i-1]=ifc[i]*i%mod;
	}
	ll dp[maxn],ndp[maxn];
	memset(dp,0,sizeof(dp));
	memset(ndp,0,sizeof(ndp));
	for(int i=1;i<=na;i++){
		dp[i]=fac[i]*(i+1)%mod;
	}
	for(int i=2;i<=nb;i++){
		memset(ndp,0,sizeof(ndp));
		ll s=0;
		for(int j=0;j<=na;j++){
			ll val=dp[j];
			if(j>0){
				val=(val+fac[i+j-1]*s)%mod;
			}
			ll facb=(i==nb)?1LL:((i+j)%mod);
			ndp[j]=val*facb%mod;
			s=(s+dp[j]*ifc[i+j])%mod;
		}
		memcpy(dp,ndp,sizeof(dp));
	}
	cout<<dp[na]%mod<<'\n';
	return 0;
}
```
:::
