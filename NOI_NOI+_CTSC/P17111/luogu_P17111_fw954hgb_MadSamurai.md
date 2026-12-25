先化简递推式。由

$$
x+a-(x\mathbin{\mathrm{xor}}a)=2(x\mathbin{\mathrm{and}}a),
$$

每加入一个数，原来 $x$ 中留下来的二进制位都会向左移动一位。倒着看最终答案中的某一位：若它最开始来自 $b_1$ 的第 $j$ 位，那么必须同时满足

$$
[b_1]_j=[b_2]_{j+1}=\cdots=[b_n]_{j+n-1}=1.
$$

这里 $[x]_i$ 表示 $x$ 的第 $i$ 个二进制位。满足这条链时，它对最终 $f(b)$ 的贡献为 $2^{j+n}$。不同位之间可以直接按贡献相加，所以可以枚举 $A=2^j$，单独统计满足

$$
[b_i]_{j+i-1}=1\qquad(1\le i\le n)
$$

且总和为 $S$ 的序列数量。

固定一个二进制位权 $w$，所有这一位为 $1$ 的非负整数的生成函数为

$$
\sum_{\substack{x\ge0\\x\mathbin{\mathrm{and}}w\ne0}}z^x
=\frac{z^w+z^{w+1}+\cdots+z^{2w-1}}{1-z^{2w}}
=\frac{z^w}{(1-z)(1+z^w)}.
$$

令 $D=2^n$。本次枚举的位权依次为 $A,2A,\dots,2^{n-1}A$，因此对应序列的生成函数为

$$
G_A(z)
=\prod_{i=0}^{n-1}\frac{z^{A2^i}}{(1-z)(1+z^{A2^i})}
=\frac{z^{A(D-1)}(1-z^A)}{(1-z)^n(1-z^{AD})}.
$$

最后一步用到了经典恒等式

$$
\prod_{i=0}^{n-1}(1+x^{2^i})=\frac{1-x^{2^n}}{1-x}.
$$

记 $k=n-1,B=AD,R=S-B+A$，展开 $(1-z^B)^{-1}$，本次的方案数就是

$$
N_A=\sum_{t\ge 0}\left(
\binom{R-tB+k}{k}-\binom{R-A-tB+k}{k}
\right),
$$

其中组合数上面的数为负时，真实计数中这一项视为 $0$。本次对答案的贡献就是 $B N_A$。

直接枚举 $t$ 仍然不行。考虑前缀

$$
P(m)=\sum_{t=0}^{m-1}\left(
\binom{R-tB+k}{k}-\binom{R-A-tB+k}{k}
\right).
$$

把组合数看成有限域上的多项式，单个组合数关于 $t$ 是 $k$ 次多项式；两项作差后最高次项抵消，变成至多 $k-1$ 次，做前缀和后 $P(m)$ 至多为 $k$ 次。因此只需求出 $P(0),P(1),\dots,P(k)$，就能用拉格朗日插值在 $O(k)$ 时间内算出任意 $P(m)$。

:::info[与官解相比插值次数减半]
官解把分子 $1-z^A$ 拆开，分别计算两个形如

$$
H(T)=\sum_{i=0}^{\lfloor T/B\rfloor}\binom{T-iB+k}{k}
$$

的系数，最后用 $H(R)-H(R-A)$ 得到答案。固定 $T$ 后，求和项关于 $i$ 是 $n-1$ 次多项式，它关于求和上界的前缀和是 $n$ 次多项式，所以每个二进制位需要做两次 $n$ 次插值，每次使用 $n+1$ 个点。

本文先在每个 $t$ 上把两项相减，最高次项会直接抵消，再对差值做前缀和。因此只剩一个 $n-1$ 次多项式，每个二进制位只需一次插值和 $n$ 个点。这里将这一部分的计算量压到了官解的约一半。
:::

具体地，令

$$
q=\left\lfloor\frac SA\right\rfloor=mD+s,\qquad 0\le s<D.
$$

当 $s<D-1$ 时，真实求和恰好有 $m$ 项，答案为 $P(m)$；当 $s=D-1$ 时还会多出最后一项，此时其值为

$$
\binom{S\bmod A+k}{k}.
$$

模数 $p=599999$ 是质数，并且这里有效的 $k<60<p$。插值时可以直接把组合数理解为

$$
\binom{x}{k}=\frac{x(x-1)\cdots(x-k+1)}{k!}
$$

