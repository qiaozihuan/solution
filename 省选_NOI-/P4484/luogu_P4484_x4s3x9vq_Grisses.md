好题。

记 $f_i$ 表示前 $i$ 个数组成的序列的 LIS 长度。

考虑将 $1\sim n$ 依次插入序列，即时维护整个 $f$ 数组，可以发现 $f_i-f_{i-1}\le 1$，因此我们可直接维护 $f$ 数组的差分。

考虑插入一个数会对 $f$ 数组产生什么影响，首先是在这个位置的差分数组插入一个 1，再把后面的第一个 1 变成 0（具体可以自己画一画）。

也就是说，我们可以在 $\sum\limits_{i=1}^ni2^i=O(n2^n)$ 的时间复杂度内求解，但是你发现这玩意要跑 10+s 啊。

发现这个题一共就这么几种输入，直接打表就可以了。

注意开数组的时候因为 $f_1$ 一定等于 1，所以可以只开到 $2^{27}$，然后再滚动一下空间就没有什么压力了。

---

代码：
```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
using namespace std;
const int mod=998244353;
int fpow(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}
int n,dp[2][1<<27];
signed main()
{
	for(int n=4;n<=28;n++){
		dp[1][0]=1;
		for(int i=1;i<n;i++){
			for(int j=0;j<(1<<i);j++)dp[(i+1)&1][j]=0;
			for(int j=0;j<(1<<i-1);j++){
				int tt=j*2+1;
				for(int p=0;p<=i;p++){
					int to=(tt%(1<<p))+(1<<p)+((tt>>p)<<p+1);
					if(to>>(p+1)){
						to^=(1<<(__builtin_ffs(to>>(p+1))+p));
					}
					to>>=1;
					dp[(i+1)&1][to]=(dp[(i+1)&1][to]+dp[i&1][j])%mod;
				}
			}
		}
		int ans=0;
		for(int j=0;j<(1<<n-1);j++)ans=(ans+1ll*(__builtin_popcount(j)+1)*dp[n&1][j]%mod)%mod;
		for(int i=1;i<=n;i++)ans=1ll*ans*fpow(i,mod-2)%mod;
		printf("if(n==%d)printf(\"%%d\",%d);\n",n,ans);
	}
	return 0;
}
```
