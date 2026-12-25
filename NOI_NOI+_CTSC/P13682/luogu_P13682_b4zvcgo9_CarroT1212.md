题意即每个挡板随机出现。可以对所有出现方案的答案求和，最后再除以 $2^{n-1}$。设 $s$ 是 $a$ 的前缀和。那么除以 $2^{n-1}$ 之前的答案就是：

$$\sum\limits_{m=0}^n\frac{1}{m}\left(\sum\limits_{0=p_0<p_1<p_2<\cdots<p_m=n}\sum\limits_{i=1}^m\frac{s_{p_i}-s_{p_{i-1}}}{p_i-p_{i-1}}\right)$$

考虑每个连通块 $(l,r]\,(0\le l<r\le n)$ 作为 $(p_{i-1},p_i]$ 出现的贡献 $f(l,r)$。

$$
f(l,r)=\frac{s_r-s_l}{r-l}\cdot\sum\limits_{k=0}^n\frac{\binom{n-(r-l)-2+x}{k}}{k+3-x},\ x=[l=0]\!+\![r=n]\\
g(i,x)=\sum\limits_{k=0}^n\frac{\binom{i+x}{k}}{k+3-x}\\
ans\cdot 2^{n-1}=\sum\limits_{0\le l<r\le n}\frac{s_r-s_l}{r-l}\cdot g(n-(r-l)-2,[l=0]\!+\![r=n])
$$

$f(l,r)$ 的右边那坨式子就是对每个 $k$ 计算，有多少种挡板的出现方案使得在 $(l,r]$ 外的挡板有 $k$ 个，除以连通块数。容易发现其只和 $(l,r]$ 的长度以及 $x$（有多少个端点在边界上）有关，设为 $g(n-(r-l)-2,x)$。

显然 $g(i,x)$ 可以拆成一个卷积式，而模数是 $998244353$，对 $x=0/1$ NTT 即可（$x=2$ 显然不需要）。

考虑对每个 $g(i,x)$ 计算取到它的 $(l,r]$ 的 $\frac{s_r-s_l}{r-l}$ 之和。容易计算。$O(n\log n)$ 通过此题。

不过可能要卡常。首先可以把逆元预处理一下不要每次都算；如果还过不去，注意到 $x=0/1$ 两次卷积的其中一边多项式是一样的，可以少变换一次。

```cpp
（省略组合数和多项式板子）
ll n,a[N],ans,s[N],ss[N];
fps f[2],g;
void mian() {
	scanf("%lld",&n);
	for (ll i=1;i<=n;i++) scanf("%lld",&a[i]),s[i]=(s[i-1]+a[i])%P,ss[i]=(ss[i-1]+s[i])%P;
	g.resize(n+1);
	for (ll i=0;i<=n;i++) g[i]=fnv[i];
	for (ll o=0;o<2;o++) {
		f[o].resize(n+1);
		for (ll i=0;i<=n;i++) f[o][i]=fnv[i]*inv[i+3-o]%P;
		f[o]=f[o]*g;
		for (ll i=0;i<=n;i++) (f[o][i]*=fac[i])%=P;
	}
	for (ll i=1;i<n;i++) {
		ll val0=(ss[n-1]+P-ss[i]+P-ss[n-1-i])%P*inv[i]%P,res0=f[0][n-i-2];
		ll val1=(s[n]+P-s[n-i]+s[i])%P*inv[i]%P,res1=f[1][n-i-1];
		(ans+=val0*res0+val1*res1)%=P;
	}
	(ans+=s[n]*inv[n])%=P;
	cout<<ans*qp(qp(2,n-1))%P;
}
```

点开题解发现 $g(i,x)$ 其实是可以 $O(1)$ 算的，推式子水平还是菜了。

以 $g(i,0)$ 为例，此时有：

$$
\begin{aligned}
g(i,0)&=\sum\limits_{k=0}^i\frac{\binom{i}{k}}{k+3}\\
&=\sum\limits_{k=0}^i \frac{\binom{i+3}{k+3}\cdot\frac{(k+3)(k+2)(k+1)}{(i+3)(i+2)(i+1)}}{k+3}\\
&=\frac{\sum\limits_{k=3}^{i+3}\binom{i+3}{k}\cdot (k-1)(k-2)}{(i+3)(i+2)(i+1)}\\
&=\frac{\sum\limits_{k=0}^{i+3}\binom{i+3}{k}\cdot (k^2-3k+2)}{(i+3)(i+2)(i+1)}\\
\end{aligned}
$$

算是一种通过吸收恒等式除去 $\frac{1}{k+x}$ 项的操作？

把分子里的东西拆开后用 $\sum\limits_{i=0}^n i\binom{n}{i}=n2^{n-1}$，$\sum\limits_{i=0}^n i^2\binom{n}{i}=n(n+1)2^{n-2}$ 即可 $O(1)$ 算。
