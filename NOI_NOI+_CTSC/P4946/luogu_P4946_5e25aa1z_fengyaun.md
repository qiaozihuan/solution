## [P4946 流量计算](https://www.luogu.com.cn/problem/P4946)

### 前言

这就是模拟。

### 分析

不难想到应该将无向图重定向，将新图方向定为电流的方向。

根据初中电学知识，最大电流在干路上。最小电流定然出现在一个并连起来的电路组中。所以对于每个被并起来的支路，找一下其所在的并联块的电阻和所在串联路的电阻，其电流就是 $\frac{R_{支} \times U_{总}}{R_{并} \times R_{总}}$。

那怎么求并联电路块呢？

由题意：

>最复杂的情况是并联中嵌套串联，不会出现更复杂的电路

所以，~~可以进行一个类似于拓扑的东西?~~，也就是先找到一个一个 $d>1$ 的点 $i$，也就是一段并联的开头，然后向后搜索直到找到一个 $d>1$ 的点 $j$，那个点就是并联的结尾，这一段中的所有边都属于同一个连通分量，而重边也就神秘并联，会被上述情况包进去，不用过多处理。

具体实现看代码。

### 实现

```C++
#include<bits/stdc++.h>
using namespace std;

#define int long long

const int N = 2e4 + 10;

/*
...
*/

bool flag = true; // 是否属于串联电路

int in[N]; // 新图的入读度

long double R; // 总电阻

node p; // 电源

void dfs1(int u)
{
    if (u == p.x) return ;
    if (d[u] == 1) // 串联
    {
        vis[u] = true;
        for (auto v : to[u])
        {
            if (vis[v.v]) continue;
            d[v.v]--, in[v.v]++;
            newto[u].push_back({v.v, v.w});
            dfs1(v.v);
        }
    }
    else if (flag)
    {
        vis[u] = scc[u] = true;
        flag = false;
        for (auto v : to[u])
        {
            if (vis[v.v]) continue;
            newto[u].push_back({v.v, v.w});
            if (d[u] == 1) flag = true;
            d[u]--, d[v.v]--, in[v.v]++;
            dfs1(v.v);
        }
    }
}

signed main()
{
    cin >> n >> m;
    for (int i = 1, u, v, w; i <= m; i++)
    {
        char op;
        cin >> u >> v >> op >> w;
        if (op == 'R')
        {
            to[u].push_back({v, w});
            to[v].push_back({u, w});
            d[u]++, d[v]++;
        }
        else p = {u, v, w};
    }
    dfs1(p.y);
    for (int u = p.y; u != p.x; )
    {
        if (scc[u]) // 并联块
        {
            long double r = 0;
            int res = 0, sum, now;
            for (auto v : newto[u])
            { 
                sum = v.w;
                for (now = v.v; in[now] == 1; now = newto[now][0].v)
                    sum += newto[now][0].w;
                r += 1.0 / sum;
                res = max(res, sum);            
            }
            cnt.push_back({1 / r,  res});
            R += 1 / r;
            u = now;
        }
        else
        {
            R += newto[u][0].w;
            u = newto[u][0].v;
        }
    }
    printf("%.2Lf\n", p.V / R);
    ans = p.V / R;
    for (auto i : cnt)
        ans = min(ans, (i.r / R) * p.V / i.rmax);
    printf("%.2Lf", ans);
    return 0;
}
```
