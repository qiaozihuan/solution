我草怎么官解是 GF，深深感受到自己的弱小。

下文记 $\sum a_i=m$。

发现 $k=2$ 都很难直接做，所以考虑容斥。

硬点一个字符串的长度为 $k$ 的子串集合 $S$，子串内限制字符都相同，子串可以有交。那么容斥系数就是 $(-1)^{|S|}$。

考虑计数结构，一个比较好的想法是求出每种字符的极长段，然后段和段直接归并。

对于每种字符考虑，极长段分为两种，一种是长度 $\ge k$ 的段，一种是长度为 $1$ 的段，DP 时只 DP 第一种段的形态和长度和，那么第二种段的个数时容易求的，最后把两种段归并一下即可。

设 $f_{i,j}$ 表示目前有 $i$ 个极长段，段长总和为 $j$ 的容斥系数之和。转移枚举当前是否新开一个段，如果新开的话转移来自 $f_{i-1,j-k}$，否则转移来自 $f_{i,j-t}$，$t\in [1,k)$，系数都是 $-1$。因为 $i$ 的上界是 $\frac{m}{k}$，所以这一部分 DP 复杂度是 $O(nm)$ 的。

然后要求出单个字符的极长连续段形态，设 $g_{i,j}$ 表示第 $i$ 种字符，连续段个数为 $j$ 的容斥系数和，转移就枚举有多少个第一类段即可。这一部分的复杂度是 $O(\sum(a_i)^2)$ 即 $O(nm)$ 的。

最后将所有字符串归并到一起，设 $h_{i,j}$ 表示考虑前 $i$ 种字符，连续段个数为 $j$ 的方案数，转移就枚举 $i$ 字符的连续段的长度即可。

复杂度 $O(nm)$，难点在于第一个 DP 的设计，细节可以看代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353,maxn=5000;
int binpow(int a,int b){
	if(!b) return 1;
	int res=binpow(a,b/2);
	if(b&1) return res*res%mod*a%mod;
	else return res*res%mod;
}
int T,n,m,k,ans,a[5005],fac[5005],inv[5005];
int C(int n,int m){
	return fac[n]*inv[m]%mod*inv[n-m]%mod; 
}
int f[5005][5005],g[5005][5005],h[5005][5005];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	fac[0]=inv[0]=1;
	for(int i=1;i<=maxn;i++) fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<=maxn;i++) inv[i]=binpow(fac[i],mod-2);
	for(int i=1;i<=n;i++) cin>>a[i],m+=a[i];
	f[0][0]=1;
	for(int i=1;i<=m/k+1;i++){
		for(int j=1;j<=m;j++){
			for(int t=1;t<k;t++){
				if(j>=t) f[i][j]=(f[i][j]-f[i][j-t]+mod)%mod;
			}
			if(j>=k) f[i][j]=(f[i][j]-f[i-1][j-k]+mod)%mod;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<=m/k+1;j++){
			for(int t=j;t<=a[i];t++){
				g[i][a[i]-(t-j)]=(g[i][a[i]-(t-j)]+f[j][t]*C(a[i]-(t-j),j))%mod;
			}
		}
	}
	h[0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int t=1;t<=a[i] && t<=j;t++){
				h[i][j]=(h[i][j]+h[i-1][j-t]*g[i][t]%mod*C(j,t))%mod;
			}
		}
	}
	for(int i=1;i<=m;i++) ans=(ans+h[n][i])%mod;
	cout<<ans;
}
```
