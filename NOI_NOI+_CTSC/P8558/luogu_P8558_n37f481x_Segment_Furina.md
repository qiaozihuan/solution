[传送门](https://www.luogu.com.cn/problem/P8558)

## 题意

有一个 $a\times b\times c$ 的封闭立体空间。现在要从 $(a,b,c)$ 走向 $(0,0,0)$，每次只能从 $(x,y,z)$ 等概率地走向 $(x-1,y,z)$，$(x,y-1,z)$ 和 $(x,y,z-1)$。求第一次撞墙时离终点的曼哈顿距离的 $k$ 次方的数学期望。

## 题解

我们先要知道在不撞墙的情况下走到 $(x,y,z)$ 的概率。显然，总共走了 $a+b+c-x-y-z$ 步，因此有 $3^{a+b+c-x-y-z}$ 种可能。在仔细想想，一种合法的路径一定要恰好有 $a-x$ 次向左走、$b-y$ 次向后走和 $c-z$ 次向下走，所以有 $C_{a+b+c-x-y-z}^{a-x}C_{b+c-y-z}^{b-y}$ 种走法。所以，概率为：

$$
\frac{C_{a+b+c-x-y-z}^{a-x}C_{b+c-y-z}^{b-y}}{3^{a+b+c-x-y-z}}
$$

接下来我们考虑分别撞三面墙的答案。这里以撞下面墙（$z$ 轴）为例，其他情况类似：

首先，给出最暴力的公式：

$$
\sum_{x=0}^a\sum_{y=0}^b\frac{C_{a+b+c-x-y}^cC_{a+b-x-y}^{a-x}(x+y)^k}{3^{a+b+c-x-y}}
$$

我们考虑改为先枚举 $x+y$ 再枚举 $x$：

$$
\sum_{t=0}^{a+b}\frac{C_{a+b+c-t}^ct^k}{3^{a+b+c-t}}\sum_{x=\max(0,t-b)}^{\min(t,a)}C_{a+b-t}^{a-x}
$$


不过根据定义，若 $m<0$ 或 $m>n$，则 $C_n^m=0$。因此我们可以将式子改为：

$$
\sum_{t=0}^{a+b}\frac{C_{a+b+c-t}^ct^k}{3^{a+b+c-t}}\sum_{x=0}^{t}C_{a+b-t}^{a-x}
$$

然而这样子的式子效率比原先还差。

我们设 $f(t)=\sum_{x=0}^{t}C_{a+b-t}^{a-x}$，将式子拆开：

$$
f(t)=\sum_{x=0}^{t}C_{a+b-t-1}^{a-x}+\sum_{x=0}^{t}C_{a+b-t-1}^{a-x-1}
$$

又有：

$$
f(t+1)=\sum_{x=0}^{t+1}C_{a+b-t-1}^{a-x}
$$

因此：

$$
f(t)=2f(t+1)-C_{a+b-t-1}^{a-t-1}-C_{a+b-t-1}^a
$$

然后就能过了。

时间复杂度：$\Theta(A+B+C)$。然而常数极大，需要卡卡常。

## Code

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=1.5e7+5,mod=998244353;
int a,b,c,k,fac[N],inv[N],inv3[N],f[N],g[N],h[N],pw[N],ans=0;
inline int power(int a,int b){
	int c=1;
	for(;b;b>>=1){
		if(b&1)c=1ll*c*a%mod;
		a=1ll*a*a%mod;
	}
	return c;
}
inline int C(int n,int m){
	if(m<0||m>n)return 0;
	return 1ll*fac[n]*inv[n-m]%mod*inv[m]%mod;
}
int main(){
	scanf("%d%d%d%d",&a,&b,&c,&k); 
	fac[0]=1;
	for(register int i=1;i<=a+b+c;++i)fac[i]=1ll*fac[i-1]*i%mod;
	inv[a+b+c]=power(fac[a+b+c],mod-2),inv3[a+b+c]=power(power(3,a+b+c),mod-2);
	for(register int i=a+b+c-1;i>=0;--i)inv[i]=1ll*inv[i+1]*(i+1)%mod,inv3[i]=3ll*inv3[i+1]%mod;
	for(register int i=0;i<=max(a+b,max(a+c,b+c));++i)pw[i]=power(i,k);
	f[0]=g[0]=h[0]=1;
	for(register int t=1;t<=a+b;++t)f[t]=(2ll*f[t-1]%mod-C(t-1,t-b-1)+mod-C(t-1,a)+mod)%mod;
	for(register int t=1;t<=a+c;++t)g[t]=(2ll*g[t-1]%mod-C(t-1,t-c-1)+mod-C(t-1,a)+mod)%mod;
	for(register int t=1;t<=b+c;++t)h[t]=(2ll*h[t-1]%mod-C(t-1,t-c-1)+mod-C(t-1,b)+mod)%mod;
	for(register int p=0;p<=a+b;++p)ans=(ans+1ll*C(a+b+c-p,c)*inv3[a+b+c-p]%mod*f[a+b-p]%mod*pw[p]%mod)%mod;
	for(register int p=0;p<=a+c;++p)ans=(ans+1ll*C(a+b+c-p,b)*inv3[a+b+c-p]%mod*g[a+c-p]%mod*pw[p]%mod)%mod;
	for(register int p=0;p<=b+c;++p)ans=(ans+1ll*C(a+b+c-p,a)*inv3[a+b+c-p]%mod*h[b+c-p]%mod*pw[p]%mod)%mod;
	printf("%lld",1ll*ans*inv3[1]%mod);
	return 0;
}
```
