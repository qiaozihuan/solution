这道题可以用两种方法解决，第一种是梯形法求积分，第二种是自适应辛普森法求积分，这里只讲“梯形法求积分”。  
我们先来判断什么时候这个积分不收敛，可以借助[函数图像](https://www.desmos.com/calculator/0epjvewuxp)，通过修改变量 $a$ 的值，我们发现：当 $a<0$ 时，积分不收敛；当 $a\geqslant0$ 时，积分可以收敛。判断代码如下：
```cpp
if(a<0) printf("orz\n");
```
现在我们已经可以判断这个积分是否收敛了，但是这个积分的值还是不容易求出来，因为它的右区间是 $\infty$，所以我们可以继续看函数图像，发现：当 $a$ 取这道题最大值 $50$ 时，$x^{\frac{a}{x}-x}$ 中 $x$ 为 $20$ 的时候这个式子的值就已经很小了，所以，我们可以把右区间缩小到 $20$。  
我们终于来到了最后——积分求值，我们可以用梯形法来解决。为了答案精准，我们可以考虑二分：想要求出 $\displaystyle{\int_l^{r} x^{\frac{a}{x}-x}\mathrm{d}x}$ 的值来，我们可以先分别求出 $\displaystyle{\int_l^{(l+r)\div{2}} x^{\frac{a}{x}-x}\mathrm{d}x}$ 的值和 $\displaystyle{\int_{(l+r)\div{2}}^r x^{\frac{a}{x}-x}\mathrm{d}x}$ 的值来，再相加求出$\displaystyle{\int_l^{r} x^{\frac{a}{x}-x}\mathrm{d}x}$ 的值。但是一直不能分下去，我们考虑：当 $r-l$ 小于 $10^{-4}$ 时求值，用梯形法就是这样求的：$\displaystyle{\int_l^{r} f(x)\mathrm{d}x}=\frac{(f(l)+f(r))(r-l)}{2}$（在这里， $f(x)=x^{\frac{a}{x}-x}$），所以我们就可以求出 $\displaystyle{\int_0^\infty x^{\frac{a}{x}-x}\mathrm{d}x}$ 的值来了。  
代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
double a;
double f(double x) //函数f(x)
{
	return pow(x,a/x-x);
}
double integral(double l,double r) //积分求值（二分）
{
	if(r-l<=0.0001) return (f(l)+f(r))*(r-l)/2.0;
	else return integral(l,(l+r)/2.0)+integral((l+r)/2.0,r);
}
int main()
{
	scanf("%lf",&a);
	if(a<0) printf("orz\n");
	else printf("%.5lf",integral(0.0000000000000000001,20)); //左区间直接写0的话不行。
	return 0;
}
```
[评测记录](https://www.luogu.com.cn/record/160338428)。
