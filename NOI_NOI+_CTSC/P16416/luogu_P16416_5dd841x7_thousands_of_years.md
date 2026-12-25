真的跟 csp2025 t4 差不多唉。
## solution
首先思考🤔这个 $\operatorname{mex}$ 操作中，多加了 $1$ 个临时 $c_i$ 进去影响真的大吗？


如果我们假设没有加 $c_i$ 的操作，那么 $t$ 数组就是 $1,2,3\dots n$，加入了 $c_i$，如果 $c_i$ 恰好等于 $i$ 的话，$t_i$ 会变成 $t_i+1$，后面连续的 $c_j$ 如果都是 $i$ 的话，后面连续的 $t_j$ 也变成 $t_j+1$，直到 $c_j$ 不等于 $i$，$t_j$ 变成 $i$。

我们考虑先钦定一种 $t$ 数组，然后求出得出这个 $t$ 数组的排列个数。

那么对于每个 $i+1$ 的连续段，设区间为 $[l,r]$，那么需要满足 $c_i=l$，且 $r+1$ 位置满足 $c_i \ne l$。

你突兀的出现一个 $c_i \ne l$ 跟前面格格不入啊，考虑容斥成相同条件来做就行了。

然后我们把这个过程移到 dp 里面来做，我们关心的是连续段长度，于是设 $dp_{i,j,k}$ 为当前为 $i$ 号点，长度为 $j$ 的权值和，无限制位置个数为 $k$ 个，做到 $O(n^3)$。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define endl "\n"
#define int long long
using namespace std;
const int N=5e2+9,mod=998244353;
int n,c[N],a[N],b[N],dp[N][N][N],num[N];
int sum2[N][N];
namespace zuhe{
	int inc[N],inv[N];
	int qpow(int a,int b)
	{
		int res=1;
		while(b)
		{
			if(b&1) res=res*a%mod;
			a=a*a%mod;
			b>>=1;
		}
		return res;
	}
	void prework(int num)
	{
		inc[0]=inv[0]=1;
		for(int i=1;i<=num;i++)
		{
			inc[i]=inc[i-1]*i%mod;
		}
		inv[num]=qpow(inc[num],mod-2);
		for(int i=num-1;i>=1;i--)
			inv[i]=inv[i+1]*(i+1)%mod;
	}
	int C(int n,int m)
	{
		if(n<0 || m<0 || n-m<0) return 0;
		return inc[n]*inv[m]%mod*inv[n-m]%mod;
	}
}using namespace zuhe;
void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>c[i];
		if(c[i]<=n+2)
			num[c[i]]++;
	}
	prework(n+1);
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){
		cin>>b[i];
	}
	for(int i=1;i<=n;i++)
	{
		sum2[i][i-1]=1;
		sum2[i][i]=(a[i]*(i+1)+b[i])%mod;
		for(int j=i+1;j<=n;j++)
		{
			sum2[i][j]=sum2[i][j-1]*((a[j]*(j+1)+b[j])%mod)%mod;
		}
	}
	dp[0][0][0]=1;
	for(int i=1;i<=n;i++)
	{
		/*钦定为+1 点，加长度*/
		for(int j=1;j<=i;j++)
		{
			for(int k=0;k+j<=i;k++)
			(dp[i][j][k]+=dp[i-1][j-1][k])%=mod;
		}
		for(int j=0;j<=i;j++)
		{
			for(int k=0;k+j<=i;k++)
			{
				/*钦定为不加1，容斥为相同*/
				(dp[i][0][k]-=C(num[i-j],j+1)*inc[j+1]%mod*sum2[i-j][i-1]%mod*(((i-j)*a[i]+b[i])%mod)%mod*dp[i-1][j][k]%mod)%=mod;
				/*钦定为不加1，容斥为任意条件*/
				(dp[i][0][k+1]+=C(num[i-j],j)*inc[j]%mod*sum2[i-j][i-1]%mod*(((i-j)*a[i]+b[i])%mod)%mod*dp[i-1][j][k]%mod)%=mod;
			}
		}
	}
	int Ans=0;
	for(int k=0;k<=n;k++)
	{
		int res=dp[n][0][k]*inc[k]%mod;
		Ans+=res;
		Ans%=mod;
	}
	for(int j=1;j<=n;j++)
	{
		for(int k=0;k+j<=n;k++)
		{
			int res=dp[n][j][k]*C(num[n-j+1],j)%mod*inc[j]%mod*sum2[n+1-j][n]%mod*inc[k]%mod;
			Ans+=res;
			Ans%=mod;
		}
	}
	Ans=(Ans+mod)%mod;
	cout<<Ans;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T=1;
