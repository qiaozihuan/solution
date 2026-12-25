## [P10141 [USACO24JAN] Merging Cells P]([P10141 [USACO24JAN\] Merging Cells P - 洛谷 (luogu.com.cn)](https://www.luogu.com.cn/problem/P10141))

正难则反，考虑倒着考虑。

记 $sum_i$ 表示 $\sum_{j=1}^ia_i$。

设 $f_{l,r}$ 表示对于最后的细胞，其编号在 $l,r$ 的概率。

考虑对于一段区间的细胞，枚举 $1$ 个断点 $k$ ，表示上一步是从这里合并的。

不难发现，$f_{l,k}$ 能被 $f_{l,r}$ 转移到当且仅当 $sum_k -sum_l-1 > sum_r-sum_k$，$f_{k,r}$ 能被 $f_l,r$ 转移到当且仅当 $sum_r-sum_{k-1} \ge sum_{k-1} -sum_{l-1}$。

考虑改写一下这个式子，则有
$$
f_{l,r}=\sum_{k=r+1}^n \frac{f_{l,k}}{k-l}[sum_r-sum_{l-1} > sum_k-sum_r] + \sum_{k=1}^{l-1}\frac{f_{k,r}}{r-k}[sum_{l-1}-sum_k>sum_r-sum{l-1}]
$$
直接暴力做复杂度是 $O(n^3)$ 的，考虑优化。

不难发现，前后两种贡献方式的 $k$ 均为一段连续的区间，所以维护一个前缀和和一个后缀和即可。

时间复杂度为 $O(n^2)$。

### code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define R register
using namespace std;
const int N=5005,mod=1e9+7;
inline ll qmul(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=(a*a)%mod;b>>=1;
	}
	return ans;
}
int n,a[N],f[N][N],suf[N][N],pre[N][N],inv[N];
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n;for(R int i=1;i<=n;++i)cin>>a[i],a[i]+=a[i-1];
	for(R int i=1;i<=n;++i)inv[i]=qmul(i,mod-2);
	f[1][n]=1;suf[1][n]=pre[n][1]=inv[n-1];
	for(R int len=n-1;len>=1;--len){
		for(R int l=1,r=len;r<=n;++l,++r){
			int pos=upper_bound(a,a+n+1,2*a[r]-a[l-1]-1)-a-1;
			f[l][r]=(1ll*f[l][r]+suf[l][r+1]-suf[l][pos+1]+mod)%mod;
			pos=lower_bound(a,a+n+1,2*a[l-1]-a[r])-a+1;
			f[l][r]=(1ll*f[l][r]+pre[r][l-1]-pre[r][pos-1]+mod)%mod;
			int tmp=1ll*f[l][r]*inv[r-l]%mod;
			suf[l][r]=(suf[l][r+1]+tmp)%mod,pre[r][l]=(pre[r][l-1]+tmp)%mod;
		}
	}
	for(R int i=1;i<=n;++i)cout<<f[i][i]<<'\n';
	return 0;
}
```
