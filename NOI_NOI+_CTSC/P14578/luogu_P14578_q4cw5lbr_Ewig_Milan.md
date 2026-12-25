## 0. 引言

网络流问题是图论与运筹学中的重要分支，广泛应用于物流、供水、电网、交通调度等实际场景。标准的最大流、最小费用流模型已被深入研究和应用，但在许多实际问题中，单纯的“容量上界”约束已无法满足需求。例如，某些管道、线路或任务分配不仅有最大承载能力，还要求必须保证最小流量或任务量，这就引出了“上下界网络流”模型。尤其是**无源汇上下界可行流**问题，即在没有指定源点和汇点的网络中，要求每条边的流量既不小于下界、也不超过上界，并且每个节点的流量守恒。（摘自网络）

---

## 1. 无源汇上下界可行流

### 1.1 网络流基础回顾

在标准的网络流模型中，图 $ G=(V,E) $ 由若干节点 $ V $ 和有向边 $ E $ 组成。每条边 $ (u,v) $ 有一个容量上界 $ c(u,v) $，表示最大可通过的流量。网络中指定一个源点 $ s $ 和汇点 $ t $，目标通常是最大化从 $ s $ 到 $ t $ 的总流量，或在流量约束下最小化总费用。

可行流需满足三大条件：

- **容量约束**： $ 0 \leq f(u,v) \leq c(u,v) $。
- **流量守恒**：除源点和汇点外，任意节点的流入总量等于流出总量。
- **反对称性**： $ f(u,v) = -f(v,u) $。

### 1.2 上下界网络流的引入

当每条边 $ (u,v) $ 被赋予**下界** $ l(u,v) $ 和**上界** $ r(u,v) $，要求 $  l(u,v) \leq f(u,v) \leq r(u,v)  $。这就变成了**上下界网络流**模型。

### 1.3 无源汇上下界可行流的定义

**无源汇上下界可行流**问题的核心是：

- 给定一个无源汇（即没有指定源点和汇点）的有向图，每条边有流量下界 $ l(u,v) $ 和上界 $ r(u,v) $。
- 问是否存在一种流量分配方案，使得每条边的流量 $  f(u,v)  $ 满足 $  l(u,v) \leq f(u,v) \leq r(u,v)  $，且每个点的流入总量等于流出总量（即流量守恒）。

那么接下来，我们就要考虑将这个复杂问题建模简化。

---

## 2. 建模

### 2.1 差分容量与下界处理的直观解释

对于每条边 $ (u,v) $，有下界 $ l(u,v) $ 和上界 $ r(u,v) $。我们可以将其分解为：

- 先假设每条边都流了 $ l(u,v) $ 的流量（即“下界网络”）。
- 剩余可流部分为 $ r(u,v) - l(u,v) $ （即“差网络”）。

这样，原问题转化为在差网络上调整流量，使得全图流量守恒。

### 2.2 构造差网络与初始流

具体步骤如下：

1. **每条边先流下界**： $ f_0(u,v) = l(u,v) $。
2. **差网络容量**： $ c'(u,v) = r(u,v) - l(u,v) $，允许在 $ [0, c'(u,v)] $ 范围内调整。
2. **节点流量不平衡**：由于下界流量的分配，节点可能出现流入不等于流出。

### 2.3 虚拟源汇点

为恢复流量守恒，引入**超级源点 $ S' $ **和**超级汇点 $ T' $**：

- 对于每个节点 $ u $，计算下界流量导致的净流入 $ in[u] $ 和净流出 $ out[u] $。
- 若 $ in[u] > out[u] $，说明 $ u $ 需要额外输出 $ in[u] - out[u] $ 的流量，从 $ S' $ 连边到 $ u $。
- 若 $ in[u] < out[u] $，说明 $ u $ 需要额外输入 $ out[u] - in[u] $ 的流量，从 $ u $ 连边到 $ T' $。

这样，原问题转化为在差网络上，从 $ S' $ 到 $ T' $ 跑最大流，判断是否能满足所有虚拟边满流。

### 2.4 实现

1. 对每条边 $ (u,v) $，容量设为 $ r(u,v) - l(u,v) $。 
2. 统计每个点的下界流入和流出，计算差值。
2. 对于差值为正的点，从 $ S' $ 连边，容量为差值。
4. 对于差值为负的点，连边到 $ T' $，容量为差值绝对值。
5. 在新图上跑最大流，若所有 $ S' $ 出边满流，则原图有可行流。
6. 得到原方案：各边流量加上它的下界即可。

用普通最大流求解即可。

### 2.5 Code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

const int N = 2100, M = 30100, INF = 1e9;

int n, m, S, T;
int need[N], tot;
    
int h[N], e[M], ca[M], ne[M], low[M], idx;
void add(int a, int b, int c, int d) {
    e[idx] = b, ca[idx] = d - c, low[idx] = c, ne[idx] = h[a], h[a] = idx++;
    e[idx] = a, ca[idx] = 0, ne[idx] = h[b], h[b] = idx++;
}

int dep[N], can[N];
bool bfs() {
    memset(dep, -1, sizeof dep);
    queue<int> q;
    dep[S] = 0, q.push(S);
    while(!q.empty()) {
        int x = q.front();
        q.pop();
        can[x] = h[x];
        if(x == T) return true;
        for(int i = h[x]; ~i; i = ne[i]) {
            int j = e[i];
            if(dep[j] == -1 && ca[i]) dep[j] = dep[x] + 1, q.push(j);
        }
    }
    return false;
}

int dfs(int x, int lim) {
    if(x == T) return lim;
    int flow = 0;
    for(int i = can[x]; ~i && flow < lim; i = ne[i]) {
        can[x] = i;
        int j = e[i];
        if(dep[j] == dep[x] + 1 && ca[i]) {
            int tmp = dfs(j, min(ca[i], lim - flow));
            if(!tmp) dep[j] = -1;
            else flow += tmp, ca[i] -= tmp, ca[i ^ 1] += tmp;
        }
    }
    return flow;
}

int dinic() {
    int mf = 0, tmp;
    while(bfs()) while(tmp = dfs(S, INF)) mf += tmp;
    return mf;
}

signed main() {
    memset(h, -1, sizeof h);
    scanf("%lld%lld", &n, &m);
    S = 0, T = n + 1;
    for(int i = 1; i <= m; i++) {
        int a, b, c, d; scanf("%lld%lld%lld%lld", &a, &b, &c, &d);
        add(a, b, c, d);
        need[a] -= c, need[b] += c;
    }
    for(int i = 1; i <= n; i++) {
        if(need[i] > 0) add(S, i, 0, need[i]), tot += need[i];
        if(need[i] < 0) add(i, T, 0, -need[i]);
    }
    if(dinic() == tot) {
        puts("Yes");
        for(int i = 0; i < m * 2; i += 2)
            printf("%lld\n", ca[i ^ 1] + low[i]);
    } else puts("No");
    return 0;
}
```

---

## 3. 总结

无源汇上下界可行流模型是网络流理论的重要扩展，其核心思想是通过“先流下界、再调整差额”，将复杂约束转化为标准最大流问题。

---
