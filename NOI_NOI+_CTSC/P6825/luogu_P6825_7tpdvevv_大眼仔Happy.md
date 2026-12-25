[题目传送门](https://www.luogu.com.cn/problem/P6825)

# Solution

显然是莫反，直接上柿子。

$$
\begin{aligned}&
\sum_{i=1}^n\sum_{j=1}^n\gcd(i,j)^{i+j}
\\=&
\sum_{d=1}^n\sum_{i=1}^n\sum_{j=1}^n d^{i+j}[\gcd(i,j)=d]
\\=&
\sum_{d=1}^n\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor\frac{n}{d}\rfloor} d^{id+jd}(\sum_{k|i,k|j}\mu(k))
\\=&
\sum_{d=1}^n\mu(d)\sum_{k=1}^{\lfloor\frac{n}{d}\rfloor}(\sum_{i=1}^{\lfloor\frac{n}{kd}\rfloor}d^{ikd})^2
\end{aligned}
$$

令 $N=\lfloor\dfrac{n}{d}\rfloor$，$D=d^d$，则

$$
\begin{aligned}{\rm calc}(d)=&
\sum_{k=1}^{\lfloor\frac{n}{d}\rfloor}(\sum_{i=1}^{\lfloor\frac{n}{kd}\rfloor}d^{ikd})^2
\\=&
\sum_{k=1}^N(\sum_{i=1}^{\lfloor\frac{N}{k}\rfloor}D^{ik})^2
\end{aligned}
$$

这个东西可以枚举倍数，时间复杂度为调和级数 $H_N=O(N\log N)$。

最后放缩一下也是 $O(n\log n)$，不过感觉比等比数列求和要常数小要好写，是 rank 2。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1.5e6+5;
ll inline read()
{
	ll num=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){num=(num<<3)+(num<<1)+(ch^48);ch=getchar();}
	return num*f;
}
int T,n,tot;ll mod,f[N],sum[N],ans;
ll p[N],mu[N];bool vis[N];
ll qp(ll a,ll b){ll res=1;a%=mod;while(b){if(b&1)res=res*a%mod;a=a*a%mod;b>>=1;}return res;}
ll inc(ll x,ll y){return x+y>=mod?x+y-mod:x+y;}
ll dec(ll x,ll y){return x<y?x-y+mod:x-y;}
void InitMu()
{
	mu[1]=1;f[0]=1;n=1.5e6;
	for(int i=2;i<=n;i++)
	{
		if(!vis[i])p[++tot]=i,mu[i]=-1;
		for(int j=1;i*p[j]<=n;j++)
		{
			vis[i*p[j]]=1;
			if(i%p[j]==0)break;
			mu[i*p[j]=-mu[i];
		}
	}
}
void CalcSumPow(int x,ll D)
{
	for(int i=1;i<=x;i++)f[i]=1ll*f[i-1]*D%mod,sum[i]=0;
	for(int i=1;i<=x;i++)
		for(int j=i;j<=x;j+=i)
			sum[i]=inc(sum[i],f[j]);
	for(int i=1;i<=x;i++)sum[i]=sum[i]*sum[i]%mod;
	for(int i=1;i<=x;i++)
	{
		if(mu[i]==0)continue;
		if(mu[i]==1)ans=inc(ans,sum[i]);
		if(mu[i]==-1)ans=dec(ans,sum[i]);
	}
}
void solve()
{
	n=read();mod=read();ans=0;
	for(int d=1;d<=n;d++)CalcSumPow(n/d,qp(d,d));
	printf("%lld\n",ans);
}
int main(){
	InitMu();T=read();while(T--)solve();
	return 0;
}
```
