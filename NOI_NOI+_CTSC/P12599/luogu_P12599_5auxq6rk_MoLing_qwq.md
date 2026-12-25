以下 $x/y$ 指 $x$ 除以 $y$ 下取整。

$$
Ans_n=\sum_{i=1}^n\sum_{j=1}^n\mu(ij)ij
$$

注意 $\mu$ 积性，$x$ 有平方因子时 $\mu(x)=0$。

$$
\sum_{i=1}^n\sum_{j=1}^n[\gcd(i,j)=1]\mu(i)\mu(j)ij
$$

莫比乌斯反演。

$$
\sum_{i=1}^n\sum_{j=1}^n\sum_{d\mid i,j}\mu(d)\mu(i)\mu(j)ij
$$

交换和号。

$$
\sum_{d=1}^n\mu(d)\sum_{i=1}^{n/d}\sum_{j=1}^{n/d}\mu(id)\mu(jd)(id)(jd)
$$

记 $f(n,d)=\sum_{i=1}^{n/d}\mu(id)id$。

$$
Ans_n=\sum_{d=1}^n\mu(d)f(n,d)^2
$$

考虑差分。

$$
Ans_n-Ans_{n-1}=\sum_{d=1}^{n}\mu(d)(f(n,d)^2-f(n-1,d)^2)
$$

注意到 $f(n,d)$ 和 $f(n-1,d)$ 只在 $d\mid n$ 时不为零。

$$
f(n,d)-f(n-1,d)=[d\mid n]\mu(n)n
$$

在 $n$ 增大的过程中，记录当前的所有 $f(n,d)$，枚举 $n$ 的因子 $d$ 即可更新 $f(n,d)$ 并计算 $Ans_n-Ans_{n-1}$。

记 $\sigma_0(n)=\sum_{d\mid n}1$。则可以用 $\sum_{i=1}^n\sigma_0(i)$ 的计算量求出 $Ans_1,\dots,Ans_n$。而

$$
\sum_{i=1}^n\sigma_0(i)=\sum_{i=1}^n\sum_{d\mid n}1=\sum_{d=1}^n(n/d)
$$

是 $O(n\log n)$ 的。

$n$ 的最大值是 $N=10^6$，于是本题以 $O(N\log N+T)$ 的时间复杂度完成了。

根本不卡常，常数较大也随便过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 1000000
#define mod 998244353
int T,n,mu[N+9],prime[N+9],cnt;
bool p[N+9];
void sieve(int n){
	cnt=0;mu[1]=1;
	for(int i=2;i<=n;++i)p[i]=1;
	for(int i=2;i<=n;++i){
		if(p[i])prime[++cnt]=i,mu[i]=-1;
		for(ll j=1;j<=cnt&&i*prime[j]<=n;++j){
			p[i*prime[j]]=0;
			if(i%prime[j]==0){mu[i*prime[j]]=0;break;}
			mu[i*prime[j]]=-mu[i];
		}
	}
}
ll ans[N+9],f[N+9];
vector<int> v[N+9];
int main(){
    sieve(N);
    for(int i=5;i<=N;++i)for(int j=i;j<=N;j+=i)v[j].push_back(i);
    for(int i=1,d;i<=N;++i){
        ans[i]=ans[i-1];
        d=mu[i]*i;
        for(int j=1;j<=4;++j)if(i%j==0){
            ans[i]-=mu[j]*f[j]*f[j];
            f[j]+=d;f[j]%=mod;
            ans[i]+=mu[j]*f[j]*f[j];
            ans[i]=(ans[i]%mod+mod)%mod;
        }
        for(int j:v[i]){
            ans[i]-=mu[j]*f[j]*f[j];
            f[j]+=d;f[j]%=mod;
            ans[i]+=mu[j]*f[j]*f[j];
            ans[i]=(ans[i]%mod+mod)%mod;
        }
    }
	scanf("%d",&T);
	while(T--)scanf("%d",&n),printf("%lld\n",ans[n]);
	return 0;
}
```
