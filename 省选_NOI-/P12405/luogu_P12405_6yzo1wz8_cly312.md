令 $C_t(i)$ 表示第 $t$ 次操作后大小为 $i$ 的星团的数量。

容易得到 $C_t = \binom{n+t-1}{t}$。

定义 $P_t(x)=\sum_{i\ge1}C_t(i)x^i$。

要求的答案就是 $P_m(k)=\sum_{i\ge1}C_m(i)k^i \pmod {998244353}$。

分析每次操作：对于每个大小为 $i\ge2$ 的星团（有 $C_t(i)$ 个），都增加了 $\sum_{j=1}^{i-1} x^j$ 到总和中。

$$P_{t+1}(x)=P_t(x)+\sum_{i\ge2}C_t(i)\sum_{j=1}^{i-1} x^j$$
$$
\begin{aligned}
&= \frac{x}{x-1} \sum_{i\ge2} C_t(i) (x^{i-1} - 1) \\
&= \frac{x}{x-1} \left[ \sum_{i\ge2} C_t(i) x^{i-1} - \sum_{i\ge2} C_t(i) \right] \\
&= \frac{x}{x-1} \left[ \frac{1}{x} (P_t(x) - C_t(1)x) - (C_t - C_t(1)) \right] \\
&= \frac{1}{x-1} \left( P_t(x) - C_t(1)x \right) - \frac{x}{x-1} \left( C_t - C_t(1) \right) \\
&= \frac{P_t(x)}{x-1} - \frac{C_t(1)x}{x-1} - \frac{x C_t}{x-1} + \frac{x C_t(1)}{x-1} \\
&= \frac{P_t(x)}{x-1} - \frac{x C_t}{x-1}.
\end{aligned}
$$

令 $Ans(t)$ 表示第 $t$ 次操作后所有星团的闪耀度之和。即 $Ans(t)=P_t(k)$。

将 $x=k$ 代入上式（需要 $k\neq 1$)，得 $  Ans(t+1)=Ans(t) \cdot \frac{k}{k-1} -\frac{kC_t}{k-1}\pmod {P}$。

令 $K=\frac{k}{k-1} \pmod{P}$。

递推关系变为：$Ans(t+1) = K \cdot Ans(t) - K \cdot C_t \pmod{P}$，直接递推即可。

边界情况：$k=1$，总闪耀度就是星团的总个数，$m$ 次操作后的总个数为 $C_m = \binom{n+m-1}{m}$。直接计算即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll P=998244353;
ll qpow(ll a,ll b){
	ll res=1;
	a%=P;
	while(b>0){
		if(b&1) res=(res*a)%P;
		a=(a*a)%P;
		b/=2;
	}
	return res;
}
ll mod_inv(ll n){
	return qpow(n,P-2);
}
const int MAXN=4000005;
ll fact[MAXN],invfact[MAXN];
void pre(){
	fact[0]=1;
	for(int i=1;i<MAXN;i++){
		fact[i]=(fact[i-1]*i)%P;
	}
	invfact[MAXN-1]=mod_inv(fact[MAXN-1]);
	for(int i=MAXN-2;i>=0;i--){
		invfact[i]=(invfact[i+1]*(i+1))%P;
	}
}
ll binom(int n,int k){
	if(k<0||k>n||n<0) return 0;
	ll term1=fact[n];
	ll term2=invfact[k];
	ll term3=invfact[n-k];
	return (((term1*term2)%P)*term3)%P;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	pre();
	int T;
	cin>>T;
	while(T--){
		int n,m;
		ll k;
		cin>>n>>m>>k;
		if(k==1){
			cout<<binom(n+m-1,m)<<'\n';
			continue;
		}
		ll k_minus_1=(k-1+P)%P;
        ll k_minus_1_inv=mod_inv(k_minus_1);
        ll K_val=(k*k_minus_1_inv)%P;
        ll ans=qpow(k,n);
        for (int t=0;t<m;++t) {
             ll C_t=binom(n+t-1,t);
             ll sub=(K_val*C_t)%P;
             ans=(K_val*ans)%P;
             ans=(ans-sub+P)%P;
        }
        cout<<ans<<'\n';
	}
}
```
