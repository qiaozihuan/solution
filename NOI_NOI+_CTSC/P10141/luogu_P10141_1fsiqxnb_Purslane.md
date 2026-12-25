# Solution

这题简单。

首先观察到如果 $[l,r]$ 这段区间的细胞能合并成一个细胞，那么这个细胞的大小是固定的。进一步发现，这个细胞合并的最后一步由 $[l,pos]$ 到 $[pos+1,r]$ 这两段完成的。容易发现，最后一步这个 $pos$ 是在 $[l,r)$ 中等概率选取的。（证明的话对区间长度使用数学归纳法易得）

所以你可以看做这样一个过程：现在有个活生生的大细胞，大小为 $\sum_{i=l}^r a_i$，代表区间为 $[l,r]$。最开始 $l=1$，$r=n$。每次等概率选择一个 $pos \in [l,r)$，把区间分裂为 $[l,pos]$ 和 $[pos+1,r]$，并且选择其中更为优秀者。最后观察每个长度为 $1$ 的细胞。

很容易设 $dp_{l,r}$ 为分裂出 $[l,r]$ 的概率（准确来说是分裂途中经过这个点的概率）。枚举这个区间往左拓展多少或者往右拓展多少，用前缀和优化即可。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5000+10,MOD=1e9+7;
int n,a[MAXN],dp[MAXN][MAXN],pre[MAXN][MAXN],suf[MAXN][MAXN],inv[MAXN];
ll qpow(ll bs,int p) {
	ll res=1;
	while(p) {
		if(p&1) res=res*bs%MOD;
		bs=bs*bs%MOD,p>>=1;
	}
	return res;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; ffor(i,1,n) cin>>a[i],a[i]+=a[i-1],inv[i]=qpow(i,MOD-2);
	dp[1][n]=1,suf[1][n]=pre[n][1]=inv[n-1];
	roff(len,n-1,1) for(int l=1,r=len;r<=n;l++,r++) {
		//向右扩展到 pos，有 a_pos-a_r < a_r - a_{l-1} => a_pos <= 2 a_r - a_{l-1} - 1
		int pos=upper_bound(a,a+n+1,a[r]+a[r]-a[l-1]-1)-a-1;
		dp[l][r]=(dp[l][r]+suf[l][r+1]-suf[l][pos+1])%MOD;
		//向左扩展到 pos，有 a_r-a_{l-1} >= a_{l-1}-a{pos-1} => a_{pos-1}>=2a_{l-1}-a_r
		pos=lower_bound(a,a+n+1,a[l-1]+a[l-1]-a[r])-a+1;
		dp[l][r]=((dp[l][r]+pre[r][l-1])%MOD-pre[r][pos-1])%MOD;
		
		int v=1ll*dp[l][r]*inv[len-1]%MOD;
		suf[l][r]=(suf[l][r+1]+v)%MOD,pre[r][l]=(pre[r][l-1]+v)%MOD;
	}
	ffor(i,1,n) cout<<(dp[i][i]%MOD+MOD)%MOD<<'\n';
	return 0;
}
```
