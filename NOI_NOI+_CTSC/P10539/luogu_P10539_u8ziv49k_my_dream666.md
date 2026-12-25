## 前言

[题目传送门](https://www.luogu.com.cn/problem/P10539)。

[前置题目传送门](https://www.luogu.com.cn/problem/P9165)。

可以根据前置题目加上神奇脑洞直接秒掉。

建议做出前置题目后再来做此题。

此题解对 [这个](https://www.luogu.com.cn/article/c5jmym72) 进行补充（因为他写得太简练了，不一定能看懂，而且此题还有一些细节问题）。

## 题意简述

给你一个数 $X$，你构造一棵 $n$ 个点的无向无权树（$n$ 自己定），然后系统对你的边至多删除 $\left\lfloor\dfrac{n-2}{2}\right\rfloor$ 条，再给你剩下的边，让你还原出 $X$。

$2\le n\le 5\times 10^3$，$1\le X\le 10^{18}$。

:::info[关于题目]

以上说的是交互流程，实际上应该是通信，不然直接把 $X$ 存本地就行了。

:::

## 做法

没有边权，如果表示 $X$ 呢？

我们可以定一个质数 $P$，将 $P+1\sim n$ 向 $1\sim P$ 连边，连边的规则是：如果 $i\to j$，代表 $f(i)\equiv j\pmod P$。

所以我们可以传入 $n-P$ 个 $i$，至多被删除 $\left\lfloor\dfrac{n-2}{2}\right\rfloor$ 个，还剩好多个。

然后我们剩下的就是构造 $f(x)$ 了，我们将 $X$ 按 $10$ 进制分解，得到一个序列，这作为多项式系数。

具体步骤是：我们读入 $X$ 并构造系数，求出 $f(i),i\in[P+1,n]$，连边并返回。读入边集后提取 $18$ 对值 $(i,f(i))$，再用拉格朗日插值还原出系数，这样就得到了确定性做法！

为了保证是一棵树，只需 $i\to i+1,i\in[1,P-1]$ 即可。

我令 $P=1009$，$n=5000$，代码会有点小细节。

:::warning[注意]{open}

我令 $f(x)$ 一共有 $18$ 项，但是如果 $X$ 不足 $10^{18}$，而且用了 $18$ 个来插值，这会导致错误，因为得到的不是我们原来次数的多项式。

我们还原时也不知道它的项数，因此需要想办法。

可以令 $f(x)$ 恒为 $18$ 项，如果不足的，用 $10$ 来补，这样得到的最终序列也可以区分是否是 $X$ 的位数（$10$ 进制分解下 $X$ 的每一位都小于 $10$）。

:::

注意按题目要求对边排序，时间复杂度为 $\mathcal O(nm)$，$m=18$。

这个做法完全可以处理 $X,n$ 都比较大的情况，我们不止可以用 $10$ 进制分解，$100$ 进制这些都是可以的（只需要保证小于 $P$，不然无法判断原来的系数是 $P$ 的多少倍）。 

:::info[code]

```cpp
#include<cstdio>
#include<vector>
#include<utility>
#include<algorithm>
#include "P10539.h"
# define F first
# define S second
# define pii pair <int,int>
using namespace std;
typedef long long LL;
const int N=5e3;
const int M=18;
const int mod=1009;

int num[M+10],f[M+10],g[M+10],inv[N+10],ans[M+10];
bool book[N+10];

// LL setN(int n);

vector <pii> Alice()
{
    vector <pii> a;
    int cnt=0;
    LL x=setN(N);
    for(int i=0;i<M;i++) num[i]=10;
    while(x)
    {
        num[cnt++]=x%10;
        x/=10;
    }
    for(int i=2;i<=mod;i++) a.push_back({i-1,i});
    int y,sum;
    for(int i=mod+1;i<=N;i++)
    {
        y=1;  sum=0;
        for(int j=0;j<M;j++)
        {
            sum=(1llu*num[j]*y+sum)%mod;
            y=1llu*y*i%mod;
        }
        if(!sum) sum=mod;
        a.push_back({sum,i});
    }
    sort(a.begin(),a.end());
    return a;
}

int quick(int x)
{
    int b=mod-2,ans=1;
    while(b)
    {
        if(b&1) ans=1llu*ans*x%mod;
        x=1llu*x*x%mod;
        b>>=1;
    }
    return ans;
}

LL Lagrange(vector <pii> &a)
{
    f[0]=1; 
    for(int i=1;i<=N;i++) inv[i]=quick(mod-i%mod);
    for(int i=0;i<M;i++)
    {
        for(int j=M;j>=1;j--)
            f[j]=(1llu*(mod-a[i].F%mod)*f[j]+f[j-1])%mod;
        f[0]=1llu*(mod-a[i].F%mod)*f[0]%mod;
    }
    
    int x,sum;
    for(int i=0;i<M;i++)
    {
        g[0]=1llu*f[0]*inv[a[i].F]%mod;
        for(int j=1;j<M;j++) g[j]=1llu*(mod+f[j]-g[j-1])*inv[a[i].F]%mod;
        x=1;  sum=0;
        for(int j=0;j<M;j++)
        {
            sum=(1llu*x*g[j]+sum)%mod;
            x=1llu*x*a[i].F%mod;
        }
        sum=1llu*quick(sum)*a[i].S%mod;
        for(int j=0;j<M;j++) ans[j]=(1llu*g[j]*sum+ans[j])%mod;
    }
    LL y=1,res=0;
    for(int i=0;i<M;i++)
    {
        if(ans[i]>=10) break;
        res+=ans[i]*y;
        y*=10;
    }
    return res;
}

LL Bob(vector <pii> a)
{
    int cnt=0;
    vector <pii> b;
    for(const auto &i:a)
    {
        if(i.S>mod)
        {
            if(!(i.S%mod)) continue;
            if(book[i.F]) continue;
            b.push_back({i.S,i.F});
            book[i.F]=true;
            cnt++;
            if(cnt==M) break;
        }
    }
    return Lagrange(b);
}
```

:::

## 后记

参考资料：

[P10539 Solution](https://www.luogu.com.cn/article/c5jmym72)。
