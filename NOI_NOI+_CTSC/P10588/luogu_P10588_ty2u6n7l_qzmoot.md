## 题解：P10588 「ALFR Round 2」D 超立方体
### 前言
先膜拜神鱼的思路，但是神鱼的题解实在是太抽象了……感觉很难看懂（反正我和同机房的大佬看了一下午）。于是我在得到神鱼被搬运的允许后，写下了这篇题解。
### 题目描述
给你 $n$ 个数，要求你进行 $m$ 个操作，每次操作可以选择一个数异或 $1$。求最后前 $l$ 个数是 $1$ 其余全是 $0$ 的操作方案数量。
### 题目分析
构造出生成函数 $F(x)=\sum_i^{\infty}f_i x^i$。其中系数 $f_i$ 表示 $i=m$ 时的答案。

接着来求 $f_m$。若考虑每个操作的顺序，则方案数为 $m!$。那么再把每个操作不考虑顺序，则将这些操作的阶乘从答案里除掉。

又因为前 $l$ 项全部变成了 $1$ 说明操作次数为奇数，否则为偶数。注意**此时注意操作次数都为奇数与都为偶数的两个集合是分开来看的，所以最后要用乘法原理乘起来。**

即为 $m!x^m(\sum_{i=0}\frac{x^{2i +1}}{(2i+1)!})^l(\sum_{i=0}\frac{x^{2i}}{2i!})^{n-l}$。

后面两个式子化成 $\sinh^lx\times\cosh^{n-l}x$ 后进一步化简成限制式。

即 $m!x^m(\frac{e^x-e^{-x}}{2})^l(\frac{e^x+e^{-x}}{2})^{n-l}$。

最后得到 $(2e)^{-n}m!x^m(e^{2x}-1)^l(e^{2x}+1)^{n-l}$。

然后考虑如何进一步化简式子，令函数 $G(x)=(x-1)^l(x+1)^{n-l}$。

因为这个函数是微分有限的，所以我们可以构造出微分方程。

于是我便选择解出导数来构造方程。

$G'(x)=l(x-1)^{l-1}(x+1)^{n-l}+(x-1)^l(n-l)(x+1)^{n-l-1}$

$G'(x)=(x-1)^{l-1}(x+1)^{n-l-1}(lx+l+nx-lx-n+l)$

$G'(x)=(x-1)^{l-1}(x+1)^{n-l-1}(nx+2l-n)$

接下来就不难列出式子：$(x+1)(x-1)G'(x)=(nx+2l-n)G(x)$。

令序列 $g$ 表示 $G(x)$ 函数中的系数，则我们可以从微分方程中得到递推式：$(i-1)g_{i-1}-(i+1)g_{i+1}=(2l-n)g_i+ng_{i-1}$。那么为什么其中可以和 $g$ 联系上呢？因为系数中多带一个 $x$ 所以原本与 $x_i$ 对应的 $g_i$ 就向后移位，系数就变成了 $g_{i-1}$。因为两式子相等，自然说明每一项的系数都相等。

那么答案式可以进一步化简：$(2e)^{-n}x^mm!G(e^{2x})$。

展开 $G(x)$：$(2e)^{-n}x^mm!\sum_{i=0}^ng_ie^{2ix}$。

将 $e^{-n}$ 移入求和：$2^{-n}x^mm!\sum_{i=0}^ng_ie^{(2i-n)x}$。

由于 $e^{ax}=\sum_{i=0}^\infty \frac{(ax)^i}{i!}$。

又因为我们要求的式子是第 $m$ 项，所以式子为：$2^{-n}\sum_{i=0}^ng_i(2i-n)^m$。接着只用递推来求每个系数来求就行。
### CODE
我发现整个题解区没有一个代码是可以运行的，于是我便贴上我丑陋的代码。
```cpp
#include <bits/stdc++.h>
#define int unsigned long long 
using namespace std;
template<typename T>
inline void rd(T& x)
{
	x=0;
	int f=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')f=-1;ch=getchar();}
	while(isdigit(ch))x=x*10+ch-48,ch=getchar();
	x*=f;
}
template<typename T,typename ...Args>
inline void rd(T& x,Args& ...args)
{
	rd(x),rd(args...);
}
template<typename T>
void wr(T x)
{
	if(x<0)
		putchar('-'),x=-x;
	if(x<=9)
		putchar(x+48);
	else
		wr(x/10),putchar(x%10+48); 
}
template<typename T>
void wrln(T x)
{
	wr(x),putchar('\n');
}
template<typename T>
void wrts(T x)
{
	wr(x),putchar(' ');
}
constexpr int inv2=499122177,mod=998244353;
int T;
int n,m,l;
int ans;
int qpow(int a,int b)
{
	if(a<0)
	{
		cout<<"1111111111111111111";
		exit(0);
	}
	int res=1;
	while(b)
	{
		if(b&1)
			res=res*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
/*
1
3 3 1

*/
signed main()
{
	rd(T);
	while(T--)
	{
		rd(n,m,l);
		int gi2=0,gi1=l&1?mod-1:1,gi;
		ans=gi1*qpow(mod-n,m)%mod;
		for(int i=1;i<=n;i++)
		{
			gi=((i-2+mod-n)*gi2%mod+(n+mod-l*2)*gi1%mod)%mod*qpow(i,mod-2)%mod;
			//wrts(gi2),wrts(gi1),wrln(gi);
			ans=(ans+gi%mod*qpow(2*i+mod-n,m)%mod)%mod;
			gi2=gi1,gi1=gi;
		}
		ans=ans*qpow(inv2,n)%mod;
		wrln(ans);
	}
	return 0;
}
```
