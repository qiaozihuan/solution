## 题意

给定一张 $n$ 个点，$m$ 条边的一张有向图，同时还有一个点 $r$ 可以通过一条路径通向其他任何点。

如果两个点 $p$ 和 $q$ 之间**有且只有一条唯一路径**，我们认为 $p$ 和 $q$ 互相连通。求：

1. 每个点与多少个其他的点连通；（子任务 A）
2. 至少要添加多少边才能使任何两个点之间互相连通，并给出加边方案。（子任务 B）

$1 \leq n \leq 10^5$，$1 \leq m \leq 5 \times 10^5$，$1 \leq r \leq n$。

## 解析

这是一道对于练习强连通分量非常好的题，至少我觉得具有开拓思路的作用。

首先，不难发现，如果有几个结点他们互相连通，那么就说明这些结点一定可以视作一个点来看，也就是说它们同属于一个强连通分量。

因此我们可以考虑先使用 Tarjan 进行缩点。

对于一般的图而言，缩点之后应该是一张图，但是由于题目保证存在一个点 $r$ 可以通过一条路径通向其他任何点，这就说明 Tarjan 缩点之后原图会变成一棵树。

:::info[证明]

前置证明：这道题缩点之后，除了根节点外，每一个 SCC，它的入度恰好为 $1$，出度也恰好为 $1$。

由于存在一个点 $r$ 可以通过一条路径通向其他任何点，因此我们可以在 DAG 中从根 $r$ 所在的 SCC 出发，到达所有其他 SCC。

我们假设有一个结点的入度大于 $1$，那么此时不妨大胆假设这两条不同的入边为 $u_1\rightarrow v$ 和 $u_2\rightarrow v$。

因为前面所说，$r$ 可以到达其他 SCC，也就是说 $r$ 既可以到达 $u_1$，也可以到达 $u_2$，此时我们就会有两条路径：$r \rightarrow \cdots \rightarrow u_1 \rightarrow v$ 和 $r \rightarrow \cdots \rightarrow u_2 \rightarrow v$，与题目要求的，**路径最多一条**相矛盾。

同理可证，除了根节点以外，每一个 SCC 的入度恰好为 $1$，而一个入度全为 $1$（根节点的入度为 $0$）的连通 DAG 一定是一棵**有根树**。

同时，这棵有根树的边是从父亲指向儿子的。

当然，看到这里你也许还会问，那如果在某一个 SCC 中有两条路径怎么办？

显然，这是不可能的。证明很容易，如果有一个点 $x$ 存在两条出边，分别指向 $a$ 和 $b$。由于这是一个强连通分量，$a$ 和 $b$ 也一定能回到 $x$，那么从 $x$ 到 $a$，就会存在两条路径：

- 路径 1：$x \rightarrow a$；
- 路径 2：$x\rightarrow b \rightarrow \cdots \rightarrow a$。

此时就产生了矛盾，同理可得，对于每一个 SCC 内的点也是如此，入度必须为 $1$。

也就是说，对于每一个 SCC，它要么是一个简单有向环，要么是单独的一个点。

:::

而此时就十分显然了，子任务 A 的答案就是这棵有根树上，每一个 SCC 的子树大小。

由于树边是由父亲连向儿子的，因此每一个结点只能访问到它子树内的所有结点，因此答案为子树大小。

接下来要考虑子任务 B。

由于原图的 SCC 内部已经是强连通的，也就是说，SCC 的内部一定是一个环或者是一个点。（详见上方证明后半段）

那如果我们在某一个 SCC 内部加边，此时就会导致 SCC 中产生了一个新环，而此时一定存在至少 $1$ 条边同属于两个环，如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/4ufg7jsy.png)

此时，如果我们在结点 $3$ 和结点 $6$ 之间连一条边，显然从结点 $3$ 到结点 $6$ 的路径就存在两条：$3\rightarrow4\rightarrow5\rightarrow6$ 和 $3\rightarrow6$，不满足题目要求。

因此我们肯定不能在 SCC 内部加边，我们每次加边一定是连接缩点之后的两个节点，不能干扰 SCC 内部的环。

那很显然的一点就是，在缩点之后，剩下的 SCC 结点和边形成了一个森林。

由于我们要让任意两个结点可达，而树上已经有了链，因此我们可以考虑将链补成一个环，此时一定是最优的。

:::info[证明]

这个看起来有些显然？

假设我们的一条链是：$a_1\rightarrow a_2\rightarrow a_3 \rightarrow a_4 \rightarrow \cdots \rightarrow a_n$，此时 $a_n$ 的出度为 $0$，而 $a_1$ 的入度为 $0$，根据前面的结论，我们需要让每一个点的出度和入度均为 $1$（或者说让 $a_n$ 能够到达 $a_1$）。

加 $0$ 条边一定不行，那么最少只能加 $1$ 条边，此时我们将 $a_n$ 连向 $a_1$ 一定是最优的。、

那链解决了，为什么我们将树剖分成许多条链就一定是最优的呢？

