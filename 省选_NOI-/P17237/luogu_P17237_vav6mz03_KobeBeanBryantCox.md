# P17237 『STA - R10』介电常数 题解

第一次做这种题，感觉是好题。

[题目传送门](https://www.luogu.com.cn/problem/P17237)。

## 题意

要求：

- 使用三角函数和加法实现乘法。
- 使用三角函数和乘法实现加法。

数的值域为 $[0.09,0.1]$。

## 思路

### $A\times B$

我们假设 $a=\sin x,b=\sin y$，这里我们可以通过 $\arcsin$ 获得 $x,y$。

考虑计算 $\cos(x-y)-\cos(x+y)$，可以得到 $2\sin x\sin y$，即是 $2ab$。

如何实现减法？我们把 $x-y$ 视作 $x+(-y)$，那么现在要实现取相反数。注意到 $\arcsin(\sin(x+\pi))=-x$，那么这一部分我们就解决了。

再来讲如何 $\div 2$。我们假设对 $k$ 除以二。先取 $k$ 的倒数 $\dfrac 1k$，然后进行 $\dfrac 1k+\dfrac 1k$，得到 $\dfrac 2k$，再取回倒数即可获得 $\dfrac k2$。

这里要考虑如何取倒数。注意到 $\cot(\arctan(x))=x^{-1}$。

因此我们解决了这个问题。

### $A+B$

你考虑：

$$\begin{aligned}
a+b&=\dfrac{a+b}{ab}\cdot ab\\
&=\left(\dfrac{c^2-(c-a)(c-b)}{cab}+\dfrac1c\right)ab\\
\end{aligned}$$

这里 $c$ 是常数。

我们需要实现取某个数的倒数，上文讲过了不再赘述。

我们发现所有涉及加法的操作仅是一个变量加一个常数，因此这里仅需要实现一个变量加一个常数。这个比变量加变量好实现多了，具体的，你注意到：

- $c-x=\dfrac{2c}\pi\arcsin(\cos(\dfrac \pi{2c}x))$。
- $c+x=\dfrac{2c}\pi\arccos(-\sin(\dfrac\pi{2c}x))$。

值得注意的是这里要取一个相反数，别被上文带偏了，这里是可以乘法的，直接乘 $-1$ 即可。

然后常数 $c$，为了满足反三角函数的值正确，取 $c=0.08$ 是合适的。

就真的做完了，操作次数完全不用卡就能轻松在限制之内。

## AC 代码

第一次写这种题，代码比较丑，不过你们估计也用不着代码来着。

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
int cnt=2;
ostringstream fout;
/******* init *******/
int getc(double x){fout<<"0 "<<fixed<<setprecision(12)<<x<<"\n";return ++cnt;}
int add(int x,int y){fout<<"1 "<<x<<" "<<y<<"\n";return ++cnt;}
int mul(int x,int y){fout<<"2 "<<x<<" "<<y<<"\n";return ++cnt;}
int func(int x,string f){fout<<"3 "<<x<<" "<<f<<"\n";return ++cnt;}
/********  1  *******/
int oppo1(int id){return mul(getc(-1),id);}
int cadd(int x,double c){return mul(getc(2*c/acos(-1)),func(oppo1(func(mul(x,getc(acos(-1)/(2*c))),"sin")),"acos"));}
int cminus(int x,double c){return mul(getc(2*c/acos(-1)),func(func(mul(x,getc(acos(-1)/(2*c))),"cos"),"asin"));}
/********  2  *******/
int inverse(int id){return func(func(id,"atan"),"cot");}
int div2(int id){int p=inverse(id);return inverse(add(p,p));}
int oppo2(int x){return func(func(add(x,getc(acos(-1))),"sin"),"asin");}
int main()
{
	int t;cin>>t;
	if(t==1)mul(mul(1,2),cadd(mul(cminus(mul(cminus(1,0.08),cminus(2,0.08)),0.0064),mul(mul(inverse(1),inverse(2)),getc(12.5))),12.5));
	else
	{
		int x=func(1,"asin"),y=func(2,"asin");
		div2(add(func(add(x,oppo2(y)),"cos"),oppo2(func(add(x,y),"cos"))));
	}
	cout<<cnt-2<<"\n"<<fout.str();
	return 0;
}
```
