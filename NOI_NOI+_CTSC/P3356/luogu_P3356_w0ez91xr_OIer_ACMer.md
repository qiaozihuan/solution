~~当你把大数据放到火星地貌上一比对你就知道这台探测器逆天的性能了。~~

------------
## 大致思路：
由于这道题题目过于~~恶臭~~冗长，我在这里大致把题目意思说一下：

现在在点 $(1,1)$ 处有 $k$ 个探测车，他们都要去往点 $(n,m)$ 处，探测车只能向下或向右行驶，现在要求尽可能多的收集石头，并输出每一辆探测车的路径。

这个题目看起来似乎和 $k$ 取方格数有异曲同工之妙，又觉得像是一个背包 DP，但是标签上大大地写着“网络流”三字，那么我们就从网络流入手。

首先，我们可以发现，这道题与 $k$ 取方格数的区别在于这道题因为**权值在点上**，所以我们拆点，对于障碍的点不做处理，其余的点都拆为**入点和出点用来限流**，好了，最困难的部分我们已经度过了，接下来就是在这个图上跑最大费用最大流，为了方便，我们直接无视障碍点（就是干脆将除了障碍物的点都拆点了）。

拆点步骤如下：

1. 首先将从原点到起点的流量设置为 $k$，花费为 $0$。

2. 将每一个石块入点到每一个石块出点的流量设置为 $1$，花费为 $1$。

3. 将每一个石块出点到每一个石块入点的流量设置为无穷大，花费为 $0$。

4. 将每一个空白点入点到每一个空白点出点的流量设置为无穷大，花费为依旧 $0$。

5. 之后就开始对路径上的点进行拆分，将每一个点出点到可到达的点入点的流量设置为无穷大，花费为 $0$。

6. 同时将终点到汇点的流量设置为 $k$，花费为 $0$。

最后就是路径输出了，在路径输出的过程中我们直接在残余网络上寻找答案就可以了，由于我们根据残余网络的性质可以知道，**由于是反向边，一开始边全部都是 $0$，只要有一条边的边权大于了 $0$，就说明这条边走过了，被采用了，对答案做了贡献**。因此边权为大于 $0$ 时，就说明它对答案有贡献，就直接输出就可以了。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
const int inf = 0x3f3f3f3f;
const int N = 3e3 + 100; 
const int M = 1e6 + 100; 
const int b[2][2] = {1, 0, 0, 1};
struct Edge
{
    int to, w, cost, next;
} edge[M];
int head[N], cnt, n, m, mp[N][N];
void addedge(int u, int v, int w, int cost)
{
    edge[cnt].to = v;
    edge[cnt].w = w;
    edge[cnt].cost = cost;
    edge[cnt].next = head[u];
    head[u] = cnt++;
    edge[cnt].to = u;
    edge[cnt].w = 0;
    edge[cnt].cost = -cost;
    edge[cnt].next = head[v];
    head[v] = cnt++;
}
int d[N], incf[N], pre[N];
bool vis[N];
bool spfa(int s, int t)
{
    memset(d, 0xcf, sizeof(d));
    memset(vis, false, sizeof(vis));
    memset(pre, -1, sizeof(pre));
    queue<int> q;
    q.push(s);
    vis[s] = true;
    incf[s] = inf;
    d[s] = 0;
    while (!q.empty())
    {
        int u = q.front();
        q.pop();
        vis[u] = false;
        for (int i = head[u]; i != -1; i = edge[i].next)
        {
            int v = edge[i].to;
            int w = edge[i].w;
            int cost = edge[i].cost;
            if (!w)
            {
                continue;
            }
            if (d[v] < d[u] + cost)
            {
                d[v] = d[u] + cost;
                pre[v] = i;
                incf[v] = min(incf[u], w);
                if (!vis[v])
                {
                    vis[v] = true;
                    q.push(v);
                }
            }
        }
    }
    return pre[t] != -1;
}

int update(int s, int t)
{
    int x = t;
    while (x != s)
    {
        int i = pre[x];
        edge[i].w -= incf[t];
        edge[i ^ 1].w += incf[t];
        x = edge[i ^ 1].to;
    }
    return d[t] * incf[t];
}
void init()
{
    memset(head, -1, sizeof(head));
    cnt = 0;
}
int solve(int st, int ed)
{
    int ans = 0;
    while (spfa(st, ed))
    {
        ans += update(st, ed);
    }
    return ans;
}
int get_id(int x, int y, int k)
{
    return (x - 1) * m + y + k * n * m;
}
void print(int pos)
{
    int x = 1, y = 1;
    while ("%zx") 
    {
        if (x == n && y == m)
        {
            return;
        }
        for (int i = head[get_id(x, y, 1)]; i != -1; i = edge[i].next)
        {
            int v = edge[i].to;
            if (edge[i ^ 1].w == 0)
            {
                continue;
            }
            if (v == get_id(x, y + 1, 0))
            {
                edge[i ^ 1].w--;
                printf("%d %d\n", pos, 1);
                y++;
                break;
            }
            else if (v == get_id(x + 1, y, 0))
            {
                edge[i ^ 1].w--;
                printf("%d %d\n", pos, 0);
                x++;
                break;
            }
        }
    }
}
signed main()
{
    init();
    int k, st = N - 1, ed = st - 1;
    k = read();
    m = read();
    n = read();
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            mp[i][j] = read();
        }
    }
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            if (mp[i][j] == 2)
            {
                addedge(get_id(i, j, 0), get_id(i, j, 1), 1, 1);
                addedge(get_id(i, j, 0), get_id(i, j, 1), inf, 0);
            }
            else if (mp[i][j] == 0)
            {
                addedge(get_id(i, j, 0), get_id(i, j, 1), inf, 0);
            }
        }
    }
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            if (mp[i][j] == 1)
            {
                continue;
            }
            else
            {
                if (i + 1 <= n && mp[i + 1][j] != 1)
                {
                    addedge(get_id(i, j, 1), get_id(i + 1, j, 0), inf, 0);
                }
                if (j + 1 <= m && mp[i][j + 1] != 1)
                {
                    addedge(get_id(i, j, 1), get_id(i, j + 1, 0), inf, 0);
                }
            }
        }
    }
    addedge(st, get_id(1, 1, 0), k, 0);
    addedge(get_id(n, m, 1), ed, k, 0);
    solve(st, ed);
    for (int i = 1; i <= k; i++)
    {
        print(i);
    }
    return 0;
}

```

[AC 记录](https://www.luogu.com.cn/record/126877644)
