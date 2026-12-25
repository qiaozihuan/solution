[题目传送门](https://www.luogu.com.cn/problem/P14686)
## 思路
很好的容斥练手题啊！

先简化题目：
> 有长度为 $n$ 的序列，初始全为 $0$。\
> 你会进行 $k$ 轮游戏，每轮游戏随机给出 $1 \le x < y \le n$，你会将 $a_x, a_y$ 的较小值 $+1$，相同时会加给 $a_x$。\
> 问可能得到的 $a$ 里，满足 $\max a_i \leq m$ 的序列数量。\
> 答案对 $998244353$ 取模。\
> $n, m, k \leq 10^6$，$3$ 秒。
> 
哎，这个东西好难算啊。正难则反。考虑用总数减去不合法序列的个数。那么由题意不妨设总数就为 $dp(n,k,m)$，表示满足 $\displaystyle\max_{1\le i \le n}a_i\le m,\displaystyle\sum_{i=1}^na_i=k$ 的方案数。

如果要合法，不妨设 $x$ 为最大值，$y$ 为次大值则必须：$x=y \text{ or } (x=y+1 ,\exists a_i=x,a_j=y,i<j)$。

反之就是不合法的。先看看 $dp(n,k,m)$ 要怎么算。考虑容斥枚举最大值超过 $m$ 的方案数，插板法，得到 $dp(n,k,m)=\displaystyle\sum_{i=0}^n(-1)^i {n \choose i}{k-i(m+1)+n-1 \choose n-1}$。

一种容易计算不合法方案数的思路是，把当前的不合法方案的最大值减一，即为 $m-1$，则总和也减一，即 $k-1$，那么方案数不变，转变成了和为 $k-1$，最大值 $m-1$ 的总方案数，显然就是 $dp(n,k-1,m-1)$。

所以答案就是 $dp(n,k,m)-dp(n,k-1,m-1)$。预处理组合数是 $O(n)$ 的。
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4e6+5,mod=998244353;
int n,m,k,jc[N],inv[N];
int qpow(int a,int b){
	int ans=1;
	while(b){
		if(b&1) ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
void init(){
	jc[0]=1;
	for(int i=1;i<=N-5;i++) jc[i]=jc[i-1]*i%mod;
	inv[N-5]=qpow(jc[N-5],mod-2);
	for(int i=N-6;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
}
int C(int n,int m){
	if(n<0||m<0||n<m) return 0;
	return jc[n]*inv[m]%mod*inv[n-m]%mod;
}
int dp(int n,int k,int m){
	int ans=0,f=1;
	for(int i=0;i<=min(n,k/(m+1));i++){
		ans=(ans+f*C(n,i)%mod*C(k-i*(m+1)+n-1,n-1)%mod+mod)%mod;
		f*=-1;
	}
	return ans;
}
signed main(){
    scanf("%lld%lld%lld",&n,&k,&m);
    init();
    printf("%lld",(dp(n,k,m)-dp(n,k-1,m-1)+mod)%mod);
	return 0;
}
```
::::
撒花！
