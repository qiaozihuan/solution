# Solution

本题又是二合一题。注意到项链有一个特殊装饰品——一个 $\large \heartsuit$，所以项链是不可能旋转的。

首先求出所有的戒指的数量。这就是 [Polya](https://www.luogu.com.cn/problem/P4980) 计数的板子，设答案为 $c$。

只需要求出：用 $c$ 种染色染一个长度为 $n$ 的环，要求任意相邻两种颜色互不相同，**不能旋转**，有多少种情况。

设答案为 $S_n$。首先钦定最上面那个点为起点，然后不断顺时针染，不能出现相同的颜色，方案数为 $c \times (c-1)^{n-1}$。不过这包含了 $S_n+S_{n-1}$，分别表示第一个和最后一个的颜色相同 / 不相同。

递推数列 $S_n = c \times (c-1)^{n-1} - S_{n-1}$。得到 $(-1)^n S_n = - c \times (1-c)^{n-1}+(-1)^{n-1} S_{n-1}$。初始项为 $S_2 = c(c-1)$，有

$$(-1)^n S_n = -c [(1-c)+(1-c)^2+\dots+(1-c)^{n-1}]= -c \times \dfrac{(1-c)^n-(1-c)}{-c} = (1-c)^n-(1-c)$$

带回去得到 $S_n=(c-1)^n + (-1)^n (c-1)$。

~~第二部分是一个高考问题，完全不需要特征根解决。~~

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
__int128 _1=1;
int n,m,r;
int qpow(int base,int p,int mod) {
	int ans=1;
	while(p) {
		if(p&1) ans=_1*ans*base%mod;
		base=_1*base*base%mod,p>>=1;
	}
	return ans;
}
int phi(int x) {
	int ans=x,tmp=x;
	ffor(i,2,tmp/i) if(tmp%i==0) {
		ans=ans/i*(i-1);
		while(tmp%i==0) tmp/=i;
	}
	if(tmp>1) ans=ans/tmp*(tmp-1);
	return ans;
}
int c,ans=0,mmod=3214567;
int solve(int len) {
	int cnt=phi(m/len);
	return _1*cnt*qpow(r,len,mmod*mmod)%(mmod*mmod);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>r;
	ffor(i,1,m/i) if(m%i==0) {
		ans=(ans+solve(i))%(mmod*mmod);
		if(m/i!=i) ans=(ans+solve(m/i))%(mmod*mmod);
	}
	if(m%mmod==0) ans/=mmod,m/=mmod;	
	else ans%=mmod;
	ans=ans*qpow(m,mmod-2,mmod)%mmod;
	int fin=qpow(ans-1,n,mmod);
	if(n%2==0) fin+=ans-1;
	else fin-=(ans-1);
	cout<<(fin%mmod+mmod)%mmod;
	return 0;
}
```
