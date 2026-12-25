考虑枚举首尾两个点之间的跨度，设为 $(i,j)$。不妨设第二个点在第一个点的右上方，第一个点移到 $(0,0)$ 位置。

不难发现 $(0,0)$ 到 $(i,j)$ 直线上的点均满足 $\frac{x}{y}=\frac{i}{j}$，即 $x=k\frac{i}{\gcd(i,j)},y=k\frac{j}{\gcd(i,j)}$。符合要求的 $k$ 取值共有 $\gcd(i,j)-1$ 个。

从原矩形中选出一个 $i\times j$ 的子矩阵共有 $(n-i)(m-j)$ 种方案。

即，原问题答案为 $\sum_{i=1}^n\sum_{j=1}^m(\gcd(i,j)-1)(n-i)(m-j)+(m+1)\binom{n}{3}+(n+1)\binom{m}{3}$。

考虑如何快速计算前面一个式子，可以将式子转化为 $\sum_{k=1}^{\min(n,m)}\varphi(k)\sum_{k|i}(n-i)\sum_{k|j}(m-j)$。可以 $O(n\ln n+m\ln m)$ 算出后两个 $\sum$ 在每个 $k$ 上的答案。总复杂度 $O(n\ln n+m\ln m)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
using namespace std;
const int mod=1e9+7;
int phi[100005],isp[100005],prm[100005],cnt;
int f[100005],g[100005];
int C3(int x){
	return x*(x-1)%mod*(x-2)%mod*((mod+1)/6)%mod;
}
signed main(){
	for(int i=2;i<=100000;i++) isp[i]=1;
	phi[1]=1;
	for(int i=2;i<=100000;i++){
		if(isp[i]) phi[i]=i-1,prm[++cnt]=i;
		for(int j=1;prm[j]*i<=100000&&j<=cnt;j++){
			isp[prm[j]*i]=0;
			if(i%prm[j]==0){
				phi[prm[j]*i]=phi[i]*prm[j];
				break;
			}
			phi[prm[j]*i]=phi[i]*phi[prm[j]];
		}
	}
	int n,m; cin>>n>>m; n--,m--;
	int totf=0;
	for(int i=1;i<=n;i++) f[i]=n-i+1,(totf+=f[i])%=mod;
	for(int i=1;i<=n;i++) for(int j=i*2;j<=n;j+=i) (f[i]+=f[j])%=mod;
	int totg=0;
	for(int i=1;i<=m;i++) g[i]=m-i+1,(totg+=g[i])%=mod;
	for(int i=1;i<=m;i++) for(int j=i*2;j<=m;j+=i) (g[i]+=g[j])%=mod;
	int ans=0;
	for(int i=1;i<=min(n,m);i++) (ans+=f[i]*g[i]%mod*phi[i])%=mod;
	cout<<((ans-totf*totg%mod+mod)%mod*2%mod+C3(n+1)*(m+1)+C3(m+1)*(n+1))%mod;
	return 0;
}
```
