赛时推了三小时，然后发现 $50$ 人通过的既视感。

考虑暴力，每次答案增加 $n\bmod b$，然后 $n$ 变成 $a\lfloor\frac{n}{b}\rfloor$。

一直循环往复，直到 $n$ 变为 $0$。

复杂度为 $\log_{1+\frac{b-a}{a}}n=O((\frac{b}{b-a}-1)\log n)=O(\frac{b}{b-a}\log n)$。

发现 $a$ 太大就死了。

我们开始找性质，决定先做 $a+1=b$。

考虑 $b$ 进制，不妨只有两位，那就是 $n=kb+t$。

每次相当于 $n$ 给答案贡献 $t$，然后变成 $kb$，然后减少 $k$，循环往复。

每次 $k$ 减少 $1$，给答案贡献 $b-k$。

然后推一下式子就好了。

但是 $a$ 不是 $1$ 的时候每次 $k$ 就不一定减少多少了，而且任何时候都不一定只有两位。

考虑还是 $kb+t$，但这次 $k$ 没有要求。

我们发现每次操作后变为 $ak$。

具体的，$kb$ 变为 $ka$，减少了 $k(b-a)$，新一次 $k$ 变为了 $\lfloor\frac{ka}{b}\rfloor$，减少的是 $\lfloor\frac{k(b-a)}{b}\rfloor$。

$k$ 是 $O(\frac{n}{b})$ 的。

于是减少的级别是 $O(\frac{n(b-a)}{b^2})$。

我们发现随着 $n$ 变小，减少量逐渐变小，最终变为 $0$，综上只有 $O(\frac{n(b-a)}{b^2})$ 的减少量变化次数。

我们考虑上之前的算法。

设 $\frac{b}{b-a}=t$。

复杂度分别为 $O(\frac{n}{bt})$ 和 $O(t\log n)$。

$t$ 取 $n^{0.5}(b\log n)^{-0.5}$ 时最大。

然后就是 $O(\frac{n^{0.5}\log^{0.5} n}{b^{0.5}})$。

发现 $b$ 小的时候似乎完蛋了。

但是我们发现 $b$ 小的时候 $t$ 可能过大，而 $t$ 不能超过 $b$。

这时候 $n^{0.5}(b\log n)^{-0.5}>b$。

$n>b^3 \log n$。

当 $n\le b^3\log n$ 时，$(\frac{n}{\log n})^{\frac{1}{3}}\le b$，不妨取到 $(\frac{n}{\log n})^{\frac{1}{3}}$。

总共就是 $O(n^{\frac{1}{3}}\log^{\frac{2}{3}}n)$。

当 $n>b^3\log n$ 时，

$t$ 取 $b$，那就是 $O(\min(\frac{n}{b^2},b\log n))$。

当 $b$ 满足 $b=\frac{n^{\frac{1}{3}}}{\log^{\frac{1}{3}}n}$ 时，取到最大 $O(n^{\frac{1}{3}}\log^{\frac{2}{3}}n)$。

于是就是 $O(n^{\frac{1}{3}}\log^{\frac{2}{3}}n)$。

难点在于怎么做到 $O(\frac{(b-a)n}{b^2})$。

每次一段的减少量一样，同时答案增加的那个模数也可以转成取整，然后变成依托式子。

细节很多。

我们先处理掉 $kb+t$ 的 $t$。

然后计算我们需要算一下单次对 $k$ 的减少量。

不等式计算保持减少量 $k$ 的最小值，转化成减少若干次，$n$ 直接减少就行了，困难一点在于计算答案。

因为取整不变，取模可以转化成取整，于是也能算。

因为复杂度分析写太多了，具体式子推导就不写了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

void _main(){
    int n,a,b;
    cin>>n>>a>>b;
    if(b<=600000||b/a>=2||n/b<=3000000||b-a>=3000000){
    	int ans;
    ans=0;
    while(n>=b){
    	ans+=n%b;
    	n=n/b*a;
	}
	ans+=n;
	cout<<ans<<endl;
	return;
	}
	int ans;
  ans=0;
	a=b-a;
	while(n>=b){
		ans+=n%b;
		n-=n%b;
		int k;
		k=n/b;
		int t;
		t=(a*k+b-1)/b;
		int ik;
		ik=(b*t-b+a)/a;
		int p;
		p=(k-ik)/t+1;
		ans+=p*t*b-a*k*p+a*t*p*(p-1)/2;
		n-=b*p*t;
	}
	ans+=n;
	cout<<ans<<endl;
}
signed main(){
    int t;
    cin>>t;
    while(t--){
        _main();
    }
    return 0;
}
```
