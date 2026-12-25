[P15398 前缀和与差分 / coprime](https://www.luogu.com.cn/problem/P15398)

对于正整数 $n,m$，定义 $f_{n,m}=\sum\limits_{1 \le a_1,a_2,\cdots,a_n \le m} {\gcd}^2(a_1,a_2,\cdots,a_n)$。

给定正整数 $N,M$，求 $f_{N,1},f_{N,2},\cdots,f_{N,M}$，结果对 $998244353$ 取模。保证 $1 \le N,M \le 2 \times 10^7$。

---

$\newcommand\k[2]{{\left\lfloor\frac{#1}{#2}\right\rfloor}}\newcommand\kk[2]{{\lfloor\frac{#1}{#2}\rfloor}}\begin{aligned}
f_{n,m}&=\sum\limits_{1 \le a_1,a_2,\cdots,a_n \le m} {\gcd}^2(a_1,a_2,\cdots,a_n)\\
&=\sum\limits_{d=1}^m d^2\sum\limits_{1 \le a_1,a_2,\cdots,a_n \le \kk md} [{\gcd}(a_1,a_2,\cdots,a_n)=1]\\
&=\sum\limits_{k=1}^m \mu(k)\sum\limits_{d=1}^\kk mk d^2\sum\limits_{1 \le a_1,a_2,\cdots,a_n \le \kk m{kd}} 1\\
&=\sum\limits_{k=1}^m \mu(k)\sum\limits_{d=1}^\kk mk d^2 \k m{kd}^n\\
&=\sum\limits_{T=1}^m \k mT^n\sum\limits_{k \mid T} \mu(k){\left(\frac{T}{k}\right)}^2
\end{aligned}$

令 $g_T=\sum\limits_{k \mid T} \mu(k){\left(\frac{T}{k}\right)}^2$，则 $g_{\prod p_i^{\alpha_i}}=\prod\left(p_i^{2\alpha_i}-p_i^{2\alpha_i-2}\right)$，可以 $O(m)$ 筛出来。将其带入 $f_{n,m}$ 中。

$\newcommand\k[2]{{\left\lfloor\frac{#1}{#2}\right\rfloor}}\newcommand\kk[2]{{\lfloor\frac{#1}{#2}\rfloor}}\begin{aligned}
f_{n,m}&=\sum\limits_{T=1}^m \k mT^n\sum\limits_{k \mid T} \mu(k){\left(\frac{T}{k}\right)}^2\\
&=\sum\limits_{T=1}^m \k mT^n g_T
\end{aligned}\\\begin{aligned}
f_{n,m}-f_{n,m-1}&=\sum\limits_{T=1}^m \left(\k mT^n-\k{m-1}T^n\right)g_T\\
&=\sum\limits_{T \mid m}\left(\k mT^n-\left(\k mT-1\right)^n\right)g_T
\end{aligned}$

于是 $O(m \log n)$ 预处理出 $e_x:=x^n-(x-1)^n(1 \le x \le m)$，然后枚举 $T$ 和它的倍数 $m$，将 $T$ 的贡献加给 $m$，然后前缀和即可。

总时间复杂度 $O(m \log n+m \log m)$。

不过有一个小优化，把 $x^n$ 也扔到欧拉筛里跑，这样总复杂度 $O(\frac{m \log n}{\log m}+m \log m)$。

然后就是卡常，用 C++98，用的频繁的变量开 register，所有变量开 unsigned，**小心评测波动**。

在算差分数组的贡献时发现 $g_1=1$，所以 $T=1$ 的贡献不要和后面一起算，直接把 $e$ 数组 memcpy 到答案数组。

还有取模优化：  
1. $x \bmod 998244353=x-998244353\left\lfloor\frac{1240117247410444680x}{2^{90}}\right\rfloor$
2. $x \bmod 10^9+7=x-(10^9+7)\left\lfloor\frac{1237940030619800061x}{2^{90}}\right\rfloor$

***不要用蒙哥马利约减，多一次乘法在这里跑的比 Barrett 约减还慢！***

然后就卡过去了。

:::info[[AC记录](https://www.luogu.com.cn/record/263371435)]
AC Code ***（开 C++98 才能过）***：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ll;
typedef __uint128_t li;
typedef long double ld;
const unsigned int mod=998244353,mod2=1e9+7;
const li G1=1240117247410444680ll,G2=1237940030619800061ll;
#define D1(x) x-=mod*((x*G1)>>90)
#define D2(x) x-=mod2*((x*G2)>>90)
unsigned int n,m,l,g[20000009],e[20000009],ans[20000009],p[1300009];
bool vst[20000009];
inline ll w(unsigned int a,unsigned int b){
	register ll e=a,r=1;
	for(register unsigned int i=1;b;i<<=1,e*=e,D1(e)) if(b&i) b^=i,r*=e,D1(r);
	return r;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m,g[1]=1,e[1]=1;
    register ll _,ANS;
	for(register unsigned int i=2;i<=m;++i){
		if(!vst[i]) ++l,p[l]=i,_=i*(ll)i-1,D1(_),g[i]=_,e[i]=w(i,n);
		for(register unsigned int j=1;j<=l;++j){
			if(i*p[j]>m) break;
			vst[i*p[j]]=1,_=e[i]*(ll)e[p[j]],D1(_),e[i*p[j]]=_;
			if(!(i%p[j])){_=g[i]*(ll)p[j],D1(_),_*=p[j],D1(_),g[i*p[j]]=_;break;}
			_=g[i]*(ll)g[p[j]],D1(_),g[i*p[j]]=_;
		}
	}
	for(register unsigned int i=m;i;--i) e[i]>=e[i-1]?(e[i]-=e[i-1]):(e[i]+=mod-e[i-1]);
    memcpy(ans,e,sizeof(e));
	for(register unsigned int i=2;i<=m;++i) for(register unsigned int j=i,k=1;j<=m;++k,j+=i) _=ans[j]+e[k]*(ll)g[i],D1(_),ans[j]=_;
	for(register unsigned int i=2;i<=m;++i) ans[i]+=ans[i-1],ans[i]>=mod&&(ans[i]-=mod);
	_=1;
	for(register unsigned int i=m;i;--i) ANS+=_*ans[i],D2(ANS),_*=mod,D2(_);
	cout<<ANS;
	return 0;
}
```
:::

## 闲话

神秘莫反板子题 17min 推完，wtcl。

然后卡常卡了若干时间。

~~等等，我为什么在赛时写题解啊？~~
