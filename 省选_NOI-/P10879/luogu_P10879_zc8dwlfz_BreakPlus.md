考虑 $m=1, w=1$ 的时候怎么做。

令 $P(a \to b)$ 表示 $a$ 不断跳父亲能经过 $b$ 的概率；$P(a,b \to c)$ 表示 $a,b$ 的 LCA 为 $c$ 的概率。

一个经典的拆贡献方式（树上差分）：对于一个点 $x$，其贡献应为 $P(u \to x) + P(v \to x) - 2\sum_{x_0} P(u,v \to x_0) \cdot P(x_0 \to x)$。

不难发现对于任意 $(a,b)$，$P(a \to b)$ 可以较轻松地预处理出来。枚举 $b$，按编号从小到大，前缀和优化 DP 即可：

$$P(a \to b) = \dfrac{1}{r_a-l_a+1}\sum_{x \in [l_a, r_a]} P(x \to b)$$

问题在于如何计算 $P(a,b \to c)$。为什么不是 $P(a \to c) \cdot P(b \to c)$ 呢？因为有可能 $a,b$ 在未到达 $c$ 的时候就已经相交，算多了。

考虑通过钦定的手段，容斥计算答案。

+ 如果钦定 $a,b$ **最后一次相交**在 $c_0$ 处，那么计算 $Q(x \to y)$ 表示 $x$ 到 $y$ 走两条不相交路径的概率。但是 $Q$ 本身也只能容斥算了，似乎规约到很复杂的问题，一般来说必须 $\mathcal{O}(n^3)$。

+ 如果钦定 $a,b$ **第一次相交**在 $c_0$ 处，那么 $c_0$ 到 $c$ 的路径就任意了。我们可以很简单地写出转移：

$$P(a,b \to c) = P(a\to c) \cdot P(b \to c) - \sum_{c_0} P(a,b \to c_0) \cdot P^2(c_0 \to c)$$

也就是 $a,b$ 先走到 $c_0$，再各走各路（可以任意相交）走到 $c$。

综上，我们在 $\mathcal{O}(n^2)$ 的时间复杂度内解决了 $m=1$ 的问题。

----

由于期望线性性，我们可以对所有的点对 $(u_i, v_i)$，把所有的 $P(u_i, v_i \to x)$ 全叠在一起转移。正确性显然，每次修改转移都一样。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
inline ll read(){
	ll x; scanf("%lld",&x); return x;
}
const ll mod = 998244353;
inline ll qpow(ll a,ll b){
	ll ans=1, base=a;
	while(b){
		if(b&1) ans=ans*base%mod;
		base=base*base%mod;
		b>>=1;
	}
	return ans;
}
ll n,l[5005],r[5005],inv[5005];
ll m,u[5005],v[5005],w[5005],ans[5005];
ll dp[5005][5005], sum[5005][5005], out[5005];
int main(){
	n=read();
	for(ll i=0;i<=n;i++) inv[i]=qpow(i,mod-2);
	for(ll i=2;i<=n;i++){
		l[i]=read(), r[i]=read();
	}
	for(ll i=1;i<=n;i++){
		dp[i][i] = 1; sum[i][i] = 1;
		for(ll j=i+1;j<=n;j++){
			dp[i][j]=(sum[i][r[j]]-sum[i][l[j]-1]+mod)*inv[r[j]-l[j]+1]%mod;
			sum[i][j]=(dp[i][j]+sum[i][j-1])%mod;
		}
	}
	m=read();
	for(ll i=1;i<=m;i++){
		u[i]=read(), v[i]=read(), w[i]=read();
		for(ll j=1;j<=n;j++){
			ans[j]=(ans[j]+dp[j][u[i]]*dp[j][v[i]]%mod*w[i])%mod;
		}
	}
	for(ll i=n;i>=1;i--){
		for(ll j=i+1;j<=n;j++){
			ans[i]=(ans[i]+(mod-ans[j])*dp[i][j]%mod*dp[i][j])%mod;
		}
	}
	for(ll i=n;i>=2;i--){
		for(ll j=1;j<=m;j++){
			out[i]=(out[i]+(dp[i][u[j]]+dp[i][v[j]])*w[j])%mod;
		}
		for(ll j=i;j<=n;j++){
			out[i]=(out[i]+2*(mod-dp[i][j])*ans[j])%mod;
		}
	}
	for(ll i=2;i<=n;i++) printf("%lld ", out[i]);
	return 0;
}

```
