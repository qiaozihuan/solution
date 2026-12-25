感觉这个题虽然简单，但是还是很容易想半天想不出来的。

----

转换一下问题，$A_{i,j}$ 为 $1$ 视为 $i$ 向 $n+j$ 连了一条边，形成一个 $n+m$ 个点的图。

然后这是一个二部图，只会有偶环，没有重边，且每个点的度数为 $1$ 或 $2$。

由经典结论，结合二部图的性质，度数为 $1$ 或 $2$ 的简单图一定由以下四种结构组成：

+ 一个偶环；
+ 一个长度为偶数的链；
+ 一个长度为奇数的链，且编号 $\le n$ 的点多一个；
+ 一个长度为奇数的链，且编号 $> n$ 的点多一个。

对于前两种和后两种分开计数，然后卷起来即可。

具体地，令 $f_i$ 表示有 $i$ 个左部点（编号 $\le n$），$i$ 个右部点（编号 $>n$），由前两种结构组成的图的方案数。容易 dp 预处理出 $f$。

然后枚举 $i$，再枚举第三种结构 $s$，可以推算出第四种结构的数量 $t$。这个系数是容易计算的。

```cpp
ll f[3005], dp[3005][3005], pw[3005]; ll n, m;

void procedure(){
	n=read(), m=read();
	pw[0]=1, pw[1]=iv2;
	for(ll i=2;i<=3000;i++) pw[i]=pw[i-1]*pw[1]%mod;
	f[0]=1;
	for(ll i=1;i<=min(n,m);i++){
		for(ll j=1;j<=i;j++){
			ll coef = perm(i-1,j-1)*perm(i,j)%mod;
			if(j>1) coef=coef*iv2%mod;
			else coef=0;
			(f[i] += f[i-j] * coef) %= mod;

			coef = perm(i-1,j-1)*perm(i,j)%mod*j%mod;
			(f[i] += f[i-j] * coef) %= mod;
		}
	}
	ll ans=0;
	for(ll i=0;i<=min(n,m);i++){
		ll coef = f[i]*binom(n,i)%mod*binom(m,i)%mod;
		ll p=n-i, q=m-i;

		for(ll s=0;s<=p;s++){
			// s-t = p-q
			ll t=s-p+q;
			if(t>q || t<0) continue;
			ll r=p-s, ok;

			if(!r && !s && !t) ok = 1;
			else ok = binom(p,s)*binom(q,t)%mod*binom(r-1,s+t-1)%mod*fac[r]%mod*fac[r]%mod*pw[s+t]%mod;
			ans=(ans+ok*coef)%mod;
		}
	}
	printf("%lld\n", ans);
}
```
