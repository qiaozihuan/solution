这题可以拆成两个部分：求不同的戒指的个数，求不同项链个数。

### part 1
Pólya 定理模版，答案 $\dfrac1M \sum\limits_{d|M}R^d\varphi(\dfrac M d)$，详见 [P4980](https://www.luogu.com.cn/problem/P4980)。

注意：
- 这里的颜色是 $R$ 种而不是 $M$ 种，所以不能像 P4980 那样把 $\frac1M$ 直接放到 $R$ 的指数里。需要求出 $M$ 的逆元。

- 记 $P=3214567$，当 $P\mid M$ 时：考虑对 $P^2$ 取模的结果，求 $M/P$ 的逆元，再将答案除以 $P$。
### part 2
更关键的部分。设前面的答案是 $w$。

因为有特殊纪念品的存在，所以可以考虑将它放在最左边，其他的就不能再旋转了。然后就是求在一个环上，相邻两个元素不同的方案数。

如果第一个和最后一个不要求不同，答案就是 $w\ (w-1)^{N-1}$。

:::warning[一个错误的结论]
$$w\ (w-1)^{N-1}(w-2)$$

因为这个式子认为最后放的数左右不同，但是实际上它们可能相同。

所以需要其他做法。
:::

考虑容斥。设 $N=n$ 时答案为 $f(n)$，则 $f(n)=w\ (w-1)^{n-1}-f(n-1)$，$f(2)=w(w-1)$（注意，初始项不是 $f(1)$）。

记 $k=w-1$
$$f(n)=(k+1)k^{n-1}-f(n-1)$$
把 $f(n-1)$ 不断展开
$$f(n)=(k+1)k^{n-1}-(k+1)k^{n-2}+(k+1)k^{n-3}-\dots+(-1)^{n-2}f(2)$$
把 $k+1$ 拆开，抵消（直接用 $w$ 也可以抵消）：
$$\begin{aligned}
f(n)&=k^n+k^{n-1}-k^{n-1}-k^{n-2}+k^{n-2}+k^{n-3}-\dots+(-1)^nk^2+(-1)^nk
\\&=k^n+(-1)^nk
\end{aligned}$$

然后答案就是 $(w-1)^n+(-1)^n(w-1)$，快速幂计算即可。

复杂度取决于 part 1 的做法。

:::success[代码]
part 1 直接暴力求。
```cpp
#include <bits/stdc++.h>
#define ll __int128
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll P=3214567,_=P*P;
ll qp(ll a,ll b,ll _){a%=_;ll s=1;
	while(b){if(b&1)s=s*a%_;b>>=1,a=a*a%_;}return s;}
ll pos,p[100005];bool np[100005];
ll phi(ll n){
	ll w=n;
	for(ll i=1;p[i]*p[i]<=n;i++)if(n%p[i]==0){
		w=w/p[i]*(p[i]-1);
		while(n%p[i]==0)n/=p[i];
	}
	if(n>1)w=w/n*(n-1);
	return w;
}
int main(){
	F(i,2,1e5){
		if(!np[i])p[++pos]=i;
		for(ll j=1;j<=pos&&i*p[j]<=1e5;j++){
			np[i*p[j]]=1;
			if(i%p[j]==0)break;
		}
	}long long N,m,r;ll w=0;
	cin>>N>>m>>r;
	for(ll i=1;i*i<=m;i++)if(m%i==0){
		w=(w+qp(r,i,_)*phi(m/i))%_;
		if(i*i!=m)w=(w+qp(r,m/i,_)*phi(i))%_;
	}
	if(m%P==0)w=w/P*qp(m/P,P-2,P)%P;
	else w=w*qp(m%P,P-2,P)%_;
	w=w%P;
	cout<<(long long)((qp(w-1,N,P)+(N%2?P-1:1)*(w-1))%P);
	return 0;
}
```
:::
