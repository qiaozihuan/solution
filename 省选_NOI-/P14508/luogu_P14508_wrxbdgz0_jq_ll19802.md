## 前言
结束前十分钟做出来了，惊险 $200$ 分。

## 题意
很好理解，看题就可以了。

[题目链接](https://www.luogu.com.cn/problem/P14508)

## 解法
我们发现如果我们预处理所有左移或右移 $i$ 步的最小花费，我们就可以直接DP求答案。（不懂可以看后面，会解释）

### 转换问题

求 $1 \sim 1000$ 步的最小花费。

注：$1000$ 的意义是最大的 $a_i$，$1000$ 以上的不求是因为不可能一次花费（不限制大小）跳 $1000+$ 步，所有 $1000+$ 步是由多次最小花费组成的。

### 求法
我觉得有点类似dijkstra。

首先定义 $f_i$，表示走 $i$ 步的最小距离，初始化 $f_0 = 0 $，其他设为最大值，每次找 $0 \sim 2000$ 步里未被找过的最小 $f_i$，然后刷新 $i$ 一步能跳到的所有点，刷 $2000$ 次，或者中途发现所有更新的点已被找过，直接退出。

你肯定会问，为什么是 $2000$ 步，之前不是说 $1000$ 步吗？因为有可能这 $1 \sim 1000$ 步的最小值，是由 $1000+ \sim 2001-$ 步转移过来的，还有就是不刷到 $2000$ 步可能会有一些步数刷不到。（读者不懂的话找几个大点的质数当成一次的步数，模拟一下就好了）。

### DP 解释
一些个性质：可能是隐藏位置的 $i$ 的数量，每走一步（这里的一步是指 $f_i$）可能是隐藏位置的 $i$ 的数量，一定变小，且可能是隐藏位置的 $i$ 的数量越小，花费越少（这个很重要，一定要理解，理解前一定要认真读题）。

假设可能是隐藏位置的 $i$ 有 $x$ 个，下一步走了 $j$ 步，那么可以转移到可能是隐藏位置的 $i$ 有 $max(j-1,x-j)$ 个的情况。~~转移方程式略~~。

DP方式用暴力刷表就好了。

注意：若 $f_1$ 不可达到（即为最大值），为无解，输出 $-1$。

### 时间复杂度
$O(T(n^2+nm))$ 有较大常数，预处理可以堆优化减小常数。

## 代码

```cpp
#include<bits/stdc++.h>
#define sc(x) scanf("%lld",&x)
using namespace std;
long long tid,t,n,id,m,f[2005],a[2005],w[2005],da[12005],b,bb,c,d,e,zz[12005],pg;
bool q[2005],dd;

int main()
{
	sc(tid);sc(t);
	while(t--)
	{
		sc(n);sc(m);
		for(int i=1;i<=m;i++)sc(a[i]);
		for(int i=1;i<=m;i++)sc(w[i]);
		pg=a[1];
		/*for(int i=1;i<=m;i++)pg=__gcd(pg,a[i]);
		dd=true;
		if(pg!=1)dd=false;
		if(!dd)
		{
			cout<<-1<<endl;
			continue;
		}*/
		for(int i=0;i<=2000;i++)
		f[i]=-1,q[i]=true;
		f[0]=0;
		for(int i=0;i<=2000;i++)
		{
			b=10000000000000000,bb=0;
			for(int j=0;j<=2000;j++)
			{
				if(f[j]!=-1)
				{
					if(f[j]<b&&q[j])b=f[j],bb=j;
				}
			}
			if(b==10000000000000000)
			{
				break;
			}
			b=bb;
			q[b]=false;
			for(int j=1;j<=m;j++)
			{
				c=b+a[j];
				if(c<=2000)
				{
					if(f[c]==-1)
						f[c]=f[b]+w[j];
					else
						f[c]=min(f[c],f[b]+w[j]);
				}
				c=b-a[j];
				if(c>=0)
				{
					if(f[c]==-1)
						f[c]=f[b]+w[j];
					else 
						f[c]=min(f[c],f[b]+w[j]);
				}
			}
		}
		dd=true;
		for(int i=0;i<=1000;i++)
		{
			if(f[i]==-1)dd=false;
		}
		if(!dd)
		{
			printf("-1\n");
			continue;
		}
		for(int i=0;i<=n;i++)
		zz[i]=1000000000000000000;
		zz[n-1]=0;
		b=0;
		for(int i=n-1;i>=1;i--)
		{
			for(int j=1;j<=1000;j++)
			{
				if(j<=i)
				{
					b=max(j-1,i-j);
					zz[b]=min(zz[b],zz[i]+f[j]);
				}
			}
		}
		printf("%lld\n",zz[0]);
	}
	return 0;
}
```
