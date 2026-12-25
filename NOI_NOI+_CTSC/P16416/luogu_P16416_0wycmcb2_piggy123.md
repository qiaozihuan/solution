简单题，鉴定为 CSP T4。

考察 $t_i$ 数组的形式，不难发现其在任意一个前缀都只会存在至多两个值域连续段，并且这两个连续段中间只会空一个（也就是前面若干个 $c_{p_j}(j\lt i)$ 导致填不上 $c_{p_j}$，所以空的只能是 $c_{p_{i-1}}$）。

考虑对这种段的形式进行 DP，每次向后插入一个段 $[l,r]$，这个段先填了 $[l+1,r]$（这里要求这一段的 $c$ 必定是 $l$，否则就把他填上了），最后填了 $l$（这要求最后这个数的 $c$ 不能是 $l$）。填每一段的贡献可以 $n^2$ 预处理。

要求不能是 $l$ 的限制不太好做，所以我们把它容斥掉，钦定若干段最后填的也是 $l$。设 $dp_{i,j}$ 表示当前填满了 $1\sim i$，有 $j$ 个等待确定的数（也就是当前剩下若干没被容斥掉段的段末），每次转移枚举新的 $[l,r]$ 暴力往后转移即可。因为最多枚举 $cnt_{i+1}+1$ 次（$cnt_i$ 是 $i$ 在 $c$ 中出现次数，因为要求除了最后一个出现的数全是 $i+1$），复杂度 $n^2$。

注意最后一段可能不会回来把 $l$ 填掉，所以需要枚举最后一个填满的前缀到了哪里。想清楚了代码非常好写，我写完一遍就过样例了。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

ll c[5005],a[5005],b[5005],cnt[5005],fac[5005];
ll dp[5005][5005],C[5005][5005],co[5005][5005];
const ll mod=998244353;

int main() {
	ll n;
	cin >> n;
	fac[0]=1;
	C[0][0]=1;
	for (ll i=1; i<=n; i++) {
		fac[i]=fac[i-1]*i%mod;
		C[i][0]=1;
		for (ll j=1; j<=i; j++)(C[i][j]=C[i-1][j]+C[i-1][j-1])%=mod;
		cin >> c[i];
		cnt[min(n+1,c[i])]++;
	}
	for (ll i=1; i<=n; i++) {
		cin >> a[i];
	}
	for (ll i=1; i<=n; i++) {
		cin >> b[i];
	}
	for (ll i=1;i<=n;i++){
		co[i][i]=(a[i]*i+b[i])%mod;
		ll pd=1;
		for (ll j=i+1;j<=n;j++){
			pd*=(a[j-1]*j+b[j-1])%mod,pd%=mod;
			co[i][j]=(a[j]*i+b[j])%mod*pd%mod;
		}
	}
	dp[0][0]=1;
	for (ll i=0; i<n; i++) {
		for (ll j=0; j<=i; j++) {
			for (ll k=i+1; k<=min(n,i+cnt[i+1]+1); k++) {
				(dp[k][j]+=(mod-1)*dp[i][j]%mod*C[cnt[i+1]][k-i]%mod*fac[k-i]%mod*co[i+1][k]%mod)%=mod;
				(dp[k][j+1]+=dp[i][j]*C[cnt[i+1]][k-i-1]%mod*fac[k-i-1]%mod*co[i+1][k]%mod)%=mod;
			}
		}
	}
	ll ans=0;
	for (ll i=0; i<=n; i++) {
		ans+=dp[n][i]*fac[i]%mod;
		ans%=mod;
	}
	for (ll i=0; i<n; i++) {
		ll lft=n-i;
		if (cnt[i+1]>=lft) {
			ll co=1;
			for (ll j=i+2,k=i+1;j<=n+1;j++,k++){
				co*=(a[k]*j+b[k])%mod,co%=mod;
			}
			for (ll j=0; j<=i; j++) {
				ans+=dp[i][j]*fac[j]%mod*C[cnt[i+1]][lft]%mod*fac[lft]%mod*co%mod;
				ans%=mod;
			}
		}
	}
	cout<< ans;
	return 0;
}
```
