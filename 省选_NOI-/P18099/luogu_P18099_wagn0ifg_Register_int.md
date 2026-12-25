到底是谁在第一眼想到简单做法（恼）

看到要求连续三个不同，其实容易联想到 Fib 进制，即从低到高第 $i$ 位为 $\text{Fib}_i$。Fib 进制的性质是不会有两个相邻的 $1$，所以我们得到要传递的数的 Fib 表示后，将所有位翻转再做 $\bmod 2$ 的前缀和即可，这样可以达到编码长度的理论下界 $n\log_{\varphi}2+\mathcal{O}(1)\approx1.44042n+\mathcal{O}(1)$。

这个做法的问题是复杂度太高了，但是题面限制 $1.5n$ 本来就比较松，所以可以考虑分一下块一块一块传，浪费一点 bit 无所谓。将原序列分为 $126$ 位一块传 $182$ 位，每一块最前面补一个 1，再整体异或一下上一块末尾的那一位，保证相邻两块互不干扰即可。这样就能做到 $\mathcal{O}(n)$ 地进行编码、解码，序列长度大概是 $n\frac{183}{126}+\mathcal{O}(1)\approx1.45238n+\mathcal{O}(1)$。

代码是队友写的，可能跟我胡的在细节上有区别。

:::info[Code]
```cpp
#include<cstdio>
#include<cstdlib>
#include<cstring>
#include<iostream>
#include<algorithm>
#include<cmath>
#include<vector>
using namespace std;
const int B0=126,B1=182,N=1000000;
__int128 f[B1];
char s[N];
int t[N],m,a[B1];
void work(int x)
{
	t[m]=t[m-1]^x;
	m++;
}
int main()
{
	int i,T,r,n,j;
	__int128 x;
	f[0]=1;
	f[1]=2;
	for (i=2;i<B1;i++) f[i]=f[i-1]+f[i-2];
	for (scanf("%d%d",&T,&r);T;T--)
	{
		scanf("%d%s",&n,s);
		t[0]=s[0]-'0';
		m=1;
		if (r==1)
		{
			s[n]='1';
			for (i=1;i<=n-B0;i+=B0)
			{
				x=0;
				for (j=0;j<B0;j++) x+=__int128(s[i+j]-'0')<<j;
				for (j=B1-1;j>=0;j--) if (x<f[j]) a[j]=1;
				else
				{
					x-=f[j];
					a[j]=0;
				}
				for (j=0;j<B1;j++) work(a[j]);
				work(1);
			}
			x=0;
			for (j=0;j<=n-i;j++) x+=__int128(s[i+j]-'0')<<j;
			for (j=B1-1;j>=0;j--) if (x<f[j]) a[j]=1;
			else
			{
				x-=f[j];
				a[j]=0;
			}
			for (i=B1-1;a[i];i--);
			n=i;
			for (i=0;i<n;i++) work(a[i]);
		}
		else
		{
			s[n]=s[n-1];
			for (i=0;i<n;i+=B1+1)
			{
				x=0;
				for (j=0;j<B1&&i+j<n;j++) if (s[i+j]==s[i+j+1]) x+=f[j];
				for (j=0;j<B0;j++) t[m++]=x>>j&1;
			}
			for (m--;!t[m];m--);
		}
		printf("%d\n",m);
		fflush(stdout);
		for (i=0;i<m;i++) printf("%d",t[i]);
		printf("\n");
		fflush(stdout);
	}
	return 0;
}
```
:::
