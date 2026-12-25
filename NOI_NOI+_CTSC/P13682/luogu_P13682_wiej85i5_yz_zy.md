## [P13682 污水博弈](https://www.luogu.com.cn/problem/P13682)

### 题意

$n$ 个点，$n-1$ 个阀门，每个阀门链接了 $i$ 和 $i+1$，每个点有一个水高 $a_i$。

一次操作打开一个阀门，如果操作 $m$ 次，则形成 $n-m$ 个联通块，每个联通块的最终水高是这段的水高平均值。

对每个联通块以等概率随机地挑出一个联通块的水高，操作阀门的数量和哪一个阀门的方式也是等概率随机的。

求挑出的期望水高。

### 解

组合计数题。

做这种组合计数就要先找对什么计数，既然我们最后是挑出来了一个联通块，那么我们就不如对区间计数，并钦定这个区间就是最后取出来的联通块。

首先我们知道的是总方案数为 $2^{n-1}$，很好理解。

然后如果我们得到了一个取出的区间，我们只需要计数挑出这个区间时的期望水高。

那么我们就可以枚举一共有多少个联通块，然后就知道它在这种情况下的贡献了。

又已知，打开一个阀门，就可以少一个联通块，所以我们枚举开了几次阀门。

这样我们再知道左边开了几次，右边开了几次就有方案数了，就可以计数了。

能分成四种情况：

1. $l=1,r=n$，此时的贡献为 $1$。
2. $l=1,r\neq n$，此时的贡献为 $\sum_{i=0}^{n-r-1}\frac{1}{i+2}{n-r-1\choose i}$。
3. $l\neq 1,r=n$，此时的贡献为 $\sum_{i=0}^{l-1-1}\frac{1}{i+2}{l-1-1\choose i}$。
4. $l\neq 1,r\neq n$，此时的贡献需要知道每一边割了几刀了：
  
$$\sum_{i=0}^{n-r-1+l-1-1} \frac{1}{i+3}\sum_{j=0}^{i} {n-r-1\choose j}{l-1-1\choose i-j}$$

4情况时，是一个典型的范德蒙德卷积，直接化简一下。

$$\sum_{i=0}^{n-r+l-3}\frac{1}{i+3}{n-r+l-3\choose i}$$

然后每种情况的贡献再乘上当前区间的平均数就可以了，这样就得到了一个 $O(n^3)$ 的做法。

然后考虑优化。

很明显目前的瓶颈在于 $l\neq 1,r\neq n$ 时的情况，我们注意这个总贡献式子，观察一下，发现就是：

$$\frac{s_r-s_{l-1}}{r-l+1}\sum_{i=0}^{n-(r-l+1)-2}\frac{1}{i+3} {n-(r-l+1)-2\choose i}$$

我们可以枚举长度 $len$，然后统计所有长度为 $len$ 的区间的 $s_r-s_{l-1}$ 的和，这个特别好处理，只需要对 $s_i$ 再做一遍前缀和即可。

那么情况4就变成了：

$$\frac{val_{len}}{len}\sum_{i=0}^{n-len-2}\frac{1}{i+3}{n-len-2\choose i}$$

现在就不需要枚举区间了，复杂度为 $O(n^2)$。

现在的瓶颈变成了每一次贡献的统计，换句话说也就是求 $\sum_{i=0}^{m}\frac{1}{i+k}{m\choose i}$ 的复杂度无法接受，考虑优化他。

我们设 $f(m,k)=\sum_{i=0}^{m}\frac{1}{i+k}{m\choose i}$。

那么情况2就是 $f(n-r-1,2)$，情况3就是 $f(l-1-1,2)$，情况4就是 $f(n-len-2,3)$。

在这个题目中 $k$ 只能取到 $2$ 和 $3$，那么怎么快速求这个呢？

对于这种组合函数，我们可以；利用帕斯卡公式拆成两部分，就可以递推了。

$$\begin{aligned}
f(m,k)
&=\sum_{i=0}^{m}\frac{1}{i+k}{m\choose i}\\
&=\sum_{i=0}^{m}\frac{1}{i+k}{m-1\choose i-1}+\sum_{i=0}^m \frac{1}{i+k} {m-1\choose i}\\
&=\sum_{i=0}^{m-1}\frac{1}{i+k+1}{m-1\choose i}+\sum_{i=0}^{m-1}\frac{1}{i+k}{m-1\choose i}\\
&=f(m-1,k+1)+f(m-1,k)
\end{aligned}$$

