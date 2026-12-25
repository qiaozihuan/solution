不妨考虑在第一个最大前缀和处计数。

假若这个点是 $k$ 并且这个前缀和的数集为 $v$ 那么这个时候考虑前缀和里面和后面怎么填的方案数乘起来再乘一个前缀和。

现在求需要求出这两个 dp 数组：

$f_{v}$ 前缀和数集合为 $v$ 且最大前缀和为 $\sum_{v} a_i$ 的方案数。

$g_{v}$ 待填的数（后缀）的前缀和恒小于 $0$ 的方案数。

后一个很好转移，这里略去。

只考虑 $f$ 怎么转移。

考虑使用填表法。

对于一个集合 $i$ 我们把数 $j$ 加到最开头，那么假若 $i$ 的和大于 $0$ 那么 $f_{i+2^j}$ 就会增加 $f_i$ 否则就没有贡献。

那么我们最后就在 $O(n \times 2^n)$ 的时间复杂度内解决了这个问题：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxv = 1048600;
const int maxn = 22;
const int mod = 998244353;
int sum[maxv],val[maxv],f[maxv],g[maxv];//前缀为 sum[i] 后缀小于 0 的方案数 
int a[maxn],n,ans;
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=0;i<(1ll<<n);i++){
		for(int j=1;j<=n;j++){
			if(i&(1ll<<(j-1))){
				sum[i]+=a[j];
				val[i]=(val[i]+a[j]+mod)%mod;
			}
		}
	}
	g[0]=1;
	for(int i=0;i<(1ll<<n);i++){
		for(int j=1;j<=n;j++){
			if(i&(1ll<<(j-1))){
				g[i]=(g[i]+g[i-(1ll<<(j-1))])%mod;
			}
		}
		if(sum[i]>0) g[i]=0; 
	}
	f[0]=1;
	for(int i=0;i<(1ll<<n);i++){
		for(int j=1;j<=n;j++){
			if(!(i&(1ll<<(j-1)))){
				if(sum[i]>0||i==0) f[i+(1ll<<(j-1))]=(f[i+(1ll<<(j-1))]+f[i])%mod;
			}
		}
	}
	for(int i=0;i<(1ll<<n);i++){
		ans=(ans+val[i]*(f[i]*g[(1<<n)-1-i]%mod))%mod;
	}
	cout<<ans%mod<<'\n';
	return 0;
} 


					               
```
