血的教训了，以后会写特殊性质的时候一定先写了再去冲 T2...

首先可以很容易想出朴素的 dp 状态，令 $dp_{i,0/1}$ 表示前 $i$ 个数，最后一个子串以 $i$ 结尾，子串不能/能被 $D$ 整除的方案数。

然后我们枚举上一个子串的结尾 $j$，令 $Calc(j+1,i)$ 表示 $[j+1,i]$ 这段子串能否被 $D$ 整除，

我们来看 $Calc(l,r)$ 为真的条件，我们令 $rm_i$ 表示 $[1,i]\bmod D$ 意义下的数，

那么 $Calc(l,r)=[rm_r-10^{r-l+1}rm_l\equiv 0\pmod{D}]$。

转移方程为：
$$
\begin{cases}
dp_{i,0}=dp_{i,0}+dp_{j,1} ,Calc(j+1,i)=0\\
dp_{i,1}=dp_{i,1}+dp_{j,0}+dp_{j,1},Calc(j+1,i)=1
\end{cases}
$$
然后就可以做到 $\mathcal{O}(n^2)$ 了，可以获得 50 pts。

还有一个特殊性质 $\gcd(D,10)=1$，当时我想到求逆元和把 $2、5$ 分离出来但是没想清楚没写，其实这个就是正解...

我们再来看 $Calc(l,r)$ 的式子，
$$
rm_r-10^{r-l+1}rm_{l-1}\equiv 0\pmod D\\
rm_r\equiv 10^{r-l+1}rm_{l-1}\pmod D\\
$$
若 $\gcd(D,10)=1$，那么 $10$ 在 $\bmod D$ 意义下存在逆元，那么上式化为：
$$
10^{-r}rm_{r}\equiv 10^{-(l-1)}rm_{l-1}\pmod D
$$
我们对 $10^{-i}rm_i$ 开桶即可 $\mathcal{O}(1)$ 转移，对于第一种转移我们用 $\sum_{0\le j<i} f_{j,1}$ 减去所有满足 $Calc(j+1,i)=1$ 的 $f_{j,1}$ 即可（即两个桶分别记录符合条件的 $f_{j,0/1}$ 的和）。

然后我们尝试推广到 $\gcd(D,10)>1$ 的情况，

即把 $D$ 的 $2、5$ 因子提出来，$D=2^a5^bd$，

那么 $Calc(l,r)$ 的式子变形为：
$$
rm_r\equiv 10^{r-l+1}rm_{l-1}\pmod D\\
rm_r\equiv 10^{r-l+1}rm_{l-1}\pmod D\land rm_r\equiv 10^{r-l+1}rm_{l-1}\pmod {2^a5^b}\\
$$
令 $c=\max(a,b)$，显然 $c\le \log D=20$，然后我们讨论 $len=r-l+1$ 和 $c$ 的关系。

- 若 $len<c$，发现对于每个 $r$，这样的 $l$ 不超过 $\log$ 个，直接枚举计算。

- 若 $len\ge c$，那么第二个式子等价于 $rm_r\equiv 0\pmod {2^a5^b}$，我们发现这个余数只与后 $c$ 位有关所以我们在前面枚举 $len<c$ 时顺便算出来这个余数 $rem$，若 $rm_r\not\equiv 0\pmod {2^a5^b}$，那么以 $r$ 结尾的 $len\ge c$ 的子串都不能被 $D$ 整除，那么只能转移 $dp_{r,0}$，否则正常转移即可。

附上代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
#define PII pair<ll,ll>
using namespace std;
const ll MAXN = 5e5 + 10;
const ll mod = 1e9 + 7;
const ll Lim = 20 + 5;
ll n,D,d1,d2;
ll a[MAXN];
ll ipw[MAXN];
ll f[MAXN][2],rm[MAXN],pre[MAXN];
char s[MAXN];
map<ll,ll>sum[2];
void exgcd(ll a,ll b,ll &x,ll &y){
	if(!b){
		x=1,y=0;
		return ;
	}
	exgcd(b,a%b,y,x);
	y-=x*(a/b);
}
ll get_inv(ll x,ll mod){
	ll inv,tmp;
	exgcd(x,mod,inv,tmp);
	return (inv%mod+mod)%mod;
} 
signed main(){
	int T,idx=0;
	scanf("%d",&T);
	while(T--){
		scanf("%s",s+1),n=strlen(s+1);
		FL(i,1,n) a[i]=s[i]-'0';
		scanf("%lld",&D),d1=1,d2=D;
		while(!(d2%2)) d1*=2,d2/=2;
		while(!(d2%5)) d1*=5,d2/=5;
		ll inv10=get_inv(10,d2);
		ipw[0]=1;
		FL(i,1,n) ipw[i]=ipw[i-1]*inv10%d2;
		FL(i,1,n) rm[i]=(rm[i-1]*10+a[i])%d2;
		memset(f,0,sizeof(f));
		sum[0].clear(),sum[1].clear(); 
		f[0][1]=1,pre[0]=1;
		FL(i,1,n){
			ll rem=0,pw=1;
			FR(j,i-1,max(0ll,i-Lim)){
				rem=(rem+a[j+1]*pw)%D,pw=pw*10%D;
				if(rem) f[i][0]=(f[i][0]+f[j][1])%mod;
				else f[i][1]=((f[i][1]+f[j][1])%mod+f[j][0])%mod;
			}
			if(i-Lim>0){
				ll tmp=rm[i-Lim-1]*ipw[i-Lim-1]%d2;
				sum[1][tmp]=((sum[1][tmp]+f[i-Lim-1][0])%mod+f[i-Lim-1][1])%mod;
				sum[0][tmp]=(sum[0][tmp]+f[i-Lim-1][1])%mod;
	            tmp=rm[i]*ipw[i]%d2;
	            if(!(rem%d1)){
	            	f[i][0]=((f[i][0]+pre[i-Lim-1])%mod-sum[0][tmp]+mod)%mod;
	            	f[i][1]=(f[i][1]+sum[1][tmp])%mod;
	            }
				else f[i][0]=(f[i][0]+pre[i-Lim-1])%mod;
	        }
	        pre[i]=(pre[i-1]+f[i][1])%mod; 
		}
		printf("Case #%d: %lld\n",++idx,(f[n][0]+f[n][1])%mod); 	
	}
}
```
