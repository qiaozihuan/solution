这里介绍朱刘算法，感觉很像反悔贪心的思想。

首先我们的限制是，无环且除了根之外每个点的入度是 $1$。

1. 我们给每个点选一条花费最小的入边。
2. 考虑存在环怎么办？（不存在直接结束了）

怎么打破一个环？环外的某条边，必须强行“插足”进来，连到环上的某个节点 $v$ 上。既然有新边连向了 $v$，为了保证 $v$ 只有一条入边，环上原本连向 $v$ 的那条边，就必须被扔掉！
朱刘算法最神仙的一步，就是它怎么处理“打破环”的代价。

假设环上有一个点 $v$。

- 它原本在环里的入边是 $e_{in}$，权值为 $W(e_{in})$。
- 现在环外有一条边 $e_{out}$ 想要连向 $v$，权值为 $W(e_{out})$。

如果让 $e_{out}$ 强行插足，顶替掉 $e_{in}$，我们的总花费会发生什么变化？

我们会**多花掉**一笔钱，这笔钱的数额是：

$$\Delta = W(e_{out}) - W(e_{in})$$

这个 $\Delta$ 就是类似反悔机制。

现在，朱刘算法说：“既然这个环无论如何都要被打破一次（且只需打破一次），那我干脆把整个环**缩成一个超级大点**！”

那外面那些连向环的边，权值应该怎么定？

朱刘算法直接把连向节点 $v$ 的边 $e_{out}$ 的权值，改成了 $\Delta$：

$$W_{new}(e_{out}) = W(e_{out}) - W(e_{in})$$

这就保证了你选这个边的时候代价是对的。

重复这个过程即可。

```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
typedef long long ll;
const int P = 98244353;
const int N = 110, M = 10010, inf = 0x3f3f3f3f;
struct Edge
{
    int x, y, w;
} e[M];
int in[N], pre[N];
int id[N], vis[N];
int zhuliu(int root, int n, int m)
{
    int res = 0;
    while(1)
    {
        rep(i, 1, n) in[i] = inf;
        rep(i, 1, m)
        {
            int x = e[i].x, y = e[i].y;
            if(x != y && in[y] > e[i].w) in[y] = e[i].w, pre[y] = x;
        }
        rep(i, 1, n) if(i != root && in[i] == inf) return -1;
        int cnt = 0; rep(i, 1, n) id[i] = vis[i] = 0;
        rep(i, 1, n) if(i != root)
        {
            int v = i; res += in[i];
            while(vis[v] != i && v != root && id[v] == 0)
            {
                vis[v] = i, v = pre[v];
            }
            if(vis[v] == i)
            {
                id[v] = ++ cnt;
                for(int u = pre[v]; u != v; u = pre[u]) id[u] = cnt;
            }
        }
        if(cnt == 0) return res;
        rep(i, 1, n) if(! id[i]) id[i] = ++ cnt;
        rep(i, 1, m)
        {
            int x = e[i].x, y = e[i].y;
            e[i].x = id[x], e[i].y = id[y];
            if(id[x] != id[y]) e[i].w -= in[y];
        }
        n = cnt, root = id[root];
    }
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    int n, m, r; cin >> n >> m >> r;
    rep(i, 1, m) cin >> e[i].x >> e[i].y >> e[i].w;
    cout << zhuliu(r, n, m) << endl;
    return 0;
}
```
