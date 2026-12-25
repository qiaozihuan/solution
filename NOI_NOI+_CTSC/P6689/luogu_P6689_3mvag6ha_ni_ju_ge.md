[题目传送门](https://www.luogu.com.cn/problem/P6689)
## 思路
设 $f_{i,j}$ 表示在 $K$ 减去了 $i$ 时有 $j$ 个右括号的概率。

那么 $f_{i,j}$ 可以对 $f_{i,j-1}$（反转一个左括号）和 $f_{i+1,j+1}$（反转一个右括号）产生贡献，概率分别是 $\dfrac{j}{n}$ 和 $\dfrac{n-j}{n}$。并且若最终的序列有 $a$ 个右括号，那么这所有有 $a$ 个右括号的序列会等概率出现。

因此，可以直接枚举最终右括号个数 $a$，接下来要求 $a$ 确定时最长合法括号子序列的总和。考虑将 `(` 视作 $1$，`)` 视作 $-1$，这样就可以通过前缀和 $s$ 得出匹配不到左括号的右括号个数 $-\min s$ 以及匹配不到右括号的左括号个数 $s_n-\min s$。那么由于 $a$ 确定，所以 $s_n$ 已知，可以直接枚举 $\min s$。

问题变为从 $(0,0)$ 开始，每步向右上一格或向右下一格，走到 $(n,n-2a)$ 且不碰到直线 $-\min s-1$ 的方案数，折线法即可。

注意折线法求得的是括号对数，最后要乘上 $2$ 才是答案。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e3+5,mod=998244353;
int n,k,v,ans;
int C[N][N],inv[N],f[N][N];
int qpow(int a,int b) {
	int res=1;
	while(b) {
		if(b&1) res=(res*a)%mod;
		a=(a*a)%mod;
		b>>=1;
	}
	return res;
}
void init() {
	for(int i=0;i<N;i++) C[i][0]=1;
	for(int i=1;i<N;i++) {
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
}
signed main() {
    init();
	cin>>n>>k;
	for(int i=0;i<=n;i++) inv[i]=qpow(C[n][i],mod-2);
	v=qpow(n,mod-2);
	f[0][0]=1;
	for(int i=0;i<k;i++) {
		for(int j=n;j>=0;j--) {
			if(j!=0) f[i][j-1]=(f[i][j-1]+f[i][j]*v%mod*j)%mod;
			if(j!=n) f[i+1][j+1]=(f[i+1][j+1]+f[i][j]*v%mod*(n-j))%mod;
		}
	}
	for(int i=0;i<=n;i++) {
		for(int j=1-i;j<=min(0ll,n-2*i);j++) {
			ans=(ans+f[k][i]*inv[i]%mod*(C[n][i]-C[n][i+j-1])%mod+mod)%mod;
		}
	}
	cout<<2*ans%mod;
}
```
