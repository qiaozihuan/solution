## [[ROI 2024] 小推车 (Day 1)](https://www.luogu.com.cn/problem/P11114)

## 日志

2025.12.19 初稿
## 前言
本文含有危险动作，请勿模仿。

## 题意

你开着大运创人，你有 $m$ 个瓶子，每个瓶子可以收集同种掉落物，掉落物共有 $k$ 种，有 $n$ 个人带着各自的掉落物在马路上，你可以创飞一个人并将其掉落物收集，现在 $0$ 和 $n+1$ 都有可能有垃圾站，可以清理一瓶**满的**掉落物，问从 $0$ 创飞所有人并到达 $n+1$ 的最小步数。

## 思路

~~看完题感觉被大运创飞了，然后一看题解要做大运创飞顾客爽！！！~~

如果把自己代入到大运上，那么每遇到一个人就看看**总共**要开几瓶空瓶，当然，我们发现每次都是创完一堆人再回去清空，所以可以枚举最后创的人来 $dp$，创飞前面后去一个补给站清空然后**直接到下一个位置**开始连创。

那我们先来预处理一些东西：

1. 我们需要知道前 $i$ 个乘客要开几瓶空瓶。
2. 我们需要知道给前 $i$ 个乘客服务完可以清空几瓶。（包括原来空的）
3. 我们需要知道从第 $i$ 个顾客跑到补给站并回到 $i+1$ 个顾客的最短步数。

这些值我们分别记作 $need_{i}$、$empty_{i}$、$dis_{i}$。则我们的 $dp$ 式子为：
$$
\begin{cases}
dp_{i}=\min_{j=1}^{i-1} dp_{j}+dis_{j}+[i-(j+1)]\\
need_{i}\le need_{j}+empty_{j}
\end{cases}
$$
下面的条件是指现在的可开空瓶数是否可以一路创过去而不需清空。

观察发现，上述值都可以简单预处理，这里简单介绍一下：

> 假设 $num_{i}$ 表示第 $i$ 种饮料被装了 $num_{i}$ 次，则其如果 $num_{i} \equiv 0 \pmod p$ 的话说明已经满了，下一次需要开一瓶新的，并且这瓶可以清空，注意 $num$ 要再其他预处理数组更新后再更新，主要是因为 $p=1$ 的情况。
>
> $need_{i}=need_{i-1}+[num_{a_{i}} \equiv 0 \pmod p]$
>
> $empty_{i}=empty_{i-1}+[num_{a_{i}} \equiv n-1 \pmod p]-[num_{a_{i}} \equiv 0 \pmod p]$ 
>
> $dis_{i}=\min(2\cdot (n-i)+1,2\cdot i +1)$，这是 $c=3$ 的情况，其他的同理。

然后我们发现 $need_i$ 和 $need_i+empty_i$ 单调递增，则可以单调队列优化。

时间复杂度 $\mathcal{O}(n)$。

## 细节处理及实现

~~我写了半天还要写细节~~这题还有细节？各位直接看代码注释理解吧。

## 代码

```cpp
#include <bits/stdc++.h>
#define debug(a) cout<<#a<<"="<<a<<"\n";
#define rep(i,a,b) for(int i=a;i<=b;++i)
using namespace std;
const long long N=1e6+7;
long long n,m,k,p,c,a[N],b[N],dp[N],ned[N],emp[N],dis[N],q[N],l,r;
signed main(){
    cin>>n>>m>>k>>p>>c;
    emp[0]=m;
    dis[0]=1;
    rep(i,1,n){
        cin>>a[i];
        ned[i]=ned[i-1];
        emp[i]=emp[i-1];
        if(b[a[i]]%p==0) ned[i]++,emp[i]--;
        if(b[a[i]]%p==p-1) emp[i]++;
        if(c==1) dis[i]=2*(n-i)+1;
        if(c==2) dis[i]=2*i+1;
        if(c==3) dis[i]=min(2*i+1ll,2*(n-i)+1);
        b[a[i]]++;
    }
    l=1,r=0;
    q[++r]=0;
    rep(i,1,n){
        while(l<=r&&ned[q[l]]+emp[q[l]]<ned[i]) l++;
        dp[i]=dp[q[l]]+dis[q[l]]+i-q[l]-1;
        while(l<=r&&dp[q[r]]+dis[q[r]]-q[r]>=dp[i]+dis[i]-i) r--;
        q[++r]=i;
    }
    cout<<dp[n]+1<<"\n";
    return 0;
}
```

## 结语

爽！