这个有限域多项式；对于实际非负的巨大 $x$，也可以由 Lucas 定理知道它只与 $x\bmod p$ 有关。于是预处理 $0..p-1$ 的阶乘、逆阶乘后，每个组合数都能 $O(1)$ 求出。

:::info[与官解相比组合数预处理的优势]
官解代码用 Pascal 递推预处理 `c[MOD][63]`，时间复杂度为 $O(MOD\log S)$；又因为代码中将 `int` 定义成了 `long long`，这张表本身需要约 $300\operatorname{MB}$ 内存。

本文利用 $k<60<MOD$，只预处理 `fac` 和 `ifac` 两个一维数组。预处理时间降为 $O(MOD)$，主要数组只占约 $5\operatorname{MB}$，组合数仍然可以借助 Lucas 定理在 $O(1)$ 时间内求出。
:::

最后处理一下范围。$n=1$ 时只有 $b_1=S$，答案直接是 $2S$。当 $n\ge 60$ 时，任何一条链要求的最小总和都是 $2^n-1>10^{18}$，答案一定为 $0$。其余情况枚举满足 $A(2^n-1)\le S$ 的二次幂 $A$ 即可。

单次询问的复杂度为 $O(n\log S)$，更准确地说是 $O(n\log(S/(2^n-1)))$，这个乘积在本题范围内很小。总时间复杂度可以写成 $O(p+Q\log^2 S)$，空间复杂度为 $O(p)$。

下面是赛时代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using ull=unsigned long long;
const int MOD=599999;
int fac[MOD],ifac[MOD],y[70],pre[70],suf[70],coef[65][65];
int qpow(int a,int b){int r=1;for(;b;b>>=1,a=(ll)a*a%MOD)if(b&1)r=(ll)r*a%MOD;return r;}
int C(int x,int k){return x<k?0:(ll)fac[x]*ifac[k]%MOD*ifac[x-k]%MOD;}
int lagrange(int d,int x){
	if(x<=d)return y[x];
	pre[0]=1;
	for(int i=0;i<=d;i++)pre[i+1]=(ll)pre[i]*(x-i+MOD)%MOD;
	suf[d+1]=1;
	for(int i=d;i>=0;i--)suf[i]=(ll)suf[i+1]*(x-i+MOD)%MOD;
	int ans=0;
	for(int i=0;i<=d;i++)ans=(ans+(ll)y[i]*pre[i]%MOD*suf[i+1]%MOD*coef[d][i])%MOD;
	return ans;
}
int calc(int n,ull S,ull A,ull D){
	int k=n-1;
	ull B=A*D,q=S/A,m=q/D;
	int sm=S%MOD,bm=B%MOD,am=A%MOD;
	int a=(sm-bm+am+k)%MOD;
	int b=(sm-bm+k)%MOD;
	if(a<0)a+=MOD;
	if(b<0)b+=MOD;
	int w=B%MOD;
	y[0]=0;
	for(int i=0;i<k;i++){
		int v=C(a,k)-C(b,k);
		if(v<0)v+=MOD;
		y[i+1]=y[i]+v;
		if(y[i+1]>=MOD)y[i+1]-=MOD;
		a-=w;if(a<0)a+=MOD;
		b-=w;if(b<0)b+=MOD;
	}
	int ans=lagrange(k,m%MOD);
	if(q%D==D-1){
		ull r=S%A;
		ans+=C((r+k)%MOD,k);
		if(ans>=MOD)ans-=MOD;
	}
	return ans;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	fac[0]=1;
	for(int i=1;i<MOD;i++)fac[i]=(ll)fac[i-1]*i%MOD;
	ifac[MOD-1]=qpow(fac[MOD-1],MOD-2);
	for(int i=MOD-1;i;i--)ifac[i-1]=(ll)ifac[i]*i%MOD;
	for(int d=0;d<65;d++)for(int i=0;i<=d;i++){
		coef[d][i]=(ll)ifac[i]*ifac[d-i]%MOD;
		if((d-i)&1)coef[d][i]=MOD-coef[d][i];
	}
	int Q;
	cin>>Q;
	while(Q--){
		ull n,S;
		cin>>n>>S;
		if(n==1){
			cout<<2*(S%MOD)%MOD<<"\n";
			continue;
		}
		if(n>=60){
			cout<<0<<"\n";
			continue;
		}
		ull D=1ULL<<n,lim=D-1;
		if(lim>S){
			cout<<0<<"\n";
			continue;
		}
		int ans=0;
		for(ull A=1;A<=S/lim;A<<=1){
			ull B=A*D;
			ans=(ans+(ll)(B%MOD)*calc(n,S,A,D))%MOD;
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
