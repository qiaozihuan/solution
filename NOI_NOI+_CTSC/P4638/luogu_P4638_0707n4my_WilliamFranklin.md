[双倍经验](https://www.luogu.com.cn/problem/SP4063)

### 主要思路

这道题思路有复杂版与简单版，总之，这里提供更为简单的版本。

首先我们可以将题目转化一下：客户 $i$ 将自己能打开的保险柜打开后，会将里面的金币全都拿走，然后花掉自己所需要的，将剩下的金币都放在自己家里的保险柜中。当客户 $j(i + 1 \le j \le n)$ 发现自己能打开的保险柜中有的柜子里面的金币被客户 $i$ 一网打尽后，便来到客户 $i$ 家索要自己所需的金币。

由此，我们可以用网络流来解决。

建图：建立一个虚拟源点 $S$ 和虚拟汇点 $T$，并将客户 $i$ 转化为 $i$ 点。首先先将 $i(1 \le i \le n)$ 点与 $T$ 之间连一条从 $i$ 点到 $T$ 容量为 $c_i$ 的有向边，对客户 $i$ 实际花掉的金币数作限制。然后，当客户 $j$ 发现自己能打开的第 $k$ 个保险柜中的金币已被客户 $i$ 拿走时，就将客户 $i$ 与客户 $j$ 之间连一条从 $i$ 点到 $j$ 点容量为 $+\infty$ 的有向边；否则，就将 $S$ 与 $j$ 点之间连一条从 $S$ 到 $j$ 点容量为 $a_k$ 的有向边。

最后，跑一边最大流即可。

也许有一些地方说的不清楚，看下代码吧。

### AC Code

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#include <sstream>
#include <algorithm>
#include <cmath>
#include <string>
#include <queue>

using namespace std;

const int N = 605, M = 3002405;

int h[N], e[M], ne[M], f[M], idx;
int m, n, S, T;
int d[N], cur[N];
bool vis[N];
int K[2505];
int c[2505];
int st[2505];
bool G[N][N];

void add(int a, int b, int c) {
    e[idx] = b, ne[idx] = h[a], f[idx] = c, h[a] = idx++;
    e[idx] = a, ne[idx] = h[b], f[idx] = 0, h[b] = idx++;
}

bool bfs() {
    queue<int> q;
    
    memset(vis, 0, sizeof(vis));
    memset(d, -1, sizeof(d));
    
    q.push(S);
    d[S] = 0;
    vis[S] = 1;
    cur[S] = h[S];
    
    while (q.size()) {
        int t = q.front();
        
        q.pop();
        
        for (int i = h[t]; ~i; i = ne[i]) {
            int j = e[i];
            
            if (!vis[j] && f[i]) {
                d[j] = d[t] + 1;
                vis[j] = 1;
                cur[j] = h[j];
                
                if (j == T) return 1;
                
                q.push(j);
            }
        }
    }
    
    return 0;
}

int dfs(int u, int limit) {
    if (u == T) return limit;
    
    int flow = 0;
    for (int i = cur[u]; (~i) && flow < limit; i = ne[i]) {
        int j = e[i];
        
        cur[u] = i;
        
        if (d[j] == d[u] + 1 && f[i]) {
            int k = dfs(j, min(f[i], limit - flow));
            
            if (!k) d[j] = -1;
            
            f[i] -= k;
            f[i ^ 1] += k;
            flow += k;
        }
    }
    
    return flow;
}

int dinic() {
    int r = 0, flow;
    
    while (bfs()) {
        while (flow = dfs(S, 1e9)) {
            r += flow;
        }
    }
    
    return r;
}

int main() {
    memset(h, -1, sizeof(h));
    
    scanf("%d%d", &m, &n);
    
    S = 0;
    T = n + 1;
    for (int i = 1; i <= m; i++) {
        scanf("%d", &c[i]);
    }
    
    for (int i = 1; i <= n; i++) {
        int A;
        
        scanf("%d", &A);
        
        for (int j = 1; j <= A; j++) {
            scanf("%d", &K[j]);
        }
        
        for (int j = 1; j <= A; j++) {
            if (st[K[j]] == 0) {
                add(S, i, c[K[j]]);
            } else {
                if (G[st[K[j]]][i] == 0) {
                    add(st[K[j]], i, 1e9);
                    G[st[K[j]]][i] = 1;
                }
            }
            
            st[K[j]] = i;
        }
        
        int B;
        
        scanf("%d", &B);
        
        add(i, T, B);
    }
    
    printf("%d", dinic());
    
    return 0;
}
```

### 谢谢观看
