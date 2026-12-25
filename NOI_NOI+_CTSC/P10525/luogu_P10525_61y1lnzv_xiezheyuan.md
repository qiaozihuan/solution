## 简要题意

> H. 图上操作
>
> 给出一个 $n$ 个点 $m$ 条边的有向图。边有边权。
>
> 定义点 $i$ 的价值 $V_i$，为从 $1$ 到 $i$ 的路径中的最大瓶颈路（最小边最大值）长度。
>
> 特别地，若不存在合法的长度 $>0$ 的路径，则价值为 $0$。定义整个图的价值为 $\sum_{i=1}^{n}2^iV_i \bmod 998244353$。
>
> 有 $q$ 次操作，每次操作选定一条边和一个常数 $x$，令这条边的权值减去 $x$。操作完成后，你需要求出整个图的价值。
>
> $1\leq n\leq 10^5,1\leq m,q\leq 2\times10^5$，保证对于任意时刻，边权为位于区间 $[1,100]$ 的正整数。

## 思路

很好玩的一道题！首先发现边权特别小，一定是在边权上搞事情。

我们暴力一点，对于每一个 $x\in[1,100]$，维护所有边权 $\leq x$ 的边构成的子图。这样子的话，每个点 $i$ 的最大瓶颈路，就是按照 $x$ 从右往左扫描，遇到的最后一个存在路径 $(1,i)$ 的 $x$ 即可。

然后考虑如何做修改，发现修改等价于将一些图的边断掉，这显然不好维护，我们离线，然后倒着处理改成加边。

对于有向图与 $1$ 的连通性问题，并查集肯定是不能做的，考虑每一次加边的时候，如果出点与 $1$ 连通，就 BFS/DFS 一遍。注意需要保证每个点在每张图中只会被遍历一次。每遍历到一个新连通的点，就更新一下答案。

时间复杂度 $O((n + m+q)W)$，其中 $W=100$，可以通过本题。

## 代码

不知道为什么在 Gym 上过不去，反正在 Luogu 过了就行。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e5 + 5, M = 2e5 + 5, mod = 998244353;
int f[N], ans, n, pw2[N], m, q;

int Add(int x, int y){ return (x + y) > mod ? (x + y - mod) : (x + y); }
int Sub(int x, int y){ return (x - y) < 0 ? (x - y + mod) : (x - y); }
void update(int i, int val){
    ans = Sub(ans, f[i] * pw2[i] % mod);
    f[i] = val;
    ans = Add(ans, f[i] * pw2[i] % mod);
}

struct graph{
    int val;
    vector<int> vct[N];
    bool vis[N];
    void init(int n, int val_){ val = val_; vis[1] = 1; }

    void merge(int x, int y){
        vct[x].push_back(y);
        if(!vis[x]) return;
        queue<int> q; q.push(x);
        while(!q.empty()){
            int u = q.front(); q.pop();
            for(int v : vct[u]){
                if(vis[v]) continue;
                vis[v] = 1; update(v, val);
                q.push(v);
            }
        }
    }
} g[105];

struct edge{
    int u, v, w;
} edg[M];

struct queries{
    int id, x;
} que[M];
int answer[M];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m >> q;
    for(int i=1;i<=m;i++) cin >> edg[i].u >> edg[i].v >> edg[i].w;
    for(int i=1;i<=q;i++){
        cin >> que[i].id >> que[i].x;
        edg[que[i].id].w -= que[i].x;
    }
    pw2[0] = 1;
    for(int i=1;i<=n;i++) pw2[i] = (pw2[i - 1] * 2) % mod;
    for(int i=1;i<=100;i++) g[i].init(n, i);
    for(int i=1;i<=100;i++){
        for(int j=1;j<=m;j++){
            if(edg[j].w < i) continue;
            g[i].merge(edg[j].u, edg[j].v);
        }
    }
    for(int i=q;i;i--){
        answer[i] = ans;
        int id = que[i].id, x = que[i].x;
        for(int j=1;j<=x;j++) g[edg[id].w + j].merge(edg[id].u, edg[id].v);
        edg[id].w += x;
    }
    for(int i=1;i<=q;i++) cout << answer[i] << '\n';
    return 0;
}

// Written by xiezheyuan
```
