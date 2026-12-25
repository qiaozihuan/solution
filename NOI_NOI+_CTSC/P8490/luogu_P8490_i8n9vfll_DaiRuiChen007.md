[Problem Link](https://www.luogu.com.cn/problem/P8490)

**题目大意**

> 给定 $n\times n$ 网格，每列可以覆盖一个前缀，有 $m$ 个特殊点，如果 $(x_i\pm 1,y_i)$ 至少覆盖了一个，且 $(x_i,y_i)$ 未覆盖，获得 $w_i$ 权值，求最大可能权值。
>
> 数据范围：$n\le 10^5,m\le 3\times 10^5$。

**思路分析**

首先朴素 dp 就是 $f_{i,j}$ 表示第 $i$ 列覆盖 $j$ 个点的方案，但一个特殊点可能被左右的列同时计算。

注意到如果方案中产生单谷 $h_{i-1}>h_i<h_{i+1}$，那么我们可以调整使得 $h_i=0$，很显然这是不劣的。

那么我们把 $h_i=0$ 的点当成分界点，然后对峰和谷分别 dp，即 $f_{i,j}$ 表示上升段中 $h_{i+1}>j$ 的最大权值，$g_{i,j}$ 表示 $h_i=j$ 的最大权值。

进一步观察，如果 $h_i\ne 0$ 且 $\ne n$，$(i,h_{i}+1)$ 一定是一个关键点，否则调整到下一个关键点位置不劣。

则只要考虑 $j=0/j=n$，以及所有 $f_{x_i,y_i-1},g_{x_i,y_{i}-1}$。

转移时对相邻两列的状态双指针。

时间复杂度 $\mathcal O(n+m\log m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#include "fish.h"
#define ll long long
using namespace std;
const int MAXN=1e5+5,MAXM=3e5+5;
ll f[MAXM],g[MAXM],F[MAXN],G[MAXN]; //f=up g=down
vector <int> id[MAXN];
ll max_weights(int n,int m,vector<int>x,vector<int>y,vector<int>w) {
    for(int i=0;i<m;++i) id[x[i]+1].push_back(i);
    for(int i=1;i<=n;++i) {
        auto &b=id[i-1],&a=id[i];
        int sa=a.size(),sb=b.size();
        sort(a.begin(),a.end(),[&](int u,int v){ return y[u]<y[v]; });
        if(i>1) {
            ll mx=max(F[i-2],G[i-2]);
            for(int j=sa-1,k=sb-1;~j;--j) {
                int u=a[j];
                for(;~k&&y[b[k]]>y[u];--k) mx=max(mx,g[b[k]]);
                g[u]=mx+=w[u];
            }
            G[i]=max(G[i-1],mx);
        }
        if(i<n) {
            ll mx=G[i-1];
            for(int j=0,k=0;j<sa;++j) {
                int u=a[j];
                for(;k<sb&&y[b[k]]<y[u];++k) mx=max(mx,f[b[k]]);
                f[u]=mx+=w[u];
            }
            F[i]=max(F[i-1],mx);
        }
    }
    ll ans=0;
    for(int i=1;i<=n;++i) ans=max({ans,F[i],G[i]});
    for(int i=1;i<=m;++i) ans=max({ans,f[i],g[i]});
    return ans;
}
```
