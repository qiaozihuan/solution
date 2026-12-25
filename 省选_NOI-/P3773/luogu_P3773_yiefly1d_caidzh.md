~~讲真挺水的~~

首先你需要会$\text{Lucas}$定理，不过不会也没关系，下面我们介绍一下$\text{Lucas}$定理：

$$\dbinom{n}{m}=\dbinom{n/p}{m/p}\dbinom{n\mod{p}}{m\mod{p}}\pmod{p}$$

其中模数$p$是质数

这个定理有什么用呢？比如我们要计算组合数的时候，如果模数$p$非常小，显然这样我们就无法预处理阶乘逆元直接利用定义去算了，但是通过$\text{Lucas}$定理就可以进行计算

当然还可以拿来做这个题

因为模数是$2$，所以注意到$\text{Lucas}$定理中我们相当于对组合数中的$n$与$m$进行了二进制分拆，又因为：

$$\dbinom{0}{0}=1,\dbinom{1}{0}=1,\dbinom{0}{1}=0,\dbinom{1}{1}=1$$

这说明了一个重要的性质，如果题中的$a_{b_{i-1}}$存在某一位为$0$，而在这一位上$a_{b_i}$为$1$，那么$\dbinom{a_{b_{i-1}}}{a_{b_i}}$为偶数，否则为奇数

更加简便的说法就是，如果$\dbinom{a_{b_{i-1}}}{a_{b_i}}$是奇数，$a_{b_i}$是$a_{b_{i-1}}$的在二进制意义下的子集

题目要求的合法序列要求了这些组合数全是奇数，因此合法序列中相邻的$a$，后面的那个必是前面的子集

注意到序列中数的范围非常小，且没有重复数字，所以显然可以设计出一个动态规划做法，我们定义$f_i$为以第$i$个位置为**开头**的合法序列个数，从序列结尾处倒着往前$dp$，转移通过扫$a_i$的子集来完成，复杂度$O(3^{18})$
```cpp
#include<bits/stdc++.h>
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
const int maxn=250010,mod=1e9+7;
int n,a[maxn],f[maxn],pos[maxn],ans;
int main()
{
	n=read();
	for(int i=1;i<=n;i++)a[i]=read(),pos[a[i]]=i;
	for(int i=n;i>=1;i--){
		f[i]=1;
		for(int j=a[i];j;j=(j-1)&a[i])
			if(pos[j]>i)f[i]=(f[i]+f[pos[j]])%mod;
	}int ans=(-n+mod)%mod;
	for(int i=1;i<=n;i++)ans=(ans+f[i])%mod;
	cout<<ans;return 0;
}
```