此时我们就优美的转换成了一个递推的形式，然后怎么处理呢，我们可以进行移项。

$$f(i,j)=f(i-1,j+1)+f(i-1,j)$$

$$f(i-1,j+1)=f(i,j)-f(i-1,j)$$

$$f(i,j)=f(i+1,j-1)-f(i,j-1)$$

那么这样我们就只需要先正序枚举 $j$，再倒序枚举 $i$ 就可以将递推推出来了。

但是递推也需要边界条件啊，我们可以去观察 $f(m,1)$。

$$\begin{aligned}
f(m,1)
&=\sum_{i=0}^m \frac{1}{i+1}{m\choose i}\\
&=\sum_{i=0}^{m}\frac{1}{i+1} \times \ \frac{m!}{i!(m-i)!}\\
&=\sum_{i=0}^{m}\frac{m!}{(i+1)!(m-i)!}\\
&=\frac{1}{m+1}\sum_{i=0}^{m}\frac{(m+1)!}{(i+1)!(m-i)!}\\
&=\frac{1}{m+1}\sum_{i=0}^m{m+1\choose i+1}\\
&=\frac{1}{m+1}\sum_{i=1}^{m+1}{m+1\choose i}\\
&=\frac{1}{m+1}\left(2^{m+1}-1\right)\\
\end{aligned}$$

这太舒服了，$f(m,1)$ 可以很快地求解出来，然后 $f(m,2),f(m,3)$ 就可以迅速递推了。

然后再把其带入公式中，最后别忘了乘上 $2^{n-1}$ 的逆元。

最后复杂度 $O(n)$，要带个 $3$ 的常数。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 998244353
using namespace std;
int ksm(int a,int b){
	int now=1;
	for(;b;b>>=1,a=a*a%mod){
		if(b&1) now=now*a%mod;
	}
	return now;
}
const int N=1e6+5;
int fac[N],inv[N],invf[N];
int n,a[N],s[N],val[N],ss[N],f[N][4],pw[N];
int C(int A,int B){return fac[A]*invf[B]%mod*invf[A-B]%mod;}
int ff(int m,int k){
	int now=0;
	for(int i=0;i<=m;i++){
		now=(now+inv[i+k]*C(m,i)%mod)%mod;
	}
	return now;
}
signed main(){
	cin.tie(0);cout.tie(0);
	ios::sync_with_stdio(false);
	fac[0]=1;for(int i=1;i<N;i++) fac[i]=fac[i-1]*i%mod;
	invf[N-1]=ksm(fac[N-1],mod-2);for(int i=N-1;i>=1;i--) invf[i-1]=invf[i]*i%mod;
	for(int i=1;i<N;i++) inv[i]=fac[i-1]*invf[i]%mod;
	pw[0]=1;for(int i=1;i<N;i++) pw[i]=pw[i-1]*2%mod;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],s[i]=(s[i-1]+a[i])%mod;
	for(int i=0;i<=n+1;i++) f[i][1]=inv[i+1]*(pw[i+1]-1)%mod;
	for(int j=2;j<=3;j++){
		f[n][j]=ff(n,j);
		for(int i=n-1;i>=0;i--)
			f[i][j]=(f[i+1][j-1]-f[i][j-1]+mod)%mod;
	}
	int ans=0;
	ans=(ans+(s[n]-s[0]+mod)*inv[n]*1%mod)%mod;
	for(int r=1;r<n;r++){
		int w=(s[r]-s[0]+mod)*inv[r-1+1]%mod;
		ans=(ans+w*f[n-r-1][2]%mod)%mod;
	}
	for(int l=2;l<=n;l++){
		int w=(s[n]-s[l-1]+mod)*inv[n-l+1]%mod;
		ans=(ans+w*f[l-1-1][2]%mod)%mod;
	}
	for(int i=1;i<=n;i++) ss[i]=(ss[i-1]+s[i])%mod;
	for(int len=1;len<n;len++){
		int sr=(ss[n-1]-ss[len+1-1]+mod)%mod;
		int sl=(ss[n-len-1]-ss[2-1-1]+mod)%mod;
		val[len]=(sr-sl+mod)%mod;
	}
	for(int len=1;len<n;len++){
		int w=val[len];
		ans=(ans+w*f[n-len-2][3]%mod*inv[len]%mod)%mod;
	}
	int pww=ksm(ksm(2,n-1),mod-2);
	cout<<ans*pww%mod;
	return 0;
}
```
