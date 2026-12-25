首先把 $x=0$ 判了，下设 $a_0\neq 0$。由于 $x$ 是有理数，设 $x=\dfrac{p}{q}$，其中 $q>0$，$\gcd(p,q)=1$。代入方程得

$$
\sum_{i=0}^n a_i(\frac{p}{q})^i=0 \\
\sum_{i=0}^n a_ip^iq^{n-i}=0 \\
a_0q^n\equiv 0\pmod p \\
a_np^n\equiv 0\pmod q
$$

于是 $p\mid a_0$，$q\mid a_n$。枚举 $(p,q)$（注意 $p$ 可能为负）并验证即可。注意到使 $p\mid a_0$，$q\mid a_n$，$p,q>0$ 且 $p,q$ 互质的二元组 $(p,q)$ 有 $d(a_0a_n)$ 对（$d(n)$ 代表 $n$ 的正因子个数）（这个结论请自证）。时间复杂度 $O(\sqrt{a_0}+\sqrt{a_n}+d(a_0)d(a_n)+nd(a_0a_n))$，精细实现可以 $O(\sqrt{a_0}+\sqrt{a_n}+nd(a_0a_n))$……吗？

等等，如何验证一个 $x$ 是否是方程的根？直接代入原式的话，$x$ 是个分数，就不好办了。如果代入

$$
\sum_{i=0}^n a_ip^iq^{n-i}=0
$$

显然要爆 `long long`。寄！

有一种解法，是把这个式子对大质数取模，多选几个质数，只有每次都算出 $0$ 才认为 $x$ 是根。虽然这样能过，但是：要写快速幂；常数大；实现不当还会使复杂度带上 $O(\log V)$……能不能再优秀一点？

学因式分解时，你应该接触过试根法（其实本题就是试根法的板子）。想想看手算时是如何验根的？

比如 $6 x^3 - 7 x^2 - 28 x + 20=0$，要验根 $x=\dfrac{2}{3}$。如果直接代入算，那么 $6x^3$，$-7x^2$ 这些项总有点麻烦。这里给出一种方法：

$$
\begin{aligned}
6&=6 \\
6x-7&=\frac{2}{3}\times 6-7=-3 \\
6x^2-7x-28&=x(6x-7)-28=\frac{2}{3}\times(-3)-28=-30 \\
6x^3-7x^2-28x+20&=x(6x^2-7x-28)+20=\frac{2}{3}\times(-30)+20=0
\end{aligned}
$$

于是 $x=\dfrac{2}{3}$ 是根。

如果要验根 $x=\dfrac{4}{3}$：

$$
\begin{aligned}
6&=6 \\
6x-7&=\frac{4}{3}\times 6-7=1 \\
6x^2-7x-28&=x(6x-7)-28=\frac{4}{3}\times 1-28=-\frac{80}{3}\\
\end{aligned}
$$

这一项不是整数了。那么**结论是，$x=\dfrac{4}{3}$ 不是根。**

为什么结论是对的？

先刻画一下以上验根的过程。若 $f(x)=\sum_{i=0}^n a_ix^i$：

1. 初始令 $y=a_n$。
2. 遍历 $i=n-1,n-2,\dots,1,0$，令 $y\gets yx+a_i$。
3. $x$ 是根当且仅当最终 $y=0$。

过程正确性显然，一层层代入即可验证。

仍设 $x=\dfrac{p}{q}$。如果在某一步中 $y$ 不是整数了，$y=\dfrac{r}{s}$，$\gcd(r,s)=1$，那么之后 $y$ 可能变回整数吗？结论是，**不能**。

这是因为，$y$ 是因为乘了 $x$ 变成分数的，$y$ 的分母 $s$ 的质因子都来自 $x$ 的分母 $q$。而 $\gcd(p,q)=1$，因此 $\gcd(p,s)=1$。为了使 $y$ 变回整数，$yx=\dfrac{r}{s}\times\dfrac{p}{q}$ 应为整数，而 $\gcd(r,s)=1$，为了约去 $s$，只能通过 $p$。矛盾！

好，有了这个结论，验根时就可以避开分数了。然而即使每步的运算结果均为整数，还是有爆 `long long` 的风险！怎么办？

令值域 $V=2\times 10^7$。再次考察给出的验根的过程，可以发现：

1. 如果 $|x|\le 1$ 则 $|y|$ 全程不超过 $nV$。事实上，最终 $|y|=|\sum_{i=0}^na_ix^i|\le\sum_{i=0}^n|a_ix^i|\le\sum_{i=0}^n|a_i|\le nV$，并且过程中每一步的 $y$ 都相当于一个系数为 $a_n,a_{n-1},\dots,a_{n-k}$，次数为 $k$ 的多项式的点值，其值也不超过 $nV$。
2. 如果 $|x|\gt 1$，则可以修改以上验根过程：如果某一步中 $|y|\gt nV$，则**直接判定所验的根不是正确的根**。不失一般性，设 $x>1$，$y>nV$。那么接下来每一次 $y\gets yx+a_i$ 都至多让 $y$ 减少 $V$，一共至多减少 $nV$，导致最终 $y$ 不可能为 $0$。

这样就不会爆 `long long` 了。

没有精细实现，但是[暂时最优解](https://www.luogu.com.cn/record/201945684)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 109
#define M 2000000000
int n,z,cnt;ll a[N],x,y;
struct frac{ll x,y;/*x/y, y>0*/}r[N];
inline bool cmp(const frac&a,const frac&b){
	return a.x*b.y<b.x*a.y;
}
inline void output(const frac&f){
	if(f.y==1)printf("%lld",f.x);
	else printf("%lld/%lld",f.x,f.y);
}
vector<ll> l1,l2;
bool check(ll x,ll y)/*x/y*/{
	ll t=a[n];
	for(int i=n-1;i>=0;--i){
		if(llabs(t)>M)return 0;
		if(t%y)return 0;
		t=t*x/y+a[i];
	}
	return t==0;
}
int main(){
	scanf("%d",&n);
	for(int i=0;i<=n;++i)scanf("%lld",&a[i]);
	if(a[0]==0){
		r[++cnt]={0,1};
		while(a[z]==0)++z;
		for(int i=0;i<=n-z;++i)a[i]=a[i+z];
		n-=z;
	}
	x=llabs(a[0]),y=llabs(a[n]);
	for(ll i=1;i*i<=x;++i)if(x%i==0){
		l1.push_back(i);
		if(i*i!=x)l1.push_back(x/i);
	}
	for(ll i=1;i*i<=y;++i)if(y%i==0){
		l2.push_back(i);
		if(i*i!=y)l2.push_back(y/i);
	}
	for(ll i:l1)for(ll j:l2)if(__gcd(i,j)==1){
		if(check(i,j))r[++cnt]={i,j};
		if(check(-i,j))r[++cnt]={-i,j};
	}
	sort(r+1,r+cnt+1,cmp);
	printf("%d\n",cnt);
	for(int i=1;i<=cnt;++i)output(r[i]),puts("");
	return 0;
}
```