![](https://cdn.luogu.com.cn/upload/image_hosting/6xbef5ag.png)

首先，我们先来计算最少加边的数量下界。对于根节点，它没有入度，也就是说，我们一定要让它被某一个结点连接；而叶子结点没有出度，也就是说，我们一定要让它连向某一个结点。

那最少加边的数量下界就是根节点的出度加上每一个非根节点、非叶子结点的度数减 $1$ 之和。

我们考虑如何达到这个数量下界，发现对于每一个叶子结点，只要我像链一样将它剖分，就能取到最少的答案。

例如图中的这棵树，我们剖分为 $[1,2,5],[1,2,6],[1,3],[1,4]$ 这几条链一定是最优的。

当然，读到后面你会发现其实不能按照 $[1,2,5],[1,2,6],[1,3],[1,4]$ 的方式剖分，但是剖分的思想是对的。

:::

但是为了保证只有一条路径可以到达，每一条树边有且只能被一条链覆盖。

:::info[证明]

对于上一个证明框中的图片，假如我们将 $(5,1)$ 和 $(6,1)$ 这两条边相连，此时从 $2$ 到达 $1$ 就会产生两条路径：

- 路径 1：$2\rightarrow5\rightarrow1$；
- 路径 2：$2\rightarrow 6\rightarrow1$。

此时就会变成存在两个环的情况，因此会与题意矛盾，不能连接。

:::

那我们如何对树进行剖分呢？

我们可以对于每一个结点记录一个值，表示这个结点和父亲的边能否被计入更之前的一条链中，或者说从它的父亲结点到它的父亲结点的父亲结点的那条链继承下来。

但是需要注意，对于根节点而言，由于根节点没有父亲节点，所以它不可以被任何其他儿子继承。

当然，这个结点可以选择自己的任意一个儿子。

举个栗子：

![](https://cdn.luogu.com.cn/upload/image_hosting/882eeauh.png)

图中标蓝色的结点，就是被记录为可以继承的一个结点，也就是说，对于 $2$ 的子树而言，我们本来的两条链应该是 $2\rightarrow 5$ 和 $2\rightarrow 6$。

但是由于 $5$ 被标记为可以继承，我们的链会变为 $1\rightarrow 2\rightarrow 5$，而 $2\rightarrow 6$ 不变。

此时我们需要连接的边也就是 $(5,1)$ 和 $(6,2)$，完美避免了重复覆盖树上的某一条边的情况。

（小巧思：有人会注意到结点 $5$ 的 RGB 色号是多少吗【激动】，但是由于洛谷图床原因色号会有点偏差……）


因此接下来就是代码实现了。

:::success[Code]

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
vector <int> g[100005];
vector <int> new_g[100005];
int input_mem[1000005];
int dfn[100005];
int low[100005];
int cnt = 0;
stack <int> sta;
int insta[100005];
int scc_cnt = 0;
int col[100005];
void dfs(int point, int fa)
{
    cnt++;
    dfn[point] = low[point] = cnt;
    sta.push(point);
    insta[point] = 1;
    for (auto u : g[point])
    {
        if (dfn[u] == 0)
        {
            dfs(u, point);
            low[point] = min(low[point], low[u]);
        }
        else if (insta[u] == 1)
            low[point] = min(low[point], dfn[u]);
    }
    if (low[point] == dfn[point])
    {
        int u;
        scc_cnt++;
        do
        {
            u = sta.top();
            sta.pop();
            insta[u] = 0;
            col[u] = scc_cnt;
        } while (u != point);
    }
}
int in_edge[100005];
int out_edge[100005];
int sz[100005];
int ans[100005];
vector <pair <int, int>> light_edge;
int child[100005];
int vis[100005];
int heavy_child[100005];
int dfs2(int point, int fa)
{
    if (ans[point])
        return ans[point];
    ans[point] = sz[point];
    for (auto u : new_g[point])
        ans[point] += dfs2(u, point);
    return ans[point];
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n, m, r;
    cin >> n >> m >> r;
    for (int i = 1; i <= m; i++)
    {
        cin >> input_mem[i * 2 - 1] >> input_mem[i * 2];
        g[input_mem[i * 2 - 1]].push_back(input_mem[i * 2]);
    }
    for (int i = 1; i <= n; i++)
    {
        if (dfn[i] == 0)
            dfs(i, 0);
    }
    for (int i = 1; i <= n; i++)
        sz[col[i]]++;
    for (int i = 1; i <= m; i++)
    {
        if (col[input_mem[i * 2 - 1]] != col[input_mem[i * 2]])
        {
            new_g[col[input_mem[i * 2 - 1]]].push_back(col[input_mem[i * 2]]);
            in_edge[col[input_mem[i * 2]]]++;
            out_edge[col[input_mem[i * 2 - 1]]]++;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        if (ans[i] == 0)
            dfs2(i, 0);
    }
    for (int i = 1; i <= n; i++)
        cout << ans[col[i]] << " ";
    for (int i = 1; i <= n; i++)
    {
        new_g[i].clear();
        in_edge[i] = out_edge[i] = 0;
    }
    for (int i = 1; i <= m; i++)
    {
        if (col[input_mem[i * 2 - 1]] != col[input_mem[i * 2]])
        {
            new_g[input_mem[i * 2 - 1]].push_back(input_mem[i * 2]);
            in_edge[input_mem[i * 2]]++;
            out_edge[input_mem[i * 2 - 1]]++;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        if (in_edge[i] == 0)
        {
            for (auto u : new_g[i])
                light_edge.push_back({u, i});
        }
        else
        {
            if (new_g[i].size() >= 1)
            {
                int ccnt = 0;
                for (auto u : new_g[i])
                {
                    ccnt++;
                    if (ccnt == 1)
                        continue;
                    light_edge.push_back({u, i});
                }
                heavy_child[i] = new_g[i][0];
            }
        }
    }
    cout << endl << light_edge.size() << endl;
    for (auto u : light_edge)
    {
        int target = u.second;
        int target2 = u.first;
        while (heavy_child[target2] != 0)
            target2 = heavy_child[target2];
        cout << target2 << " " << target << endl;
    }
    return 0;
}
```

:::
