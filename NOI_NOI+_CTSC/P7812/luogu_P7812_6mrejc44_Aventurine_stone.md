## 1. 题目分析
简单的读完题目，相信经常写模拟退火的人第一想到的就是模拟退火。  
这道题要我们构造的排列，随即交换其中两个数造成的影响也不大，函数具有连续性，可以使用模拟退火。
## 2. 题目做法
先讲一下交换两值时如何快速求出新的排列权值。首先最朴素的思想是交换后从头到尾重新求一遍，这样一次修改时间复杂度便为 $O(n)$。但是经过仔细观察，不难发现交换两个数最多会影响到这两个点及其左右两个点的权值，于是我们便可以将修改操作优化成 $O(1)$ 的，其中注意一下不要重复计算一个点即可。  
更快的修改自然可以允许我们使用更好的参数，但是交上去却只有寥寥几分，我果断放弃用退火交上去直接过的想法。这是一道提交答案题，我们可以将答案在本地跑出来之后再提交，直接得到了 97 分。  
这时在原来的退火上优化已经效果甚微了，我只能手写一个新的枚举，具体是枚举任意两点如果交换后更优则一定交换。当退火跑完一遍，再枚举一遍，直到跑出答案为止，这样便可以得 99 分。  
为什么过不了？因为第三个测试点是一个特殊的构造点，我退火跑了一个晚上都没跑出来。  
具体构造方法，先构造一个初始序列 $1,2,3$，后面的每个数 $x$ 都插入到 $x-1$ 与 $x-2$ 之间，这样可以保证大的数尽量与大的数相乘。  
这样我们便可以完成此题。
## 3. 代码
这里只放退火代码，不放答案代码，大家自己本地算一下就出来了。  

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1010;
inline int read()
{
	int x=0;
	char c=getchar();
	while(c<'0'||c>'9')
		c=getchar();
	while(c>='0'&&c<='9')
		x=(x<<1)+(x<<3)+c-'0',c=getchar();
	return x;
}
int n;
long long a[N],p[N],ans1,ans2[N];
long long now,fu;
double T,dt;
inline double rand(double l,double r)
{
	return (double)rand()/RAND_MAX*(r-l)+l;
}
inline long long ask(int i) 
{
	return p[i]*a[p[i-1]]*a[p[i]]*a[p[i+1]];
}
int x,y,xa,xb,ya,yb;
bool m[N];
inline long long change()
{
	if(x==y)
		return now;
	long long s=now;
	xa=x==1?n:x-1,xb=x==n?1:x+1;
	ya=y==1?n:y-1,yb=y==n?1:y+1;
	m[xa]=m[x]=m[xb]=1;
	s-=ask(xa);
	s-=ask(x);
	s-=ask(xb);
	if(!m[ya])s-=ask(ya);
	if(!m[y])s-=ask(y);
	if(!m[yb])s-=ask(yb);
	swap(p[x],p[y]);
	p[0]=p[n],p[n+1]=p[1];
	s+=ask(xa);
	s+=ask(x);
	s+=ask(xb);
	if(!m[ya])s+=ask(ya);
	if(!m[y])s+=ask(y);
	if(!m[yb])s+=ask(yb);
	m[xa]=m[x]=m[xb]=0;
	if(s>ans1)
	{
		ans1=s;
		for(int i=1;i<=n;i++)
			ans2[i]=p[i];
	}
	return s;
}
long long biao=200495008992328;
void SA()
{
	T=1e15;
	while(T>1e-15)
	{
		x=rand()%n+1,y=rand()%n+1;
		fu=change();
		dt=fu-now;
		if(exp(dt/T)>rand(0,1))
			now=fu;
		else
			swap(p[x],p[y]),p[0]=p[n],p[n+1]=p[1];
		T*=0.999996;
	}
}
void SA2()
{
	T=1e15;
	x=y=1;
	while(T>1e-15)
	{
		fu=change();
		dt=fu-now;
		if(exp(dt/T)>rand(0,1))
			now=fu;
		else
			swap(p[x],p[y]),p[0]=p[n],p[n+1]=p[1];
		T*=0.999996;
		y++;
		if(y>n)
		{
			y=1,x++;
			if(x>n)
				x=1;
		}
	}
}
int main()
{
	n=read();
	for(int i=1;i<=n;i++)
		a[i]=read(),ans2[i]=p[i]=i;
	p[0]=p[n],p[n+1]=p[1];
	for(int i=1;i<=n;i++)
		ans1+=ask(i);
	now=ans1;
	while(ans1<biao)
	{
		SA2();
		SA();
		for(int i=1;i<=n;i++)
			printf("%lld ",ans2[i]);putchar(10);
	}
	for(int i=1;i<=n;i++)
		printf("%lld ",ans2[i]);
	return 0;
}

```
