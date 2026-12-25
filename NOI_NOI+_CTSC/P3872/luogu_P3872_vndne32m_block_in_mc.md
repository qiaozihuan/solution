## 题目大意

有 $n$ 部电影，观看其中的第 $i$ 部就能够获得 $v_i$ 的愉悦值（或失去 $-v_i$ 点愉悦值，若 $v_i<0$）；同时也有 $m$ 个限制 $(i,j,d_{i,j})$，代表若观看其中的第 $i$ 部但没有观看第 $j$ 部就会失去 $d_{i,j}$ 点愉悦值（不可逆）。求所能获得的愉悦值的最大值。

## 解题思路

使用类似于求解最大权闭合子图的建图方法，设起点为 $s$，终点为 $t$：

* 若 $v_i\ge0$，就在 $s$ 与 $i$ 之间建容量为 $v_i$ 的边；
* 若 $v_i<0$，就在 $i$ 与 $t$ 之间建容量为 $-v_i$ 的边；
* 对于限制 $(i,j,d_{i,j})$，在 $x$ 与 $y$ 之间建容量为 $\inf$ 的边。
  
设 $S=\sum\limits_{v_i\ge0}v_i$，图的最小割为 $e$，则答案为 $S-e$。

现在来证明这样做的正确性：

不妨考虑这样一个简单的图： $s\rightarrow x\rightarrow y\rightarrow t$。显然，最小割的值一定是三条边容量中的一个，否则不满足最小割的定义。

* 若割去的边为 $s\rightarrow x$，代表不看 $x$，放弃 $v_x$ 的愉悦值，但也不用承担 $d_{i,j}$ 和 $y$ 的负愉悦值；
* 若割去的边为 $x\rightarrow y$，代表看 $x$ 但不看 $y$，获得 $v_x$ 的愉悦值并承担 $d_{i,j}$ 的负愉悦值；
* 若割去的边为 $y\rightarrow t$，代表看 $x$ 和 $y$，获得 $v_x$ 的愉悦值并承担 $v_y$ 的负愉悦值。

更加复杂的图也有着类似的解释。这样枚举了 $x,y$ 的所有情况，能够正确求出答案。

AC 代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 10000, M = 100000;
struct edge { int st, ed, v; } e[M];
vector<int> g[N];
int n, m, s, t, u, v, x, mf, sum, ans, cnt = -1, pre[N], minf[N], vis[N];
void add(int st, int ed, int v) {
    e[++cnt] = {st, ed, v};
    g[st].push_back(cnt);
    e[++cnt] = {ed, st, 0};
    g[ed].push_back(cnt);
}
bool bfs() {
    memset(minf, 0, sizeof minf);
    queue<int> q; q.push(s);
    minf[s] = 0x3f3f3f3f;
    while (!q.empty()) {
        int p = q.front(); q.pop();
        for (int id : g[p]) {
            edge ed = e[id];
            if (minf[ed.ed] || ed.v == 0) continue;
            pre[ed.ed] = id;
            minf[ed.ed] = min(minf[ed.st], ed.v);
            q.push(ed.ed);
        }
        if (minf[t]) break;
    }
    return minf[t];
}
void EK() {
    while (bfs()) {
        for (int p = t; p != s; p = e[pre[p]].st) {
            e[pre[p]].v -= minf[t];
            e[pre[p] ^ 1].v += minf[t];
        }
        ans += minf[t];
    }
}
int main() {
    scanf("%d%d", &n, &m);
    s = 0, t = n + 1;
    for (int i = 1; i <= n; i++) {
        scanf("%d", &x);
        if (x >= 0) add(s, i, x), sum += x;
        else add(i, t, -x);
    }
    for (int i = 1; i <= m; i++) {
        scanf("%d%d%d", &u, &v, &x);
        add(u, v, x);
    }
    EK();
    printf("%d", sum - ans);
    return 0;
}
```
