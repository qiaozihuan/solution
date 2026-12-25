## 题意

> 给定 $n$ 个点，选择第 $i$ 个点需要 $P_i$ 的代价；有 $m$ 个点对，对于第 $i$ 个点对 $(A_i,B_i)$，如果同时选择 $A_i,B_i$ 那么可以获得 $C_i$ 的收益。最大化总收益减总代价。

## 解法

考虑将问题转化为一种网络流模型。先介绍一个很常用的模型：**最大权值闭合图**。它的内容如下：

> 给定 $n$ 个点 $m$ 条边的有向图，第 $i$ 个点有点权 $A_i$，有正有负；求一个权值和最大的子图 $G$，使得 $\forall i\in G$，对于所有 $i\to j$ 的边都有 $j\in G$。

对于这个模型，考虑将其转化为最小割问题。我们建立一个超级源点 $S$ 和超级汇点 $T$，然后根据 $A_i$ 的正负进行讨论：

- 若 $A_i>0$，那么 $S$ 向 $i$ 连一条有向边，边权为 $A_i$；
- 若 $A_i<0$，那么 $i$ 向 $T$ 连一条有向边，边权为 $-A_i$。

最后将原图上原有的有向边都附加一个 $+\infty$ 的边权，根据最大流最小割定理，我们跑出网络最大流，最后所有正点权之和减最大流即为所求。考虑这个构图求解的正确性：

- 每一个割的方案都将网络分为两部分，与源点 $S$ 相连的部分都满足没有变指向另一部分，故每一个合法子图都对应网络中的一个割；
- 最小割的方案中去除的边必须与 $S$ 和 $T$ 中的一个相连；
- 选择的点权之和，等价于所有正点权之和 $-$ 未选择的正点权的点的点权和 $+$ 选择的负点权的点的点权和。当我们放弃选择一个正点权的点时，在构建出的网络中 $S$ 与它的连边会被割掉；同理放弃一个负点权的点就会使它与 $T$ 的边断开。
- 断开边的边权之和即为割的容量。所以上式可以转化为：权值和等价于所有正点权和 $-$​ 割的容量。

现在，我们考虑将原题转化为这个模型。先给出建图方法：我们将每个基站建一个点，第 $i$ 个基站的点权为 $-P_i$；然后将每个用户群建一个点，第 $i$ 个用户群点权为 $C_i$ 且分别向 $A_i$ 和 $B_i$ 两个基站连有向边。这样按照上述模型的做法即可得到答案。其中，我们连的有向边，在模型中就相当于选了这个用户群就要满足它的需求。综上我们按照这个建图方法代入模型即可。

## 实现

实现时采用 Dinic 算法，注意链式前向星的边数组要开到 $6\times m+2\times n$。时间复杂度 $O(n^2m)$。对于不熟悉 Dinic 实现的读者可以参考代码。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5005, maxm = 50005;
int n,m,p[maxn];
const int All = maxn + maxm; // 模型中的总点数
const int inf = 0x3f3f3f3f;
int head[All], cnt = 1;
struct Edge {
    int to,nxt,val;
    Edge(int x = 0, int y = 0,int z = 0) {
        to = x, nxt = y, val = z;
    }
} e[((maxm << 1) * 3) + (maxn << 1)];
void addEdge(int u,int v,int w) {
    e[++ cnt] = Edge{v,head[u],w};
    head[u] = cnt;
}
int dep[All], s, t, N, g[All];
queue<int> q;
bool bfs() { // bfs 对图进行分层
    memset(dep,0x3f,sizeof(dep));
    dep[s] = 0; q.push(s);
    for (int i = 0;i <= N + 1;i ++)
        g[i] = head[i];
    while (q.size()) {
        int u = q.front(); q.pop();
        for (int i = head[u];i;i = e[i].nxt) {
            int v = e[i].to, w = e[i].val;
            if (dep[v] < inf || w == 0) continue;
            dep[v] = dep[u] + 1; q.push(v);
        }
    } return dep[t] < inf;
}
int dfs(int u,int t,int lim) { // dfs 寻找增广路进行增广
    if (u == t || !lim) return lim;
    int flow = 0;
    for (int i = g[u];i;i = e[i].nxt) {
        int v = e[i].to, tmp; g[u] = i;
        if (dep[v] == dep[u] + 1 && (tmp = dfs(v,t,min(lim,e[i].val)))) {
            flow += tmp, lim -= tmp;
            e[i].val -= tmp, e[i ^ 1].val += tmp;
            if (!lim) break;
        }
    }
    return flow;
}
int Dinic() {
    int ans = 0;
    while (bfs())
        ans += dfs(s,t,inf);
    return ans;
}
int main() {
    scanf("%d%d",&n,&m);
    s = 0, t = n + m + 1, N = n + m;
    for (int i = 1;i <= n;i ++) {
        scanf("%d",&p[i]);
        addEdge(i,t,p[i]); addEdge(t,i,0);
    } int sum = 0;
    for (int i = n + 1,u,v,w;i <= n + m;i ++) {
        scanf("%d%d%d",&u,&v,&w); sum += w;
        addEdge(i,v,inf), addEdge(v,i,0);
        addEdge(i,u,inf), addEdge(u,i,0);
        addEdge(s,i,w), addEdge(i,s,0);
    } printf("%d",sum - Dinic());
    return 0;
}
```