//	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
```

::::

考虑去优化它，先把状态维度压一下，发现其实第二维是可以直接拉出来变成转移复杂度的，然后再发现个数和是 $O(n)$ 的，那么对于转移中 $j$ 的枚举长度其实也是 $O(n)$ 的，加上当前长度是否合法的判断，就是$O(n^2)$ 的了。
::::info[code]
```cpp
#include<bits/stdc++.h>
#define endl "\n"
#define int long long
using namespace std;
const int N=5e3+9,mod=998244353;
int n,c[N],a[N],b[N],dp[N][N],num[N];
int sum2[N][N];
namespace zuhe{
	int inc[N],inv[N];
	int qpow(int a,int b)
	{
		int res=1;
		while(b)
		{
			if(b&1) res=res*a%mod;
			a=a*a%mod;
			b>>=1;
		}
		return res;
	}
	void prework(int num)
	{
		inc[0]=inv[0]=1;
		for(int i=1;i<=num;i++)
		{
			inc[i]=inc[i-1]*i%mod;
		}
		inv[num]=qpow(inc[num],mod-2);
		for(int i=num-1;i>=1;i--)
			inv[i]=inv[i+1]*(i+1)%mod;
	}
	int C(int n,int m)
	{
		if(n<0 || m<0 || n-m<0) return 0;
		return inc[n]*inv[m]%mod*inv[n-m]%mod;
	}
}using namespace zuhe;
void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>c[i];
		if(c[i]<=n+2)
			num[c[i]]++;
	}
	prework(n+1);
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){
		cin>>b[i];
	}
	for(int i=1;i<=n;i++)
	{
		sum2[i][i-1]=1;
		sum2[i][i]=(a[i]*(i+1)+b[i])%mod;
		for(int j=i+1;j<=n;j++)
		{
			sum2[i][j]=sum2[i][j-1]*((a[j]*(j+1)+b[j])%mod)%mod;
		}
	}
	dp[0][0]=1;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<=i;j++)
		{
			if(num[i-j]>=j)
			{
				for(int k=0;k+j<=i;k++)
				{
					/*钦定为不加1，容斥为相同*/
					(dp[i][k]-=C(num[i-j],j+1)*inc[j+1]%mod*sum2[i-j][i-1]%mod*(((i-j)*a[i]+b[i])%mod)%mod*dp[i-j-1][k]%mod)%=mod;
					/*钦定为不加1，容斥为任意条件*/
					(dp[i][k+1]+=C(num[i-j],j)*inc[j]%mod*sum2[i-j][i-1]%mod*(((i-j)*a[i]+b[i])%mod)%mod*dp[i-j-1][k]%mod)%=mod;
				}
			}
		}
	}
	int Ans=0;
	for(int k=0;k<=n;k++)
	{
		int res=dp[n][k]*inc[k]%mod;
		Ans+=res;
		Ans%=mod;
	}
	for(int j=1;j<=n;j++)
	{
		for(int k=0;k+j<=n;k++)
		{
			int res=dp[n-j][k]*C(num[n-j+1],j)%mod*inc[j]%mod*sum2[n+1-j][n]%mod*inc[k]%mod;
			Ans+=res;
			Ans%=mod;
		}
	}
	Ans=(Ans+mod)%mod;
	cout<<Ans;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T=1;
//	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
```
::::
