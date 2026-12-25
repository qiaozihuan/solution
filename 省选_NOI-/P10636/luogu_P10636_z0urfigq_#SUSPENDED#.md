首先考虑他同行同列的组合：

是 $n\binom{m}{3}+m\binom{n}{3}$ 是很显然的吧。

显然，斜率的正负得到的答案是大差不差的，直接乘二，记答案为 $ans$。

$$\therefore Ans=n\binom{m}{3}+m\binom{n}{3}+2ans$$

尝试求解 $ans$。

考虑一条直线上最远点，分别相差 $X,Y$。

那么做过 P1447 的朋友都知道中间点有 $\gcd(i,j)-1$ 种方案。

再加上两点的位置带来的方案数易得：

$$ans=\sum_{i=1}^{n-1}\sum_{j=1}^{m-1} (n-i)(m-i)(\gcd(i,j)-1)$$

套路一下：

$$
\begin{aligned}
ans&=\sum_{d=1}\sum_{i=1}^{\lfloor  \frac {n-1} i\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} i\rfloor}(n-i)(m-j)(d-1)[\gcd(i,j)=1]
\\
&=\sum_{d=1}(d-1)\sum_{i=1}^{\lfloor  \frac {n-1} d\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} d\rfloor}(n-id)(m-jd)\sum_{k \mid \gcd(i,j)} \mu(k)
\\
&=\sum_{d=1}(d-1)\sum_{k=1} \mu(k)\sum_{i=1}^{\lfloor  \frac {n-1} {dk}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {dk}\rfloor}(n-idk)(m-jdk)
\\
&=\sum_{d=1}(d-1)\sum_{k=1} \mu(k)\sum_{i=1}^{\lfloor  \frac {n-1} {dk}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {dk}\rfloor}(n-idk)(m-jdk)
\\
&=\sum_{d=1}(d-1)\sum_{k=1} \mu(k)\sum_{i=1}^{\lfloor  \frac {n-1} {dk}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {dk}\rfloor}(n-idk)(m-jdk)\\
&=\sum_{T}\sum_{k\mid T}\mu(k)(\frac T k-1)\sum_{i=1}^{\lfloor  \frac {n-1} {T}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {T}\rfloor}(n-iT)(m-jT)
\\
&=\sum_{T}\left(\sum_{k\mid T}\mu(k)\frac T k-\sum_{k\mid T}\mu(k)\right)\sum_{i=1}^{\lfloor  \frac {n-1} {T}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {T}\rfloor}(n-iT)(m-jT)
\\
&=\sum_{T}\left(\varphi(T)-[T=1]\right)\sum_{i=1}^{\lfloor  \frac {n-1} {T}\rfloor}\sum_{j=1}^{\lfloor \frac {m-1} {T}\rfloor}(n-iT)(m-jT)
\end{aligned}
$$

疑似可以做了？对了， $T=1$ 不用枚举。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
long long cnt,prim[100001],phi[100001];
bool v[100001]; 
void init(long long n) {
	phi[1]=1;
	for(int i=2;i<=n;i++) {
		if(v[i]==0) prim[++cnt]=i,phi[i]=i-1;
		for(int j=1;j<=cnt&&prim[j]*i<=n;j++) {
			v[prim[j]*i]=1;
			if(i%prim[j]==0) {
				phi[i*prim[j]]=phi[i]*prim[j];
				break;
			}
			phi[i*prim[j]]=phi[i]*phi[prim[j]];
		}	
	} 
}
int main() {
	init(100000);
	long long n,m;
	cin>>n>>m;
	if(n>m) swap(n,m);
	long long ans=0;
	for(int t=2;t<=n;t++) {
		long long tp;
		long long tp1=(n*((n-1)/t)-((n-1)/t)*((n-1)/t+1)/2*t)%1000000007,tp2=(m*((m-1)/t)-((m-1)/t)*((m-1)/t+1)/2*t)%1000000007;
		tp=tp1%1000000007*tp2%1000000007;
		ans+=tp*phi[t]%1000000007;
		ans%=1000000007;
	}
	cout<<((n*m*(m-1)*(m-2)/6)%1000000007+(m*n*(n-1)*(n-2)/6)%1000000007+2*ans%1000000007)%1000000007;
}
```
