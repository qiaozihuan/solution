场上秒完看一眼题解区发现没有大佬和我一个解法，遂一发题解。

## 思路

首先第一步和题解区大佬一样，把解的个数变成这个式子：

$$\sum_{x=0}^{\lfloor \frac{c}{a} \rfloor}\lfloor \frac{c-ax}{b} \rfloor +1
$$

一眼类欧。

然后题解区的大佬们就开始加 $x$，但是作为蒟蒻的我是永远想不到的（我还是太菜了），于是我用了一个新奇的方法。

由于类欧的几个参数是不能有负数的，所以现在要做的是将 $x$ 的系数 $-a$ 转正。

令 $v= \lfloor \frac{c}{a} \rfloor$。

由 $x,y \in \mathbb N$ 得 $c-ax \ge 0$，即 $x \in [0,v]$。

因为本题求的是非负整数解的个数，所以 $x$ 的取值与解无关。

所以我们再令 $x'=v-x$，同样的 $x' \in [0,v]$，于是 我们就可以把解的个数变成这样：

$$ \sum_{x'=0}^{\lfloor \frac{c}{a} \rfloor} \lfloor  \frac{c-a(v-x')}{b} \rfloor+1$$

将 $1$ 代入式子中，整理得：

$$ \sum_{x'=0}^{\lfloor \frac{c}{a} \rfloor} \lfloor  \frac{ax'+c+b-av}{b} \rfloor$$

剩下就是裸类欧了，套板子即可。

警示后人：本题不需要取模（我当成类欧基本操作取模卡了十分钟）。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ac (a/c)
#define bc (b/c)
#define gs(n) n*(n+1)/2
int f(int a,int b,int c,int n)
{
	if(a==0)return bc*(n+1);
	if(n==0)return bc;
	if(a>=c||b>=c)
	{
		int sum=f(a%c,b%c,c,n);
		sum=(sum+gs(n)*ac+(n+1)*bc);
		return sum;
	}
	int m=(a*n+b)/c;
	int sum=f(c,c-b-1,a,m-1);
	return (n*m-sum);
}
signed main()
{
	int a,b,c;cin>>a>>b>>c;
	int v=c/a;
	int res=f(a,c+b-a*v,b,v);
	cout<<res;
	return 0;
}
