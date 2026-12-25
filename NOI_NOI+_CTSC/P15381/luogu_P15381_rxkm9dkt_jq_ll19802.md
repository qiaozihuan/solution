## 前言

结论题~~感觉打表能过~~。

手玩一下有助于推结论。

图丑，马蜂独特，勿怪。

## 题意

见[题目](https://www.luogu.com.cn/problem/P15381)

## 结论

设 $ f(i) $ 为 $ y=i $ 时的方案数。

当 $ (x+y+n+1) \bmod 2 = 1 $ 时，

$$ 
f(x) = 0 
$$

用曼哈顿距离的奇偶易证，笔者做题时用的黑白染色。

当 $ x = 1 $ 时（不化简是为了让读者更易看懂），

$$ 
f(y) = \begin{cases} 
y=2 , 2^{(n-2)/2}\\
3 \le y < n ,2^{(y-3+(n-y-2)/2)}+2^{(y-3+(n-y)/2)}\\
y = n , 2^{y-2};
  \end{cases}
$$

当 $ x = 2 $ 时，

$$ 
f(y) = \begin{cases} 
y=1 , 2^{(n-2)/2}\\
y=2 , 2^{(n-1)/2}\\
3 \le y < n ,2^{(y-2+(n-y+1)/2)}\\
  \end{cases}
$$

当 $ x = 3 $ 时，

$$ 
f(y) = \begin{cases} 
y=1 , 2^{(n-1)/2}\\
y=2 , 2^{(n-4)/2}\\
3 \le y < n ,2^{(y-3+(n-y-2)/2)}+2^{(y-3+(n-y)/2)}\\
y = n , 2^{y-2};
  \end{cases}
$$

## 证明

手玩后，注意到

$1.$ 前 $ y-1 $ 列不会从第二行往右走，即只会从第一行或第三行往右走，图示（无法前往第 $y$ 列或无法走过所有网格）

![p1.png](https://cdn.luogu.com.cn/upload/image_hosting/2n8j4kyh.webp)

且从第一行或第三行走向第二行时，我们需要将剩余两行前面未走完的方格走完。图示：

![p1.png](https://cdn.luogu.com.cn/upload/image_hosting/kkcnu2sb.webp)

注意到，每列第一行的可以往下一列的第一行或第三行转移。第三行也一样。



$2.$ 对于后 $ n-y-1 $ 列，我们会有这样的行走轨迹图示（重点在黄格，上凸或下凸）：

![p1.png](https://cdn.luogu.com.cn/upload/image_hosting/tha2mfoo.webp)

注意到每两列选择一次上凸或下凸。

然后 $ 1 $ 就是结论中 $y - a$ 的指数，$ 2 $ 就是有 $ /2 $ 的指数。

然后手玩一下推 $ y \le 2 $ 的结论和第 $ y $ 列的转移就好。

每次答案计算都是 $O(1)$ 的，预处理 $2$ 的幂是 $O(n)$ 的，总时间复杂度 $O(T+n)$，注意输入方式。

### 提醒

~~为什么有呢？好难猜啊。~~

$1.$ 记得特判 $ y \le 2 $ 且 $ y = n  $ 的情况。

## 代码
```cpp line-numbers
#include <bits/stdc++.h>
#define sc(x) scanf("%lld",&x)
#define int long long
using namespace std;
int t,n,x,y,da,daan,m[2000005];
const int mod=998244353;
signed main() 
{
	sc(t);
	m[0]=1;
	for(int i=1;i<=2000000;i++)m[i]=m[i-1]*2%mod;
	da=0;
	while(t--)
	{
		sc(n);sc(x);sc(y);
		daan=0;
		if(x==1)
		{
			if(y==2)
			{
				daan=(n-2)/2;
				daan=m[daan];
			}
			else
			{
				if(y==n)daan=m[y-2];
				else daan=(m[y-3+(n-y-2)/2]+m[y-3+(n-y)/2])%mod;
			}
		}
		if(x==2)
		{
			if(y==1)
			{
				daan=(n-2)/2;
				daan=m[daan];
			}
			if(y==2)
			{
				daan=(n-1)/2;
				daan=m[daan];
			}
			if(y>=3)
			{
				daan=m[y-2+(n-y+1)/2];
			}
		}
		if(x==3)
		{
			if(y==2||y==1)
			{
				if(n==2)daan=0;
				else if(y==1)daan=(n-1)/2;
				else daan=(n-4)/2;
				daan=m[daan];
			}
			else
			{
				if(y==n)daan=m[y-2];
				else daan=(m[y-3+(n-y-2)/2]+m[y-3+(n-y)/2])%mod;
			}
		}
		if(n==1)
		{
			daan=1;
		}
		if((x+y+n+1)%2==1)daan=0;
		da=da^daan; 
	}
	cout<<da<<endl;
    return 0;
}

```
