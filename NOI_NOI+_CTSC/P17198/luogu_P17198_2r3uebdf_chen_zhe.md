将两人的位置看成一个区间，把相邻格子之间的空隙作为图上的点，可以得到 **$O(M+N\log N+Q)$** 的算法。

Alice、Bob 位于 $a,b$ 时，用格子区间 $[a,b]$ 表示这个状态。我们需要判断能否通过合法动作，从 $[a,b]$ 到达 $[c,d]$。

**先考虑哪些动作能够扩大活动范围。** 从 $[a,b]$ 出发，只要 $a\le c<d\le b$，就可以先让 Alice 向右走到 $c$，再让 Bob 向左走到 $d$。因此，一个可达区间的所有子区间都可达。Alice 向右跳、Bob 向左跳也只是缩小区间，可以用行走代替。真正需要处理的是 Alice 向左跳、Bob 向右跳。

不过，能否使用一块向外的跳板，不只取决于跳板是否在区间里：Alice 不能走到 Bob 所在的格子，Bob 也不能走到 Alice 所在的格子。为了直接表达这个严格不等关系，将格子 $i$ 与 $i+1$ 之间的空隙编号为 $i$，一共有 $n=N-1$ 个空隙。格子区间 $[a,b]$ 对应空隙区间 $[a,b-1]$。此时，两类跳板的作用分别为：

- 对于 $x\to y$ 且 $y<x$，只要当前区间包含空隙 $x$，就有 $a\le x<b$，Alice 可以走到 $x$。若 $y<a$，再跳到 $y$，就能将左端点扩展到 $y$；否则无需扩展。因此，可以认为空隙 $x$ 能够触发加入所有空隙 $[y,x]$。当 $x=N$ 时，不存在这样的空隙，这块跳板不能用于 Alice 向外扩展。
- 对于 $x\to y$ 且 $y>x$，只要当前区间包含空隙 $x-1$，就有 $a<x\le b$，Bob 可以走到 $x$。若 $y>b$，再跳到 $y$，就能将右端点扩展到 $y$；否则无需扩展。因此，可以认为空隙 $x-1$ 能够触发加入所有空隙 $[x-1,y-1]$。当 $x=1$ 时，同理忽略。

据此建立一个有向图。初始令 $l_i=r_i=i$。对于第一类跳板，更新 $l_x=\min(l_x,y)$；对于第二类跳板，更新 $r_{x-1}=\max(r_{x-1},y-1)$。最后，从每个空隙 $i$ 向 $[l_i,r_i]$ 中的所有空隙连边。同一个空隙触发的区间都包含它自身，所以取最小左端点、最大右端点就能合并全部作用。

**这个图的可达性恰好描述了两人能够扩展到哪里。** 从初始空隙集合 $[a,b-1]$ 出发，每次将一个已有空隙对应的整个区间加入集合。由于加入的区间与当前区间相交，集合始终连续；其向左、向右增加的部分，都可以按上面的方式通过真实动作实现。不断操作直到不能再扩展，便能到达整个可达集合对应的格子区间。反过来，对任意一条合法的表演过程，向内移动只会删去空隙；向外跳跃所增加的空隙，都有上述图中的边作为依据。因此，任何合法过程都不能到达这个可达集合之外。两边结合，图上的可达集合正好给出了最大可达区间。

接下来要对很多个初始区间求这个集合的左右端点。设 $F_i,G_i$ 分别为空隙 $i$ 在图上能够到达的最小、最大空隙编号，包括 $i$ 自己。从一个集合出发能到达的点，等于从集合中各点出发能到达的点的并集，所以初始状态 $[a,b]$ 的最大可达格子区间为 $[L,R]$，其中

$$
L=\min_{a\le i<b}F_i,\qquad
R=1+\max_{a\le i<b}G_i.
$$

到达 $[L,R]$ 后，可以通过行走缩小到它的任意合法子区间。因此，询问的答案为 `YES`，当且仅当 $L\le c$ 且 $d\le R$。这里右端点要加 $1$，因为 $G_i$ 记录的是空隙编号。

**用线段树建图计算所有 $F_i,G_i$。** 直接连边可能有 $O(N^2)$ 条边。建立一棵以空隙为叶子的线段树，每个内部节点向两个孩子连边；再将叶子 $i$ 连向覆盖 $[l_i,r_i]$ 的 $O(\log N)$ 个线段树节点。沿线段树向下走，恰好能够访问这段区间中的所有叶子。这样不会改变原有叶子之间的可达关系，图中只有 $O(N)$ 个点、$O(N\log N)$ 条边。

对新图运行 Tarjan，求强连通分量。同一个分量内的点具有相同的可达叶子集合。将分量缩成点后得到 DAG，每个分量能到达的最小、最大叶子编号，分别取自它自身包含的叶子，以及所有后继分量的答案。Tarjan 弹出强连通分量的顺序恰好是逆拓扑序，所以代码在一个分量弹出时，直接扫描其中所有点的出边并合并答案，无需另外建立缩点图。线段树内部节点没有空隙编号，不参与自身最小值、最大值的初始化。

取每个叶子所在分量的答案，就得到了 $F_i,G_i$。最后分别建立区间最小值、区间最大值的 ST 表，每个询问只需各查询一次，便可在 $O(1)$ 时间内完成判断。$N=2$ 时只有一个空隙，$M=0$ 时每个空隙只能到达自身，这些情况均由同一套流程处理。

