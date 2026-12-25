## 前言

大概 $12,1$ 月的时候，在北京集训的时候放的省选模拟赛 T1。当时不会 DP of DP。

## 题目分析

首先考虑到这是个排列的计数 DP，考虑怎么插入。

插入一般有两种形式：
1. 按位置插入；
2. 按值插入；

容易发现 LIS 和值关系比较大，因为需要值域上升，所以我们按值插入。我们尝试思考一种求 LIS 的方法，然后进行改造。

求 LIS 有一种经典方法：设 $f_i$ 表示以 $i$ 为结尾的 LIS 最长是多长。这个东西可以尝试按值插入，每次插入一个更大的数进入一个“空隙”，这个位置的 DP 值会是前面的前缀最大值在加上 $1$。

我们有一个神秘的及其暴力的 DP 来做原题，考虑 $f_{i,j,k}$ 表示插入了 $1\sim i$，这些数组成的序列的 LIS DP 数组是 $j$，$i$ 上一个规定的数当前位于 $k$。

这样转移的话你考虑插入原来编号为 $x-1,x$ 的空隙之间，$k$ 有可能被 $i$ 这个数更新，也可能被直接向后推移。唯一的难点就是 $j$ 的转移，这个问题在上上段已经考虑过了。

问题就是这个状态有点爆炸，首先我们可以做前缀最大值，因为实际上所有转移只用了前缀最值。同时我们发现这个前缀最大值有一个性质：差分数组值域在 $[0,1]$，因为最多加一个数。

这样就可以开心状压差分数组了，时间复杂度 $O(n^3\times 2^n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define lowbit(x) ((x)&(-(x)))
using namespace std;
constexpr int N=16;
int n,m,isgood[N],f[N][1<<N][N],ans;
string program(){
    cin>>n>>m;
    for(int i=1,ai;i<=m;i++){
        cin>>ai;
        isgood[ai]=1;
    }
    f[0][0][0]=1;
    for(int i=1;i<=n;i++)
        for(int j=0;j<(1<<(i-1));j++)
            for(int k=0;k<i;k++)
                for(int t=(isgood[i]?k+1:1);t<=i;t++){
                    int r=(j>>(t-1)),l=j-(r<<(t-1));
                    r-=lowbit(r),l+=(1<<(t-1));
                    f[i][l+(r<<t)][isgood[i]?t:(k+(t<=k))]+=f[i-1][j][k];
                }
    for(int i=0;i<(1<<n);i++){
        if(__builtin_popcountll(i)!=m)
            continue;
        for(int j=0;j<=n;j++)
            ans+=f[n][i][j];
    }
    print("{}",ans);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
