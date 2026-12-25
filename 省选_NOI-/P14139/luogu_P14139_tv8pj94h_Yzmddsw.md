满足 $\left\lfloor \dfrac{x^2}{n} \right\rfloor = a$ 的整数 $x$ 的数量即为满足 $x \in \left[\sqrt{n a},\sqrt{n (a+1)} \right)$ 的 $x$ 的数量，等于 $\left\lceil \sqrt{n (a+1)} \right\rceil-\left\lceil \sqrt{n a} \right\rceil$，对于 $a$ 从 $0$ 取到 $n-1$ 都成立，对于 $a=n$ 显然数量为 $1$。枚举 $a$，则将 $a$ 乘上这个数量，加和，即为前一项的值，即

$$
\begin{align*}
\sum_{x=1}^{n}{\left\lfloor \dfrac{x^2}{n} \right\rfloor}&=1\cdot n+\sum_{x=0}^{n-1}x \left(\left\lceil \sqrt{n (x+1)} \right\rceil-\left\lceil \sqrt{n x} \right\rceil\right)\\
&=n+\sum_{x=1}^{n}(x-1) \left\lceil \sqrt{n x} \right\rceil- \sum_{x=1}^{n-1}x\left\lceil \sqrt{n x} \right\rceil\\
&=n- \sum_{x=1}^{n-1}\left\lceil \sqrt{n x} \right\rceil+(n-1) n\\
\end{align*}
$$

其中当 $n x$ 不为完全平方数时，$\left\lceil \sqrt{n x}\right\rceil=\left\lfloor \sqrt{n x}\right\rfloor+1$，否则 $\left\lceil \sqrt{n x}\right\rceil=\left\lfloor \sqrt{n x}\right\rfloor$，而对于 $1$ 到 $n-1$ 中满足 $n x$ 为完全平方数的 $x$，存在 $y^2=n x$，即 $n \mid y^2$，因此这样满足条件的 $x$ 的数量即为

$$\sum_{y=1}^{n-1}\left[n \mid y^2 \right]$$

另外，显然 $n\mid n^2 $，于是
$$
\begin{align*}
\sum_{x=1}^{n}{\left\lfloor \dfrac{x^2}{n} \right\rfloor}+\sum_{x=1}^{n}\left\lfloor \sqrt{n x} \right\rfloor
&=n- \sum_{x=1}^{n-1}\left\lceil \sqrt{n x} \right\rceil+(n-1) n+\sum_{x=1}^{n}\left\lfloor \sqrt{n x} \right\rfloor\\
&=n- \sum_{x=1}^{n-1}\left(\left\lfloor \sqrt{n x} \right\rfloor+1\right)+\sum_{y=1}^{n-1}\left[n \mid y^2 \right]+(n-1) n+\sum_{x=1}^{n}\left\lfloor \sqrt{n x} \right\rfloor\\
&=\sum_{y=1}^{n}\left[n \mid y^2 \right]+n^2\\
\end{align*}
$$

将 $n$ 分解为 $n=\prod{p_i^{\alpha_i}}$，则满足条件的最小 $y_{min}=\prod{p_i^{\lceil \frac{\alpha_i}{2} \rceil}}$，且满足条件的 $y$ 必定包含以上因子，即为 $y_{min} \mid y$，则 $y$ 数量即

$$\sum_{y=1}^{n}\left[n \mid y^2 \right]=\dfrac{n}{\prod{p_i^{\lceil \frac{\alpha_i}{2} \rceil}}}=\prod{p_i^{\lfloor \frac{\alpha_i}{2} \rfloor}}$$

设 $a=\prod{p_i^{\lfloor \frac{\alpha_i}{2} \rfloor}}$，并设 $b=\dfrac{n}{a^2}$，则 $\min\{a,b\} \le 10^6$，于是我们可以枚举质因子加特判得到 $a$ 和 $b$。

```cpp
#include <cstdio>
#include <vector>
#include <cmath>
using namespace std;
vector<int>pri;
const int mod=1e9+7;
int main(){
	int T;scanf("%d",&T);
	for(int i=2;i<=1000000;i++){
		bool f=1;
		for(auto p:pri){
			if(p*p>i)break;
			if(i%p==0){f=0;break;}
		}
		if(f)pri.push_back(i);
	}
	while(T--){
		long long n,m,a=1;
		scanf("%lld",&n);m=n;
		for(auto x:pri){
			int tot=0;
			while(n%x==0)n/=x,tot++;
			for(int i=1;i<=tot/2;i++)a*=x;
		}
		long long y=sqrt(n);if(y*y==n)a*=y;
		printf("%d\n",(a%mod+(m%mod)*(m%mod)%mod)%mod);
	}
	return 0;
}
```