读入并合并跳板需要 $O(M)$ 时间，线段树建图、Tarjan 和 ST 表预处理共需 $O(N\log N)$ 时间，全部询问需要 $O(Q)$ 时间。总时间复杂度为 **$O(M+N\log N+Q)$**。图和 ST 表占用 $O(N\log N)$ 空间；下面的代码另外用字符串暂存输出，因此总空间复杂度为 **$O(N\log N+Q)$**。

参考代码如下，使用 GNU C++17。

```cpp
#include <bits/stdc++.h>
using namespace std;

struct FastInput {
    static const int S = 1 << 20;
    char buf[S];
    int p = 0, len = 0;
    char get() {
        if (p == len) {
            len = fread(buf, 1, S, stdin);
            p = 0;
            if (!len) return 0;
        }
        return buf[p++];
    }
    int read() {
        int x = 0;
        char c = get();
        while (c < '0' || c > '9') c = get();
        while (c >= '0' && c <= '9') {
            x = x * 10 + c - '0';
            c = get();
        }
        return x;
    }
} in;

const int MAXN = 200005;
const int MAXV = MAXN * 2;
struct Edge { int to, next; };
vector<Edge> e;
int head[MAXV], lc[MAXV], rc[MAXV], pos[MAXV], id[MAXN], tot;
int lef[MAXN], rig[MAXN];
int dfn[MAXV], low[MAXV], bel[MAXV], stk[MAXV], top, tim, cnt;
int mn[MAXV], mx[MAXV];
int f[18][MAXN], g[18][MAXN], lg[MAXN];

void add(int u, int v) {
    e.push_back({v, head[u]});
    head[u] = (int)e.size() - 1;
}

int build(int l, int r) {
    int u = ++tot;
    if (l == r) {
        id[l] = u;
        pos[u] = l;
        return u;
    }
    int mid = (l + r) / 2;
    lc[u] = build(l, mid);
    rc[u] = build(mid + 1, r);
    add(u, lc[u]);
    add(u, rc[u]);
    return u;
}

// 从叶子 s 向区间 [ql, qr] 内的所有叶子连边。
void link(int s, int u, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) {
        add(s, u);
        return;
    }
    int mid = (l + r) / 2;
    if (ql <= mid) link(s, lc[u], l, mid, ql, qr);
    if (qr > mid) link(s, rc[u], mid + 1, r, ql, qr);
}

void tarjan(int u) {
    dfn[u] = low[u] = ++tim;
    stk[++top] = u;
    for (int i = head[u]; i; i = e[i].next) {
        int v = e[i].to;
        if (!dfn[v]) {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        } else if (!bel[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if (low[u] != dfn[u]) return;

    int old = top, v;
    ++cnt;
    mn[cnt] = MAXN;
    do {
        v = stk[top--];
        bel[v] = cnt;
        if (pos[v]) {
            mn[cnt] = min(mn[cnt], pos[v]);
            mx[cnt] = max(mx[cnt], pos[v]);
        }
    } while (v != u);

    // SCC 按逆拓扑序弹出，其出边所到的其他 SCC 已经计算完毕。
    // 栈的这段存储尚未被覆盖，可以直接枚举刚弹出的所有点。
    for (int j = top + 1; j <= old; ++j) {
        v = stk[j];
        for (int i = head[v]; i; i = e[i].next) {
            int c = bel[e[i].to];
            if (c == cnt) continue;
            mn[cnt] = min(mn[cnt], mn[c]);
            mx[cnt] = max(mx[cnt], mx[c]);
        }
    }
}

int main() {
    int N = in.read(), M = in.read(), n = N - 1;
    for (int i = 1; i <= n; ++i) lef[i] = rig[i] = i;
    for (int i = 0; i < M; ++i) {
        int x = in.read(), y = in.read();
        if (y < x && x < N) lef[x] = min(lef[x], y);
        if (y > x && x > 1) rig[x - 1] = max(rig[x - 1], y - 1);
    }

    e.reserve(40 * n + 1);
    e.push_back({0, 0});
    int root = build(1, n);
    for (int i = 1; i <= n; ++i) {
        if (lef[i] != i || rig[i] != i)
            link(id[i], root, 1, n, lef[i], rig[i]);
    }
    tarjan(root);

    for (int i = 1; i <= n; ++i) {
        f[0][i] = mn[bel[id[i]]];
        g[0][i] = mx[bel[id[i]]];
    }
    for (int i = 2; i <= n; ++i) lg[i] = lg[i / 2] + 1;
    for (int k = 1; k <= lg[n]; ++k) {
        int half = 1 << (k - 1);
        for (int i = 1; i + (1 << k) - 1 <= n; ++i) {
            f[k][i] = min(f[k - 1][i], f[k - 1][i + half]);
            g[k][i] = max(g[k - 1][i], g[k - 1][i + half]);
        }
    }

    int Q = in.read();
    string ans;
    ans.reserve(4 * Q);
    while (Q--) {
        int a = in.read(), b = in.read(), c = in.read(), d = in.read();
        int k = lg[b - a], p = b - (1 << k);
        int L = min(f[k][a], f[k][p]);
        int R = max(g[k][a], g[k][p]) + 1;
        ans += (L <= c && d <= R) ? "YES\n" : "NO\n";
    }
    fwrite(ans.data(), 1, ans.size(), stdout);
    return 0;
}

```
