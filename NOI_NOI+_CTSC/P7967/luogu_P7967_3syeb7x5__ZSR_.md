### [P7967 [COCI2021-2022#2] Magneti](https://www.luogu.com.cn/problem/P7967)

为了方便，我们先把 $r_i$ 从小到大排序，这样的话对于 $r_i \leq r_j$，只要 $r_j$ 满足限制，$r_i$ 就一定满足限制。

然后令 $dp_{i,j,k}$ 表示对于前 $i$ 个磁铁，分成 $j$ 组，共占用的长度为 $k$ 的方案数。转移分三种情况。$i$ 作为新的一组，$dp_{i,j,k}=dp_{i-1,j-1,k-1}$。$i$ 连接前 $j$ 个组中的某一个的一端，$dp_{i,j,k}=dp_{i,j,k}+dp_{i-1,j,k-r_i} \times j \times 2$。$i$ 把前面两个组连接起来，$dp_{i,j,k}=dp_{i,j,k}+dp_{i-1,j+1,k-2 \times r_i + 1} \times j \times (j+1)$，乘 $j \times (j+1)$ 的原因是随机选出两个组连接起来，顺序有影响，方案数是 $A_j^2$。

最后对答案有贡献的状态为 $dp_{n,1,k}$。然而占用 $k$ 个长度后可能还会剩下一些长度，这些长度可以放在任意两个磁铁间。方案数相当于是 $x_1+..+x_{n+1}=l-k$ 的整数解的个数。根据插板法，易得方案数为 $C_{l-k+n}^n$。因此 $ans=\sum_{k=1}^m dp_{n,1,k} \times C_{l-k+n}^n$。

code
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=60,M=10010,mod=1e9+7;
int n,m;
int r[N];
int dp[N][N][M];
int f[M+N],g[M+N];
inline int ksm(int a,int b)
{
    int res=1;
    while (b)
    {
        if (b&1) res=1ll*res*a%mod;
        a=1ll*a*a%mod;
        b>>=1;
    }
    return res;
}
inline void prework()
{
    f[0]=g[0]=1;
    for (int i=1;i<N+M;++i)
    {
        f[i]=i*f[i-1]%mod;
        g[i]=g[i-1]*ksm(i,mod-2)%mod;
    }
    return;
}
inline int get(int a,int b)
{
    return f[a]*g[b]%mod*g[a-b]%mod;
}
signed main()
{
	scanf("%lld%lld",&n,&m);
	for (int i=1;i<=n;++i) scanf("%lld",&r[i]);
	sort(r+1,r+n+1);
	prework();
	dp[0][0][0]=1;
	for (int i=1;i<=n;++i)
	{
		for (int j=1;j<=i;++j)
		{
			for (int k=1;k<=m;++k)
			{
				dp[i][j][k]=dp[i-1][j-1][k-1];
				if (k>=r[i]) dp[i][j][k]=(dp[i][j][k]+dp[i-1][j][k-r[i]]*j%mod*2)%mod;
				if (k>=2*r[i]-1) dp[i][j][k]=(dp[i][j][k]+dp[i-1][j+1][k-2*r[i]+1]*j%mod*(j+1)%mod)%mod;
			}
		}
	}
	int ans=0;
	for (int k=1;k<=m;++k) ans=(ans+dp[n][1][k]*get(m-k+n,n)%mod)%mod;
	printf("%lld\n",ans); 
	return 0;
}
```
