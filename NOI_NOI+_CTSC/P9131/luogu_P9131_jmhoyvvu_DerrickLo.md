考虑将 `E` 视为 $0$，`H` 视为 $1$，那么每个问题可以用一个二进制数表示，对于前后两个问题，假设它们对应的二进制数为 $S$ 和 $T$，那么就需要满足 $S$ 的所有二进制位上的数都 $\le$ $T$ 的所有二进制位上的数，也就是 $S\subset T$，那么考虑记 $cnt_i$ 表示二进制数为 $i$ 的问题有多少个，再记 $f_i$ 表示以二进制串 $i$ 结尾的问题序列有多少个，转移就枚举 $j$ 表示上一个二进制串是什么，然后乘上选若干个 $i$ 排列的方案，也就是 $\displaystyle\sum_{i=1}^{cnt_i}\dbinom{cnt_i}{i}i!$，这样就能做到 $\mathcal O(3^m)$。

优化就是考虑枚举 $i$ 表示现在处理所有 $\operatorname{popcount}(S)=i$ 对 $\operatorname{popcount}(T)>i$ 的贡献，这里可以使用高维前缀和，然后在这之前先将 $f_S$ 乘上对应的系数即可。时间复杂度 $\mathcal O(2^mm^2)$。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
int n,m,a[100005],f[1200005],g[1200005],cnt[1200005],fac[100005],inv[100005],p[1200005],q[1200005],ans;
char c;
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m,fac[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	inv[n]=ksm(fac[n],mod-2);
	for(int i=n-1;~i;i--)inv[i]=inv[i+1]*(i+1)%mod;
	for(int i=1;i<=m;i++)for(int j=1;j<=n;j++)cin>>c,a[j]^=(c=='H'?1:0)*(1<<i-1);
	for(int i=1;i<=n;i++)cnt[a[i]]++;
	for(int i=0;i<(1<<m);i++)p[i]=__builtin_popcount(i),f[i]=1;
	for(int i=0;i<(1<<m);i++)for(int j=1;j<=cnt[i];j++)q[i]=(q[i]+fac[cnt[i]]*inv[cnt[i]-j])%mod;
	for(int i=0;i<=m;i++){
		for(int j=0;j<(1<<m);j++)g[j]=0;
		for(int j=0;j<(1<<m);j++)if(p[j]==i)f[j]=f[j]*q[j]%mod,g[j]=f[j],ans=(ans+f[j])%mod;
		for(int j=0;j<m;j++)for(int k=0;k<(1<<m);k++)if(k&(1<<j))g[k]=(g[k]+g[k^(1<<j)])%mod;
		for(int j=0;j<(1<<m);j++)if(p[j]>i)f[j]=(f[j]+g[j])%mod;
	}
	cout<<ans;
}
```
