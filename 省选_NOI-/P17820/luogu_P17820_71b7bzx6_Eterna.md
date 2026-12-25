为啥我不会。

记 $x_t$ 为摸出了 $t$ 个球之后，摸出球中的最小的出现次数。

那么第 $(t+1)$ 次猜测正确的概率是 $\dfrac{n-x_t}{nk-t}$，于是答案为 $\displaystyle \sum _{t=0}^{nk-1}\dfrac{n-\mathbb{E}[x_t]}{nk-t}$。

然后使用 $\mathbb{E}[x]=\sum_{r \ge 1} \Pr(x \ge r)$ 拆贡献。

问题转换为求出摸出前 $t$ 个球后，每种球都出现了至少 $r$ 次的概率。

设 $f_{r,i,t}$ 表示有 $i$ 种颜色，取 $t$ 次中每种都至少有 $r$ 个的方案数。

考虑从 $r+1$ 转移到 $r$，枚举有 $(i-p)$ 中颜色恰好选了 $r$ 次，其余 $p$ 中选了 $\ge r+1$ 次。可以得到

$$f_{r,i,t}=\sum _{p=0}^{i}\binom{i}{p}\binom{n}{r}^{i-p}f_{r+1,p,t-r(i-p)}$$

直接转移即可，只考虑有用的状态，时间复杂度 $\mathcal{O}\big(n^2k^3\big)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=805,M=8005,K=11,mod=998244353;
int n,k,ans,fac[M],fnv[M],inv[M],E[M],q[K],f[K][M];
inline int ksm(int x,int y=mod-2){
	int res=1;
	for(;y;y>>=1,(x*=x)%=mod)
		if(y&1)(res*=x)%=mod;
	return res;
}
inline int C(int x,int y){
	return fac[x]*fnv[y]%mod*fnv[x-y]%mod;
}
signed main(){
	cin>>n>>k,fac[0]=fnv[0]=inv[1]=1;
	for(int i=2;i<=n*k;++i)inv[i]=inv[mod%i]*(mod-mod/i)%mod;
	for(int i=1;i<=n*k;++i)fac[i]=fac[i-1]*i%mod,fnv[i]=fnv[i-1]*inv[i]%mod;
	f[0][0]=1;
	for(int r=n;r;--r){
		q[0]=1;for(int j=1;j<=k;++j)q[j]=q[j-1]*C(n,r)%mod;
		for(int i=k;i;--i)
			for(int p=0;p<i;++p)
				for(int t=r*(i-p);t<=n*k;++t)
					(f[i][t]+=C(i,p)*q[i-p]%mod*f[p][t-r*(i-p)])%=mod;
		for(int t=0;t<n*k;++t)(E[t]+=f[k][t]*ksm(C(n*k,t)))%=mod;
	}
	for(int t=0;t<n*k;++t)(ans+=(n-E[t]+mod)%mod*inv[n*k-t])%=mod;
	cout<<ans<<'\n';return 0;
}
```
:::
