## 题目大意

有 $N$ 个通讯中转站，建立第 $i$ 个通讯中转站成本为 $P_i$ 元。有 $M$ 个客户，每个客户有 $A,B,C$ 三个属性，代表若建设了 $A,B$ 两个通讯中转站，就能获得 $C$ 元。求你所能获得的利润的最大值。

## 解题思路

先来解释一下什么是最大权闭合子图：

对于一个有向图的子图，若从其中的任意一个点出发都无法到达子图外的点，则称这个子图为**闭合子图**。最大权闭合子图则为所有闭合子图中点权和最大的一个。其实际意义为事件间的依赖关系，一个事件要发生，它需要的所有前提也都一定要发生。

考虑如何求出最大权闭合子图的点权和：建立新的源点 $s$ 和汇点 $t$，对于原图中的每个点，若其点权为正，将其与源点 $s$ 连接，否则将其与汇点 $t$ 连接，容量为其点权的绝对值；对于原图中的边，仍然按照原样连接，容量为 $\inf$。正点权之和减去最小割（即最大流）即为最大权闭合子图的点权和。证明省略。

本题就是最大权闭合子图的模板题，我们可以这样建图：

* 将每个通讯中转站与汇点 $t$ 相连，边权为成本；
* 将每个客户与源点 $s$ 相连，边权为收益；
* 将每个客户与其对应的两个通讯中转站相连，边权为 $\inf$。

答案即为收益和减最小割（即最大流）。

考虑这样做的实际意义：对于图 $s\rightarrow a\rightarrow x,y\rightarrow t$，有两个选择：

* 割去边 $s\rightarrow a$，代表不满足客户 $a$ 的要求，减去了满足 $a$ 所能得到的收益；
* 割去边 $x,y\rightarrow t$，代表满足客户 $a$ 的要求，减去了建设 $x,y$ 的成本，得到了满足 $a$ 的收益。

AC 代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5, M = 5e5;
struct edge { int st, ed, v; } e[M];
vector<int> g[N];
int n, m, s, t, u, v, x, sum, ans, cnt = -1, dep[N];
void add(int st, int ed, int v) {
    e[++cnt] = {st, ed, v};
    g[st].push_back(cnt);
    e[++cnt] = {ed, st, 0};
    g[ed].push_back(cnt);
}
bool bfs() {
    memset(dep, 0, sizeof dep); dep[s] = 1;
    queue<int> q; q.push(s);
    while (!q.empty()) {
        int p = q.front(); q.pop();
        for (int id : g[p]) {
            edge ed = e[id];
            if (!dep[ed.ed] && ed.v) {
                dep[ed.ed] = dep[ed.st] + 1;
                q.push(ed.ed);
            }
        }
    }
    return dep[t];
}
int dfs(int p, int flow) {
    if (p == t || flow <= 0) return flow;
    int rest = flow;
    for (int id : g[p]) {
        edge ed = e[id];
        if (dep[ed.ed] == dep[ed.st] + 1 && ed.v) {
            int vl = dfs(ed.ed, min(rest, ed.v));
            if (!vl) dep[ed.ed] = 0;
            e[id].v -= vl, e[id ^ 1].v += vl, rest -= vl;
        }
    }
    return flow - rest;
}
void dicnic() {
    while (bfs()) {
        while (true) {
            int flow = dfs(s, 0x3f3f3f3f);
            ans += flow;
            if (!flow) break;
        }
    }
}
int main() {
    scanf("%d%d", &n, &m);
    s = 0, t = n + m + 1;
    for (int i = 1; i <= n; i++) {
        scanf("%d", &x);
        add(s, i, x);
    }
    for (int i = 1; i <= m; i++) {
        scanf("%d%d%d", &u, &v, &x);
        add(u, i + n, 0x3f3f3f3f);
        add(v, i + n, 0x3f3f3f3f);
        add(i + n, t, x);
        sum += x;
    }
    dicnic();
    printf("%d", sum - ans);
    return 0;
}
```
