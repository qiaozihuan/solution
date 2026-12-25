# Solution

你进行的第一次询问，显然每个位置是多少并不重要，因为你对这个序列一无所知。所以，最优策略可以钦定第一次全问 $1$。

对于第二次询问（如果还有未确定的位置），显然未确定的位置问所有数效果也是一样的，所以最优策略可以钦定第二次全问 $2$。

以此类推，我们得到询问次数其实就是 $\max_{i} a_i$。

对它求和，得到期望为：

$$
k - \sum_{i=1}^{k-1} (\frac{i}{k})^n
$$

对 $\sum_{i=1}^{lim} i^n$ 这种结构进行插值即可。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MOD=1e9+7,MAXN=1e6+10;
int n,k,pre[MAXN],inv[MAXN],mul=1;
int qpow(int base,int p) {int ans=1;while(p) {if(p&1) ans=ans*base%MOD;base=base*base%MOD,p>>=1;}return ans;}
int solve(int k) {
	if(k<=n+2) return pre[k];
	int ans=0;
	ffor(i,1,n+2) {
		int fz=pre[i]*mul%MOD*qpow(k-i,MOD-2)%MOD;
		int fm=inv[i-1]*inv[n+2-i]%MOD;
		if((n+2-i)%2) fm=-fm;
		ans=(ans+fz*fm)%MOD;
	}
	return ans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k;ffor(i,1,n+2) pre[i]=(pre[i-1]+qpow(i,n))%MOD;
	inv[0]=1; ffor(i,1,n+2) inv[i]=inv[i-1]*qpow(i,MOD-2)%MOD;
	ffor(i,1,n+2) mul=mul*(k-i-1)%MOD;
	int ans=k,inv=qpow(k,MOD-2);
	ans=(ans-solve(k-1)*qpow(inv,n))%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
