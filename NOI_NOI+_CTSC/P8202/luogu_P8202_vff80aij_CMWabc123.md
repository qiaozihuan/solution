[题目传送门](https://www.luogu.com.cn/problem/P8202)。

考虑最多有几个颜色可以超出限制。令 $L=\lfloor\frac{n}{3}\rfloor+2$，显然：

$$
3L=3\lfloor\frac{n}{3}\rfloor+6>n
$$

所以最多有两种颜色超过限制。直接容斥。

根节点有 $m$ 种选法，剩下来每个点都有 $m-1$ 种选法，共 $m(m-1)^{n-1}$ 种选法。

令 $c_1$ 表示一个颜色超标的方案数，$c_2$ 表示两个颜色超标的方案数。根据容斥，那么答案为：

$$
m(m-1)^{n-1}-m\cdot c_1+\binom{m}{2}\cdot c_2
$$

考虑如何计算 $c_1$。假设在这棵树所有这种颜色的点为集合 $S$，删除 $S$ 后令其还有 $siz_S$ 个连通块。对于一个有 $s$ 个点的连通块，用 $m-1$ 种颜色染色，方案数为 $(m-1)(m-2)^{s-1}$，因此这些连通块染色的方案数为 $(m-1)^{siz_S}(m-2)^{n-|S|-siz_S}$，那么可以推出：

$$
c_1=\sum_{\substack{S\text{ 是独立集}\\|S|\ge L}}
(m-1)^{siz_S}(m-2)^{n-|S|-siz_S}
$$

显然有：

$$
siz_S=1+\sum_{u\in S}\left(\deg_u-1\right)
$$

代入，得：

$$
c_1=(m-1)(m-2)^{n-1}\sum_{\substack{S\text{ 是独立集}\\|S|\ge L}}\prod_{u\in S}\frac{(m-1)^{\deg_u-1}}{(m-2)^{\deg_u}}
$$

设 $\displaystyle w_u=\frac{(m-1)^{\deg_u-1}}{(m-2)^{\deg_u}}$，$\displaystyle f_1(t)=\sum_{\substack{S\text{ 是独立集}\\|S|=t}}\prod_{u\in S}w_u$，那么只需计算 $f_1(t)$。

考虑树上背包。令 $dp_{u,i,j=0}$ 表示 $u$ 不选，子树内选 $i$ 个的方案数，$dp_{u,i,j=1}$ 表示 $u$ 选，子树内选 $i$ 个的方案数。

初始有 $dp_{u,0,0}=1$，$dp_{u,1,1}=w_u$。转移方程为：

$$
dp_{u,i+k,0}\gets dp_{u,i,0}\times(dp_{u,k,0}+dp_{v,k,1})
$$

$$
dp_{u,i+k,1}\gets dp_{u,i,1}\times(dp_{u,k,0}+dp_{v,k,1})
$$

则 $\displaystyle c_1=(m-1)(m-2)^{n-1}\sum_{i=L}^n(dp_{rt,i,0}+dp_{rt,i,1})$。

考虑 $c_2$。同样树上背包。令两种颜色分别为 $A$，$B$。

每个节点有 $3$ 种颜色状态：

- $0$：其他颜色。
- $1$：颜色 $A$。
- $2$：颜色 $B$。

令 $dp_{u,c,i,j}$ 表示以 $u$ 为根的子树里面，$u$ 的颜色为 $c$，有 $i$ 个 $A$ 和 $j$ 个 $B$。初始有 $dp_{u,0,0,0}=dp_{u,1,1,0}=dp_{u,2,0,1}=1$。同时令当且枚举的节点颜色为 $d$。

枚举 $c,d\in\{0,1,2\}$。若 $c=d=1$ 或 $c=d=2$ 时，同色向接不合法，跳过。

- 若 $c=d=0$，则从 $m-2$ 个选择中选一个，扣除父亲节点的一个，还剩 $m-3$ 种选择。
- 若 $c\in\{1,2\}$，$d=0$，则有 $m-2$ 种选择。
- 其余情况下只有 $1$ 种选择。

令系数为 $w$，则转移方程为：

$$
dp_{u,c,i+x,j+y}=dp_{u,c,i,j}\times dp_{v,d,x,y}\times w
$$

则 $\displaystyle c_2=\sum_{c\in \{0,1,2\}}\sum_{i\ge L}\sum_{j\ge L}dp[rt][c][i][j]\times w$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1.2e2+10;
const int mod=998244353;
int n,m;
int L;
vector<int>G[N];
int deg[N],siz[N];
int w[N];
ll dp1[N][N][2],dp2[N][3][N][N];
ll tmp1[N][N][2],tmp2[N][3][N][N];
int invm2,inv2;
ll qpow(ll a,ll b) {
	ll ans=1;
	while(b) {
		if(b&1)ans=1ll*ans*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return ans;
}
void dfs(int u,int fa) {
	siz[u]=1;
	for(int i=0; i<=n; i++)dp1[u][i][0]=dp1[u][i][1]=0;
	dp1[u][0][0]=1,dp1[u][1][1]=w[u];
	for(int c=0; c<3; c++)for(int i=0; i<=n; i++)for(int j=0; j<=n; j++)dp2[u][c][i][j]=0;
	dp2[u][0][0][0]=dp2[u][1][1][0]=dp2[u][2][0][1]=1;
	for(int v:G[u]) {
		if(v==fa)continue;
		dfs(v,u);
		for(int i=0; i<=siz[u]; i++) {
			tmp1[u][i][0]=dp1[u][i][0];
			tmp1[u][i][1]=dp1[u][i][1];
			dp1[u][i][0]=dp1[u][i][1]=0;
		}
		for(int i=0; i<=siz[u]; i++) {
			for(int k=0; k<=siz[v]; k++) {
				dp1[u][i+k][0]=(dp1[u][i+k][0]+1ll*tmp1[u][i][0]*(dp1[v][k][0]+dp1[v][k][1]))%mod;
				dp1[u][i+k][1]=(dp1[u][i+k][1]+1ll*tmp1[u][i][1]*dp1[v][k][0])%mod;
			}
		}
		for(int c=0; c<3; c++) {
			for(int i=0; i<=siz[u]; i++) {
				for(int j=0; j<=siz[u]-i; j++) {
					tmp2[u][c][i][j]=dp2[u][c][i][j];
					dp2[u][c][i][j]=0;
				}
			}
		}
		for(int c=0; c<3; c++) {
			for(int d=0; d<3; d++) {
				if(c==d&&(c==1||c==2))continue;
				int w;
				if(c==0&&d==0)w=m-3;
				else if(c>0&&d==0)w=m-2;
				else w=1;
				for(int i=0; i<=siz[u]; i++) {
					for(int j=0; j<=siz[u]-i; j++) {
						for(int x=0; x<=siz[v]; x++) {
							for(int y=0; y<=siz[v]-x; y++) {
								dp2[u][c][i+x][j+y]=(dp2[u][c][i+x][j+y]+1ll*tmp2[u][c][i][j]*dp2[v][d][x][y]%mod*w%mod)%mod;
							}
						}
					}
				}
			}
		}
		siz[u]+=siz[v];
	}
}
ll s1,c1,c2,cnt;
int main() {
	cin>>n>>m,L=n/3+2;
	if(n<=3)return cout<<1ll*m*qpow(m-1,n-1)%mod,0;
	for(int i=1; i<n; i++) {
		int u,v;
		cin>>u>>v;
		G[u].push_back(v);
		G[v].push_back(u);
		deg[u]++,deg[v]++;
	}
	invm2=qpow(m-2,mod-2),inv2=qpow(2,mod-2);
	for(int i=1; i<=n; i++) {
		w[i]=1ll*qpow(m-1,deg[i]-1)%mod*qpow(invm2,deg[i])%mod;
	}
	dfs(1,0);
	for(int i=L; i<=n; i++)s1=(s1+dp1[1][i][0]+dp1[1][i][1])%mod;
	c1=1ll*(m-1)*qpow(m-2,n-1)%mod*s1%mod;
	for(int i=L; i<=n; i++) {
		for(int j=L; j<=n-i; j++) {
			c2=(c2+1ll*dp2[1][0][i][j]*(m-2)%mod)%mod;
			c2=(c2+dp2[1][1][i][j])%mod;
			c2=(c2+dp2[1][2][i][j])%mod;
		}
	}
	cout<<(((1ll*m*qpow(m-1,n-1)%mod-1ll*m*c1%mod)+mod)%mod+1ll*m*(m-1)%mod*inv2%mod*c2)%mod;
	return 0;
}
```
:::
