~~又是我不会的题……~~

感觉非常妙。

首先考虑对于一个我想输出的方案，最小要加几条边才能从原图输出。

设输出的方案为 $a_i$，明显就是只会存在从 $a_i$ 连向 $a_{i + 1}$ 的边。

现在考虑如何做这道题。

首先知道，题目就是求拓扑序的时候用了小根堆，在有多个入度为 $0$ 的点中最小的。

接下来考虑加边，如果 $k = 0$ 显然直接做，接下来考虑 $k > 0$。

如果当前入度为 $0$ 的点有多个，我们显然不能输出最小的，考虑往最小的点连边，此时我们并不需要确定是哪个店往最小的点连边，只需要知道它会被连边，至于哪个点往其连边在输出它的时候将上一个输出的数向它连边即可。

于是我们再开一个大根堆维护入度为 $0$ 但是有点向它连边的点。

然后就做完了，具体实现可以看代码（有注释）。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, k, Ecnt, last[100005], rd[100005];
struct Edge { int next, to; } E[200005];
struct node { int u, v; } a[100005];
void addedge(int u, int v) { Ecnt++, E[Ecnt].next = last[u], last[u] = Ecnt, E[Ecnt].to = v; }
priority_queue <int> q, p;
int main() {
    scanf("%d%d%d", &n, &m, &k);
    for (int i = 1, u, v; i <= m; i++)
        scanf("%d%d", &u, &v), addedge(u, v), rd[v]++;
    m = 0;
    for (int i = 1; i <= n; i++)
        if (!rd[i])
            q.push(-i);
    int lastx = 0;
    while (!q.empty() || !p.empty()) {
        int x;
        while (!q.empty() && k && (q.size() > 1 || (!p.empty() && -q.top() < p.top())))
            p.push(-q.top()), q.pop(), k--;//如果这个点比当前能输出的点要小（有比他大的点入度为 0）则把其加入大根堆里
        if (!q.empty())
            x = -q.top(), q.pop();
        else
            x = p.top(), p.pop(), m++, a[m].u = lastx, a[m].v = x;//如果要取大根堆里的点则将上一个点与其连边
        printf("%d ", x), lastx = x;
        for (int xy = last[x]; xy; xy = E[xy].next) {
            rd[E[xy].to]--;
            if (!rd[E[xy].to])
                q.push(-E[xy].to);
        }
    }
    printf("\n");
    printf("%d\n", m);
    for (int i = 1; i <= m; i++)
        printf("%d %d\n", a[i].u, a[i].v);
    return 0;
}
```

还有就是当你错第三个点的时候大概率是你的做法假了（别问我咋知道的
