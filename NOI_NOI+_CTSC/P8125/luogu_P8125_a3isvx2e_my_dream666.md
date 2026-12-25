## 前言

一道思维题，每一步都需要一些的思考才能得出，[题目传送门](https://www.luogu.com.cn/problem/P8125)。

## 做法

若 $t_i\le T$ 则称为关键点，否则则为一般点。

关键点之前肯定不会放隔板，放在关键点与一般点之间一定可行。

首先考虑没有隔板的情况，求出每个一般点的 $pre_i$，表示最早感染它，且离它最近的一个关键点，如果 $t_i>T$，令 $t_i\gets T+1$。

如果是关键点，令 $pre_i=i-1$；否则，就是满足 $t_i-t_j\le i-j$ 最近的点。

考虑求出 $pre_i$，从 $j=i-1$ 暴力往左跳，如果 $t_i-t_j> i-j$，说明 $pre_j+1\sim j$ 这个区间都不满足。因为如果 $x\in [pre_j+1,j]$ 能满足，说明时间更早，$pre_j$ 应该是 $x$ 才对。

因此直接跳到 $pre_j$ 继续判断即可。这个过程和并查集链覆盖一模一样，每个点只会被更新，跳过一次，因此时间复杂度是严格 $\mathcal O(n)$。

---

接下来的操作非常巧妙。

**将 $[pre_i,i]$ 视为一个区间，那么这些区间要么不交，要么包含。**

根据上面求 $pre_i$ 的过程，跳过的都是一整段 $[pre_j,j]$，因此容易得证。

将每个区间视为一个节点（代表的其实是 $i$），向最小的、包含它的区间连父亲边，这样形成一个森林。

这时再考虑隔板的作用，如果隔板放在 $[pre_i,i]$ 中间，那么 $i$ 一定不会被感染，包含 $[pre_i,i]$ 的区间也不会被感染。**因此受隔板影响的，只有它到根节点的链。**

需要隔板尽可能影响多的点，即深度大的点更优。因此长链剖分呼之欲出，找出所有长链，在前 $d$ 大里面放隔板即可。

实现中无需显式建树。在求 $pre_i$ 的过程中，令该节点为 $x$，被跳过的区间的父节点就是 $x$，$x$ 的子节点也仅是被跳过的点，并且过程是自下往上的，直接 DP 转移即可。

时间复杂度为 $\mathcal O(n)$，排序可以用桶排，代码极短。

:::info[code]

```cpp
#include<cstdio>
#include<algorithm>
using namespace std;
const int N=2e6+10;

int t[N],pre[N],f[N],tong[N],ans;

void read(){}
template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;  char ch=getchar_unlocked();
    while(ch<'0'||ch>'9') ch=getchar_unlocked();
    while(ch>='0'&&ch<='9') {x=x*10+ch-'0';  ch=getchar_unlocked();}
    read(args...);
}

int main()
{
    int n,d,T,p,lst;  read(n,d,T);  t[0]=-0x3f3f3f3f;
    for(int i=1;i<=n;i++) read(t[i]);
    for(int i=1;i<=n;i++)
    {
        if(t[i]<=T) {ans++,pre[i]=i-1;  continue;}
        t[i]=T+1;
        for(p=i-1,lst=i;t[i]-t[p]<=i-p;p=pre[p])
            if(f[lst]<f[p]) lst=p;
        pre[i]=p;  f[i]=f[lst];  f[lst]=0;  f[i]+=(bool)p;
    }
    for(int i=1;i<=n;i++) tong[f[i]]++;
    d=n-d;
    for(int i=0;i<=n;i++)
    {
        if(tong[i]>=d) {ans+=d*i; break;}
        else ans+=tong[i]*i,d-=tong[i];
    }
    printf("%d\n",ans);
    return 0;
}
```
:::

## 后记

参考资料：[Wxb 的题解](https://www.luogu.com.cn/article/ntq9qt56)。
