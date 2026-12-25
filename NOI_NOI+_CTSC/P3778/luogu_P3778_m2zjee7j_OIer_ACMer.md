~~交易是人与人交流的一大准则~~。

------------
这道题做了我两天，现在我来大致的讲一下~~信口开河~~这道题的基本思路。


## 大致思路：
1. 输入时注意到 $n \le 100$，因此用**邻接矩阵**就可以了（本人在这里提醒各位：一道题中最好**只用一组前向星**，因为前向星涉及到的变量名字太过于混乱，容易干扰大家 AC 的速度）。


2. 紧接着，我们要用 **Floyd** 算法跑出最短路（不会超时，请君享用），然后，就是在最短路的基础上将**每个点的交易详细信息**预处理出来，为我们后面的 $01$ 规划打下基础（至于怎么预处理，实力和我差不多的蒟蒻可以详见代码，大佬可以自行思考）。


3. 然后，就是本题的重点——$01$ 规划，但是，主角不仅仅只有它，想要求出期望的盈利效率，我们就需要关注到题目中~~商人强烈要求~~要求**必须在环上交**易的条件，因此我们就可以用 **Spfa**（因为只有它能支持环）**判正环**，从而满足题目要求，同时，在这里就可用**链式前向星**建图。


4. 当然，输出答案也是必不可少的一步，由于 $01$ 分数规划要用到二分答案，所以我们输出的时候只用在当 $left$ 左标记与 $right$ 右标记~~相遇~~相等的时候输出两者任意一个就可以了（$01$ 规划性质）。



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
const int N = 1009;
const int M = 10000;
const int P = 1000;
const int INF = 2000000000;
struct edge
{
    int u, v;
    int w;
} eee[M];
struct Edge
{
    int to, nxt;
    int val;
} edge[(M << 1)];
int dist[N];
int que[N];
bool inq[N];
int tot[N];
bool vis[N];
int head[N];
int buy[N][P], sell[N][P];
int maxntra[N][N];
int dis[N][N];
int n, m, p, cnt;
void addedge(int u, int v, int w)
{
    edge[++cnt].to = v;
    edge[cnt].val = w;
    edge[cnt].nxt = head[u];
    head[u] = cnt;
}
void clear()
{
    for (int i = 1; i <= n; i++)
    {
        head[i] = 0, vis[i] = false;
    }
    for (int i = 1; i <= cnt; i++)
    {
        edge[i].to = edge[i].val = edge[i].nxt = 0;
    }
    cnt = 0;
}
bool spfa(int s)
{
    for (int i = 1; i <= n; i++)
    {
        dist[i] = -INF, tot[i] = 0, inq[i] = false;
    }
    int first = 1, tail = 2;
    que[tail - 1] = s;
    dist[s] = 0ll;
    inq[s] = true;
    tot[s] = 1;
    vis[s] = true;
    while (first != tail)
    {
        int u = que[first];
        first++;
        if (first > n + 1)
        {
            first = 1;
        }
        for (int i = head[u]; i; i = edge[i].nxt)
        {
            int y = edge[i].to;
            int val = edge[i].val;
            if (dist[y] <= dist[u] + val)
            {
                dist[y] = dist[u] + val;
                vis[y] = true;
                if (!inq[y])
                {
                    que[tail] = y;
                    tail++;
                    if (tail > n + 1)
                    {
                        tail = 1;
                    }
                    inq[y] = true;
                    tot[y]++;
                    if (tot[y] > n)
                    {
                        return true;
                    }
                }
            }
        }
        inq[u] = false;
    }
    return false;
}
void floyed()
{
    for (int k = 1; k <= n; k++)
    {
        for (int i = 1; i <= n; i++)
        {
            for (int j = 1; j <= n; j++)
            {
                dis[i][j] = min(dis[i][j], dis[i][k] + dis[k][j]);
            }
        }
    }
}
signed main()
{
    n = read();
    m = read();
    p = read();
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            dis[i][j] = INF;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= p; j++)
        {
            buy[i][j] = read();
            sell[i][j] = read();
        }
    }
    for (int i = 1; i <= m; i++)
    {
        eee[i].u = read();
        eee[i].v = read();
        eee[i].w = read();
        dis[eee[i].u][eee[i].v] = eee[i].w;
    }
    floyed();
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            maxntra[i][j] = -INF;
            if (dis[i][j])
            {
                for (int k = 1; k <= p; k++)
                {
                    if (buy[i][k] != -1 && sell[j][k] != -1)
                    {
                        maxntra[i][j] = max(maxntra[i][j], sell[j][k] - buy[i][k]);
                    }
                }
            }
            // cout << "maxntra[" << i << "][" << j << "]=" << maxntra[i][j] << endl;
        }
    }
    int left = 0ll, right = INF;
    while (left < right)
    {
        int mid = (left + right + 1ll) >> 1;
        for (int i = 1; i <= m; i++)
        {
            addedge(eee[i].u, eee[i].v, -eee[i].w * mid);
        }
        for (int i = 1; i <= n; i++)
        {
            for (int j = 1; j <= n; j++)
            {
                if (maxntra[i][j] > -INF)
                {
                    addedge(i, j, maxntra[i][j] - mid * dis[i][j]);
                }
            }
        }
        bool ok = false;
        for (int i = 1; i <= n; i++)
        {
            if (!vis[i])
            {
                bool cur = spfa(i);
                if (cur)
                {
                    ok = true;
                    break;
                }
            }
        }
        if (ok)
        {
            left = mid;
        }
        else
        {
            right = mid - 1;
        }
        clear();
    }
    cout << left;
    return 0;
}

```
[AC记录](https://www.luogu.com.cn/record/120383310)
