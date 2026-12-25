本蒟蒻这题写了半年（太弱了），把精度改成 5 位过了 TAT。

看了一下好像没人像我这么写，那我就分享一下。



（本篇题解使用 AI 进行修文，是先写了后修的，读起来更顺畅一些。）

## 题意简述

给定一张 $n$ 个点 $m$ 条边的无向图，以及一个 $n \times n$ 的代价矩阵 $c$。对于每对 $(s, t)$，若 $c[s][t] > 0$，则有 $c[s][t]$ 的流量从 $s$ 均匀分配到所有 $s \to t$ 的最短路径上。要求输出每条边被经过的**期望的流量**（保留 1 位小数，实际需要 5 位）。

---

## 思路

### BFS 求所有点对最短路

由于是无权图（边权为 1），对每个起点 $s$ 只用做一次 BFS，求出 $dist[s][v]$（$s$ 到 $v$ 的最短距离）。时间复杂度为 $O(n(n+m))$，够的。

### 对每对 $(s,t)$ 计算路径贡献

对于每对满足 $c[s][t] > 0$ 且 $dist[s][t] \ge 0$ 的 $(s,t)$：

1. **分层**：将所有在最短路径上的点按 $dist[s][v]$ 分层，第 $i$ 层包含所有满足 $dist[s][v] = i$ 的点。

2. **正向 DP 求 $f[v]$**：$f[v]$ 表示从 $s$ 到 $v$ 的最短路径条数。
   - $f[s] = 1$
   - 按层从小到大递推：$f[v] = \sum_{u \in L[i-1], (u,v) \in E} f[u]$

3. **反向 DP 求 $g[v]$**：$g[v]$ 表示从 $v$ 到 $t$ 的最短路径条数。
   - $g[t] = 1$
   - 按层从大到小递推：$g[u] = \sum_{v \in L[i+1], (u,v) \in E} g[v]$

4. **计算每条边的贡献**：对于边 $(u, v)$，若 $dist[s][u] + 1 = dist[s][v]$（即边在最短路上且方向为 $u \to v$），则经过该边的最短路条数为 $f[u] \times g[v]$。该边分得的流量为：

$$\frac{c[s][t]}{f[t]} \times f[u] \times g[v]$$

累加到答案中。若 $dist[s][v] + 1 = dist[s][u]$，则反向同理。

## 易错点

double 要用 long double，不然会丢失精度。

输出时需要保留 1 位小数，但是实际需要 5 位，不然精度也会有细微丢失。（这个细节我调了好久好久。）

### 时间复杂度

- BFS：$O(n(n+m))$
- DP：$O(n+m)$
- 总时间复杂度为 $O(n^{2}(n+m))$，对于 $n \le 300$ 嗯对，很够。（这道题的数据很小，方法倒是挺多。）

::::info[AC code]
```cpp
//by IX96
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=305;
int n,m,dist[N][N],c[N][N],eu[N*N],ev[N*N];
vector<int> g[N];
long double ans[N*N];
signed main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>eu[i]>>ev[i];
        g[eu[i]].push_back(ev[i]);
        g[ev[i]].push_back(eu[i]);
    }
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            cin>>c[i][j];
    for(int s=1;s<=n;s++){
        memset(dist[s],-1,sizeof(dist[s]));
        queue<int> q;
        dist[s][s]=0;
        q.push(s);
        while(q.size()){
            int u=q.front();
            q.pop();
            for(int v:g[u]){
                if(dist[s][v]==-1){
                    dist[s][v]=dist[s][u]+1;
                    q.push(v);
                }
            }
        }
    }
    for(int s=1;s<=n;s++){
        for(int t=1;t<=n;t++){
            if(s==t||!c[s][t]) continue;
            int d=dist[s][t];
            if(d<0) continue;
            vector<int> f(n+1,0),gg(n+1,0);
            vector<vector<int>> L(d+1);
            for(int v=1;v<=n;v++)
                if(dist[s][v]>=0&&dist[s][v]<=d)
                    L[dist[s][v]].push_back(v);
            f[s]=1;
            for(int i=0;i<d;i++)
                for(int u:L[i])
                    for(int v:g[u])
                        if(dist[s][v]==i+1)
                            f[v]+=f[u];
            gg[t]=1;
            for(int i=d;i;i--)
                for(int v:L[i])
                    for(int u:g[v])
                        if(dist[s][u]==i-1)
                            gg[u]+=gg[v];
            int tt=f[t];
            if(tt==0) continue;
            long double cb=(long double)c[s][t]/(long double)tt;
            for(int i=1;i<=m;i++){
                int u=eu[i],v=ev[i];
                if(dist[s][u]+1==dist[s][v])
                    ans[i]+=cb*(long double)((int)f[u]*gg[v]);
                if(dist[s][v]+1==dist[s][u])
                    ans[i]+=cb*(long double)((int)f[v]*gg[u]);
            }
        }
    }
    for(int i=1;i<=m;i++)
        printf("%.5Lf\n",ans[i]);
    return 0;
} 
```
::::
