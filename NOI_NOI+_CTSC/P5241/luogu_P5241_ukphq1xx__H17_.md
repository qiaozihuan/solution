## 题目分析

首先考虑给定一个强连通分量数量的序列，怎么判定是否合法。

首先这个序列必须是单调不增的，接下来考虑如何构造。

为了缩点，我们会把 DAG 中其中一些点连到拓扑序更考前的点上，从而形成环。DAG 也太复杂了，怎么办啊？由于你在做构造题，你可以构造尽可能简单的情况：你使你这个 DAG 是一个链。

考虑如果强连通分量不变，那你就把这个链的长度增加 $1$。否则假设当前 $1\sim k$ 组成了强连通分量，链是 $1\to j$，强连通分量需要减少 $x$ 个，那你就需要把 $k+x\to 1$ 连上。不合法的情况有两种：一种是扩展链的速度不够快，此时 $k+x>j$ 这个就完蛋了；第二种是你需要加的边太多了。对于后者具体地，你出现了 $n\times(n-1)$ 个 $n$ 在序列中显然是不行的，因为首先会扩展这个链，接下来由于不能出环，不能连反向边，最多持续 $\frac{n\times(n-1)}{2}$ 这个多次。显然这种情况 $j=n$，此时最多能承受 $\frac{n\times(n-1)+k\times(k-1)}{2}$ 个边（所有正向的边，以及那个 $1\sim k$ 内部的所有反向边），判断 $i$ 与其大小关系即可。

接下来进入简单的计数部分。$f_{i,j,k}$ 表示当前序列长度为 $i$，判定状态为 $(j,k)$ 的合法序列数。转移的话就考虑强连通分量数是否要变少、$j=n$ 的时候特殊处理。时间复杂度 $O(n^5)$。

进行一些简单的优化：前缀和优化可以做到 $O(n^4)$。发现当 $i>2\times n$ 时，$j<n$ 是不可能出现的，状态数砍掉了一大截，时间复杂度变成 $O(n^3)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=401,p=1e9+7;
int n,tmp[N][N],f[N][N],lst[N],dp[N],ans[N*N];
string program(){
    cin>>n;
    f[1][1]=1;
    for(int i=1;i<=min(2*n,n*(n-1));i++){
        memcpy(tmp,f,sizeof(tmp)),memset(f,0,sizeof(f));
        for(int j=n;j>=1;j--){
            for(int k=1;k<=n;k++)
                (tmp[j][k]+=tmp[j][k-1])%=p;
            for(int k=1;k<=j;k++)
                if(j!=n||k*(k-1)/2+n*(n-1)/2<i)
                    (f[j][k]=tmp[j-1][k]+tmp[j][k-1])%=p;
                else
                    (f[j][k]=tmp[j-1][k]+tmp[j][k])%=p;
        }
        for(int j=1;j<=n;j++)
            for(int k=1;k<=n;k++)
                (ans[i]+=f[j][k])%=p;
    }
    for(int i=2*n+1;i<=n*(n-1);i++){
        if(i==2*n+1)
            memcpy(lst,f[n],sizeof(lst));
        else
            memcpy(lst,dp,sizeof(lst));
        memset(dp,0,sizeof(dp));
        for(int k=1;k<=n;k++)
            (lst[k]+=lst[k-1])%=p;
        for(int k=1;k<=n;k++)
            if(k*(k-1)/2+n*(n-1)/2<i)
                (dp[k]=lst[k-1])%=p;
            else
                (dp[k]=lst[k])%=p;
        for(int j=1;j<=n;j++)
            (ans[i]+=dp[j])%=p;
    }
    for(int i=1;i<=n*(n-1);i++)
        print("{} ",ans[i]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```

::anti-ai[本文完全有本人自己创作，这里只是记录做题的过程。一开始听 [Undead2008](/user/578628) 讲过求什么就对什么计数，但是应该没太理解，只是觉得很神奇莫名其妙好多题就不用去重了。之后总结出来很多计数题可以先考虑判定，那时候应该做了 P16415 P15650，从摩卡串题解中的狗叫部分可以看出来我应该还没理解，只是误打误撞能做一些题。后来听 [dottle](/user/79067) 讲课突然理解了这个东西。大概就是考虑判定的过程，这个判定的代码写出来会定义一些变量数组，同时这些东西对判定的阶段形成映射。这个过程中一旦发现不合法就会停止，你只需要对合法的进行转移。其实这样你会发现许多 DP of DP 只是因为判定过程就是 DP，当然很多自动机上 DP 也都是在判定自动机上跑的。]
