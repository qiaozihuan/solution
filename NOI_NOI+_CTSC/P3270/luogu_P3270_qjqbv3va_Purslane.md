# Solution

清新可爱的简单小题目。

我们将问题划分为两个阶段：

1. 给定了 $R_i$，计算有多少种情况（只区分是否比 B 神强）恰好有 $k$ 个人被偏序。

这个可以使用基础的二项式反演。设 $g_k$ 为钦定 $k$ 个人被偏序，$f_k$ 为实际有 $k$ 个人被偏序。则有

$$
g_k = \sum_{i\ge k} f_i \dbinom{i}{k}
$$

则

$$
f_k = \sum_{i \ge k} g_i (-1)^{i-k} \dbinom{i}{k}
$$

2. 对于每门课，计算得分的可能性。这时候假定谁比 B 考得高已经确定了。

那么设 $dp_{i,j,t}$ 为目前有 $i$ 种得分和 $j$ 个确定的人的方案数。转移的时候，假设下一种的分有 $x$ 个人，要乘上 $\dfrac{1}{x!}$。最后确定一下 B 神是否和比他弱的最强的人水平相同即可。

复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100+10,MOD=1e9+7;
int n,m,k,u[MAXN],r[MAXN],frac[MAXN],inv[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int C(int u,int d) {if(u>d||u<0) return 0;return frac[d]*inv[u]%MOD*inv[d-u]%MOD;}
int g[MAXN],dp[MAXN][MAXN],c[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	frac[0]=inv[0]=1;
	ffor(i,1,100) frac[i]=frac[i-1]*i%MOD,inv[i]=qpow(frac[i],MOD-2);
	ffor(i,1,m) cin>>u[i];
	ffor(i,1,m) cin>>r[i];
	ffor(i,0,n-1) {
		g[i]=C(i,n-1);
		ffor(j,1,m) g[i]=g[i]*C(r[j]-1,n-1-i)%MOD;
	}
	int ans1=0,ans2=1;
	ffor(i,k,n-1) ans1=(ans1+C(k,i)*(((i-k)%2)?-1:1)*g[i])%MOD;
	dp[0][0]=1;
	ffor(i,0,n-1) ffor(j,0,n-1) ffor(t,1,n-1-j) dp[i+1][j+t]=(dp[i+1][j+t]+dp[i][j]*inv[t])%MOD;
	ffor(i,1,m) {
		int ans=0;
		c[0]=1;
		ffor(j,1,n) c[j]=c[j-1]*(u[i]-j+1)%MOD*qpow(j,MOD-2)%MOD;
		ffor(a,0,n-1) ffor(b,0,n-1) if(a+b<=n-1) {
			int mul=dp[a][r[i]-1]*dp[b][n-r[i]]%MOD;
			ans=(ans+mul*c[a+b])%MOD;
			if(n-r[i]) ans=(ans+mul*c[a+b+1])%MOD;
		}
		ans=ans*frac[r[i]-1]%MOD*frac[n-r[i]]%MOD;
		ans2=ans2*ans%MOD;
	}
	cout<<(ans1*ans2%MOD+MOD)%MOD;
	return 0;
}
```
