# 分析

这是一道很有意思的思维题~~考试给我整红温的题~~。在写代码前，我们先来想一下这道题的特性：

1. 对于没有被枪指着的人，他无论如何都不会死，并且他瞄准的人是必死的。我们不妨转换一下，求最多最少能存活多少人，然后用 $n$ 来减。
2. 如果把枪指向自己（自环），他要么被别人杀死，要么自己把自己崩了，总之就是必死无疑。
3. 对于不同的顺序，死的人数不同，举个例子：$1->2->3$，如果 $2$ 先开枪，$1$ 再开枪，那么就死了两个人；$1$ 先开枪，$2$ 直接就死了，$3$ 不再受到威胁，总共只死了一个人。可以发现这种隔一个死一个的方式可以增加活下来的人，而从最后一个一个往前打死的最多。
4. 对于一个大小为 $n$ 的环，那么它最多存活 $\frac{n}{2}$ 个人（隔一个死一个）。
5. 对于一个环，如果它独立于其他点，那么它最多存活 $1$ 个人。否则环上全部都会死。

![解释](https://cdn.luogu.com.cn/upload/image_hosting/3nlv65e0.png)



再来讲实现的问题：

1. 首先读完数据后我们先进行缩点。最少存活人数是很好求的，根据上面说的，只要没有入度，他必然存活，其他的都会死。缩完点后统计新图上入度为 $0$ 的点即可。
2. 然后求最多存活人数，这个难搞一点。
   1. 采用拓扑排序（在原先的图上），先找出所有入度为 $0$ 的点并把它们入队，同时记录最多存活人数。
   2. 为什么要在**原图**上跑**拓扑排序**？这涉及到对于环的处理，首先不能单纯在新图上根据点的大小大于 $1$ 来判断，因为上面我们所讨论的环上的最多存活的人数有局限性，如果环上有多个点被环外的点瞄准，那么情况可能会发生变化（比方说全部都杀了，当然也有可能没变化，看具体瞄准的是哪些点）。在新图上整个环被缩成了一个点，对于其中每个单独的点，我们没法细致的讨论，所以我们在原先的图上跑拓扑，统计入队的点都属于新图上的哪些点。最后，如果新图上某个环上没有点入队，那他就不受影响，那么这个环就满足最多存活 $\frac{n}{2}$。
   3. 对于将队列中的元素，我们直接标记其目标已被击杀，然后目标的目标入度减一。当目标的目标入度为 $0$ 时将其入队，同时更新最多存活人数（前面的人已经被杀了，现在不受威胁）。
   4. 如果被标记为已击杀，直接跳过。

# Code

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 1e6 + 5;
int n, maxalive, minalive;
int head[maxn], to[maxn], indeg[maxn], indeg2[maxn];
struct Edge {
    int to, next;
} edge[maxn];

int edgecnt;
inline void insertEdge(int u, int v) {
    edge[++edgecnt].to = v;
    edge[edgecnt].next = head[u];
    head[u] = edgecnt;
}

bool insta[maxn];
int dfn[maxn], low[maxn], sta[maxn], belong[maxn], nodecnt[maxn];
int tim, top, cnt;
void tarjan(int u) {
    dfn[u] = low[u] = ++tim;
    sta[++top] = u;
    insta[u] = true;
    for (int i = head[u]; i; i = edge[i].next) {
        int v = edge[i].to;
        if (!dfn[v]) {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        } else if (insta[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if (dfn[u] == low[u]) {
        cnt++;
        while (sta[top] != u) {
            belong[sta[top]] = cnt;
            nodecnt[cnt]++;
            insta[sta[top--]] = false;
        }
        belong[sta[top]] = cnt;
        nodecnt[cnt]++;
        insta[sta[top--]] = false;
    }
}

// 建新图
inline void buildNewGraph() {
    int temp = edgecnt;
    edgecnt = 0;
    memset(head, 0, sizeof(head));
    for (int i = 1; i <= temp; i++) {
        int u = i, v = to[i];
        if (belong[u] == belong[v] && u != v) continue; // 自环也需要建边
        insertEdge(belong[u], belong[v]);
        indeg2[belong[v]]++;
    }
}

bool mark[maxn], killed[maxn];
inline void topo() {
    queue<int> que;
    for (int i = 1; i <= n; i++) {
        if (indeg[i] == 0) {
            que.push(i);
            maxalive++;
            mark[belong[i]] = true;
        }
    }
    while (!que.empty()) {
        int u = que.front();
        que.pop();
        int v = to[u]; // 目标
        int vnext = to[v]; // 目标的目标
        mark[belong[v]] = true;
        if (!killed[v]) {
            killed[v] = true;
            indeg[vnext]--;
            if (!indeg[vnext]) {
                maxalive++;
                que.push(vnext);
                mark[belong[vnext]] = true;
            }
        }
    }
}

int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        scanf("%d", &to[i]);
        insertEdge(i, to[i]);
        indeg[to[i]]++;
    }
    for (int i = 1; i <= n; i++) {
        if (!dfn[i]) tarjan(i);
    }
    buildNewGraph();
    topo();
    for (int i = 1; i <= cnt; i++) {
        if (!mark[i]) {
            maxalive += nodecnt[i] / 2;
        }
        if (!indeg2[i]) {
            minalive++;
        }
    }
    printf("%d %d", n - maxalive, n - minalive);
    return 0;
}
```
