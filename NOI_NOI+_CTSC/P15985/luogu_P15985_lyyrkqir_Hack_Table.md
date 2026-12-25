考虑拆贡献。对于每一个位置 $i$ 满足 $0 \le i < m$，都算出当前局面的最低得分为 $i$ 以及有 $x$ 个玩家的得分为 $i$，让这 $x$ 个人抛骰子的期望贡献（注意可能会有人没有抛骰子，因为前面有人抛骰子后的得分已经大于等于 $m$ 了）。 

这样算的好处是，每一个人都是独立的了。于是设 $f_i$ 为玩家一直抛骰子直到得分 $\ge i$，得分为 $i$ 的期望次数，$g_i$ 为玩家一直抛骰子直到得分 $\ge i$，得分在 $(i,m)$ 的期望次数。于是到达此局面的概率为
$$\binom{n}{x} f_i^x g_i^{n-x}$$

---

接下来我们需要算这个局面的期望次数。当 $i+k<m$，期望次数显然为 $x$。否则，一个人抛完后的得分 $\ge m$ 的期望次数为 $p_i=\frac{i+k-m+1}{k}$。故期望次数为
$$\sum_{j=1}^x (1-p_i)^{j-1}=\sum_{j=0}^{x-1} (1-p_i)^j=\frac{1-(1-p_i)^x}{p_i}$$

---

最后只需求出 $f_i$ 和 $g_i$ 即可。 \
求 $f_i$ 是容易的，只需枚举玩家前面一次的得分：
$$f_i=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j}{k}$$
求 $g_i$ 同理可得：
$$
\begin{aligned}
g_i&=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j \times \max(0,\min(j+k,m-1)-(i+1)+1)}{k} \\
&=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j \times \max(0,\min(j+k,m-1)-i)}{k} \\
&=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j \times (\min(j+k,m-1)-i)}{k} \\
&=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j \times \min(j+k,m-1)}{k}-f_i \times i \\
&=\frac{\sum_{j=\max(0,i-k)}^{i-1} f_j \times \min(j+k,m-1)}{k}-f_i \times i
\end{aligned}
$$
特别地，当 $i=0$ 时，$f_i=1$，$g_i=0$。 \
随便维护一下就行了。

---

综上，答案为

$$\sum_{i=0}^{m-1} \sum_{x=1}^n \binom{n}{x} \times f_i^x \times g_i^{n-x} \times \begin{cases}
x  & \text{ if } i < m-k  \\
\frac{1-(1-p_i)^x}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \sum_{x=1}^n \begin{cases}
\binom{n}{x} \times f_i^x \times g_i^{n-x} \times x  & \text{ if } i < m-k  \\
\binom{n}{x} \times f_i^x \times g_i^{n-x} \times \frac{1-(1-p_i)^x}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \begin{cases}
\sum_{x=1}^n \binom{n-1}{x-1} \times n  \times f_i^x \times g_i^{n-x} & \text{ if } i < m-k  \\
\sum_{x=1}^n \binom{n}{x} \times f_i^x \times g_i^{n-x} \times \frac{1-(1-p_i)^x}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \begin{cases}
f_i \times n \times \sum_{x=0}^{n-1} \binom{n-1}{x} \times f_i^x \times g_i^{n-1-x} & \text{ if } i < m-k  \\
\frac{\sum_{x=1}^n \binom{n}{x} \times f_i^x \times g_i^{n-x} \times (1-(1-p_i)^x)}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \begin{cases}
f_i \times n \times (f_i+g_i)^{n-1} & \text{ if } i < m-k  \\
\frac{\sum_{x=1}^n \binom{n}{x} \times f_i^x \times g_i^{n-x}-\binom{n}{x} \times f_i^x \times g_i^{n-x} \times (1-p_i)^x}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \begin{cases}
f_i \times n \times (f_i+g_i)^{n-1} & \text{ if } i < m-k  \\
\frac{\sum_{x=1}^n \binom{n}{x} \times f_i^x \times g_i^{n-x}-\binom{n}{x} \times (f_i(1-p_i))^x \times g_i^{n-x})}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
$$\sum_{i=0}^{m-1} \begin{cases}
f_i \times n \times (f_i+g_i)^{n-1} & \text{ if } i < m-k  \\
\frac{(f_i+g_i)^n-(f_i(1-p_i)+g_i)^n)}{p_i}  & \text{ if } i \ge m-k
\end{cases}$$
:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
typedef long double ldb;
const ll mod=1e9+7;
int n,k,m;
ll f[1000005];
ll g[1000005];
ll p[1000005];
ll sum[1000005];
ll sum2[1000005];
ll ksm(ll x,ll y){
	ll ans=1;
	while(y){
		if (y&1){
			ans=ans*x%mod;
		}
		x=x*x%mod;
		y/=2;
	}
	return ans;
}
int main(){
	scanf("%d%d%d",&n,&k,&m);
	ll ans=0;
	for(int i=0;i<m;i++){
		if (i==0){
			f[i]=sum[i]=1;
		}else{
			f[i]=(sum[i-1]-(i-k>0?sum[i-k-1]:0)+mod)*ksm(k,mod-2)%mod;
			if (max(0,i-k)+k<=m-1){
				if (i-1+k<=m-1){
					g[i]=((sum2[i-1]-(i-k>0?sum2[i-k-1]:0)+mod)*ksm(k,mod-2)%mod+f[i]*k%mod-f[i]*i%mod+mod)%mod;
				}else{
					g[i]=(((sum[i-1]-sum[m-1-k]+mod)*(m-1)%mod+sum2[m-1-k]-(i-k>0?sum2[i-k-1]:0)+mod)*ksm(k,mod-2)%mod+(sum[m-1-k]-(i-k>0?sum[i-k-1]:0)+mod)-f[i]*i%mod+mod)%mod;
				}
			}else{
				g[i]=f[i]*(m-1-i)%mod;
			}
			sum[i]=(sum[i-1]+f[i])%mod;
			sum2[i]=(sum2[i-1]+f[i]*i%mod)%mod;
		}
		if (i<m-k){
			ans=(ans+f[i]*n%mod*ksm(f[i]+g[i],n-1)%mod)%mod;
		}else{
			p[i]=(i+k-m+1)*ksm(k,mod-2)%mod;
			ans=(ans+(ksm(f[i]+g[i],n)-ksm(f[i]*(1-p[i]+mod)%mod+g[i],n)+mod)*ksm(p[i],mod-2)%mod)%mod;
		}
	}
	printf("%lld\n",ans);
	return 0;
}
```
:::
