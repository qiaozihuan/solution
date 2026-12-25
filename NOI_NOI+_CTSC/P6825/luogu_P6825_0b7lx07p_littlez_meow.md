难度主要在卡常。

[题目指路](https://www.luogu.com.cn/problem/P6825)。

## step 1：推式子

这个式子一看就能反嘛。

根据套路，枚举 $\gcd$，得：

$$\sum\limits_{t=1}^n\sum\limits_{i=1}^n\sum\limits_{j=1}^nt^{i+j}[\gcd(i,j)=t]$$

替换 $i,j$ 为 $it,jt$ 得：

$$\sum\limits_{t=1}^n\sum\limits_{i=1}^{\lfloor\frac n t\rfloor}\sum\limits_{j=1}^{\lfloor\frac n t\rfloor}t^{it+jt}[\gcd(i,j)=1]$$

反演，得：

$$\sum\limits_{t=1}^n\sum\limits_{i=1}^{\lfloor\frac n t\rfloor}\sum\limits_{j=1}^{\lfloor\frac n t\rfloor}t^{it+jt}\sum\limits_{d|i,d|j}\mu(d)$$

枚举因数变枚举倍数，得：

$$\sum\limits_{t=1}^n\sum\limits_{d=1}^{\lfloor\frac n t\rfloor}\mu(d)\sum\limits_{i=1}^{\lfloor\frac n {dt}\rfloor}\sum\limits_{j=1}^{\lfloor\frac n {dt}\rfloor}t^{idt+jdt}$$

指数拆开得：

$$\sum\limits_{t=1}^n\sum\limits_{d=1}^{\lfloor\frac n t\rfloor}\mu(d)\sum\limits_{i=1}^{\lfloor\frac n {dt}\rfloor}(t^{dt})^i\sum\limits_{j=1}^{\lfloor\frac n {dt}\rfloor}(t^{dt})^j$$

因此有答案为：

$$\sum\limits_{t=1}^n\sum\limits_{d=1}^{\lfloor\frac n t\rfloor}\mu(d)\left(\sum\limits_{i=1}^{\lfloor\frac n {dt}\rfloor}(t^{dt})^i\right)^2$$

## step 2：具体计算

首先先来看看朴素计算方式。前两个求和号直接枚举为调和级数 $O(n\log n)$，后面那个求和号是等比数列求和，用公式为求逆元的 $O(\log p)$。

看似可过。

……吗？

你如果这样写，会发现小样例都过不去。

究其原因，请看等比数列求和公式：$\dfrac{a_1(1-q^n)}{1-q}$，其中 $q$ 是公比。

这里有个 $1-q$ 的分母！

而原题输入并没有保证 $n<p$，因此分母可能为 $0$。

具体而言，当 $t=1$ 或 $p-1|dt$ 时，该式分母为 $0$。

因此，用等比数列求和公式不是明智的选择。

怎么办？

联想快速幂的计算，我们发现这两个很像。

一般地，对于 $f(n)=\sum\limits_{i=1}^n p^i$，我们有：

$$f(n)=\left\{\begin{matrix}
 f(\dfrac n 2)(1+p^{\frac n 2}) & (2|n)\\

 f(\dfrac {n-1} 2)(1+p^{\frac {n-1} 2})+p^n & (2\nmid n)
\end{matrix}\right.$$

这个可以和快速幂一起递归，时间复杂度 $O(\log n)$。

总时间复杂度看着像 $O(n\log^2 n)$，但事实上这个级数的增长速度为 $O(n\log n)$。

## step 3：附上代码
其中加上了卡常科技 Barrett 模乘，跑得飞快。

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i##end(b);i<=i##i##end;++i)
#define R(i,a,b) for(int i(a),i##i##end(b);i>=i##i##end;--i)
#define ll long long
#define ull unsigned ll
#define fir first
#define sec second
using namespace std;
const int MAXN=1500000;
typedef unsigned __int128 L;
struct FastMod {
    ull b, m;
    FastMod(ull b) : b(b), m((ull)((L(1) << 64) / b)) {}
    ull reduce(ull a) {
        ull q = (ull)((L(m) * a) >> 64);
        ull r = a - q * b; // can be proven that 0 <= r < 2*b
        return r >= b ? r - b : r;
    }
}MOD(2);
int n,p,T,ans;
inline ll qpow(ll base,int expo){
	ll res(1);
	base<0&&(base+=p);
	base=MOD.reduce(base);
	if(base==0) return expo==0;
	while(expo){
		(expo&1)&&(res=MOD.reduce(res*base));
		base=MOD.reduce(base*base),expo>>=1;
	}
	return res;
}
short mu[MAXN+1];
int sum[MAXN+1];
int prime[MAXN+1],cnt;
int vis[MAXN+1];
inline void init(){
	mu[1]=1;
	F(i,2,MAXN){
		int&qwq(vis[i]);
		short&qaq(mu[i]);
		if(!qwq) qwq=i,prime[++cnt]=i,qaq=-1;
		F(j,1,cnt){
			int t(prime[j]),k(i*t);
			if(k>MAXN) break;
			vis[k]=t;
			if(t==qwq) break;
			else mu[k]=-qaq;
		}
	}
	F(i,1,MAXN) sum[i]=sum[i-1]+mu[i];
	return;
}
inline pair<ll,ll> calc(int x,int y){
	if(y==1) return {x,x};
	auto res=calc(x,y>>1);
	res.fir+=MOD.reduce(res.fir*res.sec);
	res.fir>=p&&(res.fir-=p);
	res.sec=MOD.reduce(res.sec*res.sec);
	(y&1)&&(res.sec=MOD.reduce(res.sec*x),res.fir+=res.sec,res.fir>=p&&(res.fir-=p));
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	init();
	for(cin>>T;T;--T){
		cin>>n>>p;
		MOD=FastMod(p),ans=0;
		F(d,1,n){
			for(int k(d),t(1);k<=n;k+=d,++t){
				if(!mu[d]) continue;
				int tk(qpow(t,k));
				auto factor(calc(tk,n/k));
				factor.fir=MOD.reduce(factor.fir*factor.fir);
				ans+=(mu[d]==1?factor.fir:-factor.fir);
				ans>=p&&(ans-=p);
				ans<0&&(ans+=p);
			}
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```

不喜勿喷 awa~
