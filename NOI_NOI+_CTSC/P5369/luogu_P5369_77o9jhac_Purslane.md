# Solution

怎么是一道唐题。

假设某个数列 $\{a\}$ 的最大前缀和在 $u$ 处取到（如果有多处，取 $u$ 最大的那一个），那么只需要满足如下的限制：

- $\forall u < v \le n$，$\sum_{i=u+1}^v a_i < 0$。这样保证 $u$ 之后没有最大值点。

- $\forall 1 < v \le u$，$\sum_{i=v}^u a_i \ge 0$。这是保证 $u$ 之前没有严格大于他的最大值点。

考虑用 $O(2^n)$ 复杂度枚举最大前缀和里面排了哪些数，计算要满足以上两种条件的总情况数是多少。

其实可以化归成两个问题：给你集合 $S$，求有多少种它的排列，使得：

- 这个排列所有非空前缀和都是负的。

- 这个排列所有非空前缀和以及不是自身的前缀和都是非负的。（你可以认为是真前缀和）。

这两个问题都可以利用状压 DP 枚举最后一个数解决。

复杂度 $O(n \times 2^n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=21,MOD=998244353;
int n,a[MAXN],sum[1<<MAXN],dp1[1<<MAXN],dp2[1<<MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; ffor(i,1,n) cin>>a[i];
	ffor(i,1,(1<<n)-1) ffor(j,1,n) if(i&(1<<j-1)) sum[i]+=a[j];
	dp1[0]=dp2[0]=1;
	ffor(i,1,(1<<n)-1) ffor(j,1,n) if((i&(1<<j-1))&&sum[i-(1<<j-1)]>=0) dp1[i]=(dp1[i]+dp1[i-(1<<j-1)])%MOD;
	ffor(i,1,(1<<n)-1) if(sum[i]<0) ffor(j,1,n) if(i&(1<<j-1)) dp2[i]=(dp2[i]+dp2[i-(1<<j-1)])%MOD;
	int ans=0;
	ffor(i,1,(1<<n)-1) ans=(ans+dp1[i]*dp2[(1<<n)-1-i]%MOD*(sum[i]%MOD)%MOD)%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
