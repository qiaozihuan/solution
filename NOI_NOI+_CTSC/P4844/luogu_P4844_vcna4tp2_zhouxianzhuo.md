题目条件：
$$
\begin{cases}\dfrac{1}{a}+\dfrac{1}{b}=\dfrac{1}{c}&①\\\gcd(a,b,c)=1&②\end{cases}
$$

首先转化条件 $①$，移项得：
$$
a\cdot c+b\cdot c=a\cdot b
$$

则：
$$
c=\frac{a\cdot b}{a+b}
$$

代入条件 $②$，得：
$$
\gcd(a,b,\frac{a\cdot b}{a+b})=1
$$

设 $g=\gcd(a,b)$。

令 $x=\dfrac{a}{g},y=\dfrac{b}{g}$，则：
$$
\begin{cases}a=x\cdot g\\b=y\cdot g\\x\perp y\end{cases}
$$

代入 $c$ 得：
$$
c=\frac{a\cdot b}{a+b}
\\
=\frac{x\cdot y\cdot g^2}{(x+y)\cdot g}
\\
=\frac{x\cdot y\cdot g}{x+y}
$$

* * 因为 $c$ 是整数，所以 $(x+y)\mid(x\cdot y\cdot g)$

  * 因为 $x\perp y$，所以 $(x\cdot y)\perp(x+y)$。

  结合以上两条，易得 $(x+y)\mid g$。

* 因为 $\gcd(a,b,c)=1$，所以 $c$ 中不能含有任何 $g$ 的因数，也就是 $g\mid(x+y)$。

综上所述，得 $g=x+y$。

考虑枚举 $g$，则答案为：
$$
ans=\sum_{g=1}^{\sqrt{2n}}\sum_{x=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[x\perp y]\cdot[x+y=g]
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{x=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[x+y=g]\cdot[\gcd(x,y)=1]
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{x=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[x+y=g]\cdot\sum_{d\mid x,d\mid y}\mu(d)
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{d=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\mu(d)\cdot\sum_{x=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}[x\cdot d+y\cdot d=g]
$$

发现 $x\cdot d+y\cdot d=g$ 只可能在 $d\mid g$ 时成立，且当 $d>\left\lfloor\dfrac{n}{g}\right\rfloor$ 时 $\left\lfloor\dfrac{n}{g\cdot d}\right\rfloor=0$，因此可以缩小 $d$ 的枚举范围：
$$
ans=\sum_{g=1}^{\sqrt{2n}}\sum_{d=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\mu(d)\cdot\sum_{x=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}[x\cdot d+y\cdot d=g]
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{d\mid g}\mu(d)\cdot\sum_{x=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}[x+y=\frac{g}{d}]
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{d\mid g}\mu(d)\cdot\sum_{x=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}[y=\frac{g}{d}-x]
$$

将 $x,y$ 代入各自的范围，得：
$$
\begin{cases}1\le x\le\left\lfloor\dfrac{n}{g\cdot d}\right\rfloor\\1\le\dfrac{g}{d}-x\le\left\lfloor\dfrac{n}{g\cdot d}\right\rfloor\end{cases}
$$

解得：
$$
\begin{cases}1\le x\le\left\lfloor\dfrac{n}{g\cdot d}\right\rfloor\\\dfrac{g}{d}-\left\lfloor\dfrac{n}{g\cdot d}\right\rfloor\le x\le\dfrac{g}{d}-1\end{cases}
$$

即：
$$
\max(1,\frac{g}{d}-\left\lfloor\frac{n}{g\cdot d}\right\rfloor)\le x\le\min(\left\lfloor\frac{n}{g\cdot d}\right\rfloor,\frac{g}{d}-1)
$$

将 $x$ 的范围代入原式，得：
$$
ans=\sum_{g=1}^{\sqrt{2n}}\sum_{d\mid g}\mu(d)\cdot\sum_{x=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}\sum_{y=1}^{\left\lfloor\frac{n}{g\cdot d}\right\rfloor}[y=\frac{g}{d}-x]
\\
=\sum_{g=1}^{\sqrt{2n}}\sum_{d\mid g}\mu(d)\cdot\max(\min(\left\lfloor\frac{n}{g\cdot d}\right\rfloor,\frac{g}{d}-1)-\max(1,\frac{g}{d}-\left\lfloor\frac{n}{g\cdot d}\right\rfloor)+1,0)
$$

直接枚举 $d$ 与 $d$ 的倍数计算即可，时间复杂度为 $O(\sqrt{2n}\cdot\ln\sqrt{2n})$。

代码如下，具体看注释：
```cpp
#include<bits/stdc++.h>
using namespace std;
int p[1500010],pl,mu[1500010];
long long n,ans;
bool prime[1500010];
void init(int n){
	prime[1]=true;
	mu[1]=1;
	for(int i=2;i<=n;i++)
	{
		if(!prime[i])
		{
			pl+=1;
			p[pl]=i;
			mu[i]=-1;
		}
		for(int j=1;j<=pl&&p[j]<=n/i;j++)
		{
			prime[i*p[j]]=true;
			if(i%p[j]==0)
			{
				mu[i*p[j]]=0;
				break;
			}
			mu[i*p[j]]=-mu[i];
		}
	}
}
int main(){
	scanf("%lld",&n);
	int t=sqrt(n*2);
	init(t);
	//线性筛预处理莫比乌斯函数 
	for(int d=1;d<=t;d++)
	{
		long long s=0;
		for(int g=d;g<=t;g+=d)
			s+=max(min(n/g/d,(long long)g/d-1)-max(1ll,g/d-n/g/d)+1,0ll);
		ans+=s*mu[d];
	}
	//按推出的式子枚举 d 与 d 的倍数计算答案 
	printf("%lld",ans);
	return 0;
}
```
