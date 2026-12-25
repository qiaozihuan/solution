# Solution

问题转化为：有多少个长度为 $2n$ 的序列，满足 $a_{2i-1} \neq a_{2i}$ 且，$i \neq a_{2i-1}$、$i \neq a_{2i}$。

考虑容斥。假设钦定了 $a$ 个 $i$ 满足 $a_{2i-1}=a_{2i}$，$b$ 个 $i$ 满足 $a_{2i} = i$ 或 $a_{2i+1} = i$，有 $c$ 个同时满足。假设一共有 $d$ 个不合法的 $i$，则一个图合法显然是 $[d=0]$，将其用容斥拆开，所以我们钦定了 $(a,b,c)$ 就要乘上 $(-1)^{a+b-c}$ 的系数。


这样剩下有 $a-c$ 个 $i$ 满足 $a_{2i-1} = a_{2i}$，以及 $b-c$ 个 $i$ 满足恰好有一个 $x \in \{2i-1,2i\}$ 满足 $a_x = i$。

所以你需要预处理：$dp_{n,m}$ 为，长度为 $n$ 的排列，对于前 $m$ 个数限制 $p_i \neq i$ 的方案数。以及 $f_{n,m}$ 表示，从 $n$ 个数里面选 $m$ 个使得 $p_i \neq i$ 的方案数。这两者都可以使用类似错排的手段处理——以 $f_{n,m}$ 为例，假设 $m>1$，则

$$
f_{n,m} = (n-m)f_{n-1,m-1} + (m-1)(f_{n-2,m-2} + f_{n-1,m-1})
$$

后者含义为，假设第一个数拿了 $i$（$2 \le i \le m$），如果第 $i$ 个数拿了 $1$ 就转化为 $f_{n-2,m-2}$；否则，第 $i$ 个数不能拿 $1$ 就相当于第 $i$ 个数原来不能拿 $i$，转化到 $f_{n-1,m-1}$。

$dp_{n,m}$ 也是类似的——当 $m=0$ 时答案是 $n!$；否则，考察 $p_1$ 的值，如果大于 $m$ 就是 $(n-m)dp_{n-1,m-1}$，否则假设是 $j$，考虑 $1$ 的去向——如果是 $j$ 则为 $dp_{n-2,m-2}$，否则为 $dp_{n-1,m-1}$。

你钦定了 $c$ 个位置全是 $i$，那没有别的方法；$a-c$ 个位置相等且不是自己，就是 $f_{n-b,a-c}$（原因是，显然有 $b$ 种数不能放）；$b-c$ 个数恰好有一个 $i$，你先钦定 $2^{b-c}$ 种方向，转化为 $dp_{2(n-a-b+c)+b-c,b-c}$（注意到剩下的 $n-a-b+c$ 种数全都是成对出现的，所以最后还要除序）。

你算出答案之后，除以 $2^n$ 即可。复杂度 $O(n^3)$。

这个做法太鬼扯晦气了吧，有没有更优美的做法。 /kel

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000+10;
int n,MOD,frac[MAXN],dp[MAXN][MAXN],f[MAXN][MAXN],C[MAXN][MAXN],p2[MAXN],i2[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>MOD;
	p2[0]=1; ffor(i,1,n) p2[i]=p2[i-1]*2%MOD;
	i2[0]=1; ffor(i,1,n) i2[i]=i2[i-1]*(MOD+1)/2%MOD;
	frac[0]=1; ffor(i,1,n+n) frac[i]=frac[i-1]*i%MOD;
	ffor(i,0,n) {
		C[i][0]=1;
		ffor(j,1,i) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;	
	}
	ffor(i,0,n) ffor(j,0,i) {
		if(j==0) {f[i][j]=1; continue ;}
		f[i][j]=(i-j)*f[i-1][j-1]%MOD;
		if(j-1) f[i][j]=(f[i][j]+(j-1)*(f[i-2][j-2]+f[i-1][j-1]))%MOD;
	}
	ffor(i,0,n+n) ffor(j,0,i) {
		if(j==0) {dp[i][j]=frac[i];continue ;}
		dp[i][j]=(i-j)*dp[i-1][j-1]%MOD;
		if(j-1) dp[i][j]=(dp[i][j]+(j-1)*(dp[i-2][j-2]+dp[i-1][j-1]))%MOD;
	}
	int ans=0;
	ffor(c,0,n) ffor(a,c,n) ffor(b,c,n+c-a) {
		int mul=C[n][c]*C[n-c][a-c]%MOD*C[n-a][b-c]%MOD;
		if((a+b-c)&1) mul=-mul;
		ans=(ans+mul*p2[b-c]%MOD*f[n-b][a-c]%MOD*dp[2*(n-a-b+c)+b-c][b-c]%MOD*i2[n-a-b+c])%MOD;
	}
	ans=ans*i2[n]%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
