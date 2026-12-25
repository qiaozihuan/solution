# Sol:


本题要考虑最长上升子序列，我们设 $f_i$ 为以 $i$ 下标结尾的最长上升子序列长度，可以考虑这样一种建边方式，当 $i < j$，且保证 $f_i = f_j + 1$ 时，将 $i$ 和 $j$ 连边，**因为这是问题的转移点，将这些边加进图中以方便我们进行最小割**，因为我们要保证代价最小。有两个特殊情况，如果 $f_i = 1$，则将起始点和 $i$ 连边，如果 $f_i$ 是全局最大值则将其与汇点连边。

之于我们要保证答案的字典序最小，所以，我们要对 $c$ 数组进行排序，并找出当前这个点在是否可以在最小割里面，每次跑一遍从 $u$ 到 $u + n$ 的最大流就行了。

最后提一嘴，这道题似乎用 ISAP 不行，必须用 Dinic，笔者也不知道是怎么回事。

# Code:

```cpp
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
            f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - 48;
        ch = getchar();
    }
    return x * f;
}
inline int write(int x)
{
    if (x < 0)
        putchar('-'), x = -x;
    if (x > 9)
        write(x / 10);
    putchar(x % 10 + 48);
}
struct node
{
    int to, next, val;
} edge[1000009];
int cnt = 1, head[10009];
inline void add(int u, int v, int w)
{
    edge[++cnt].to = v;
    edge[cnt].next = head[u];
    edge[cnt].val = w;
    head[u] = cnt;
    edge[++cnt].to = u;
    edge[cnt].next = head[v];
    edge[cnt].val = 0;
    head[v] = cnt;
}
int dep[10009];
int s, t;
int gap[10009];
// queue<int> q;
int n, m;
int q[1000009];
int he, ta;
int cur[1000009];
int mx;
int f[10009];
int st[10009];
int top;
inline bool check(int s, int t)
{
    for (register int i = 0; i <= (n << 2 | 1); i++)
    {
        dep[i] = 0;
    }
    q[he = ta = 1] = s;
    dep[s] = 1;
    while (he <= ta)
    {
        int x = q[he++];
        // cout << "x=" << x << endl;
        for (register int i = head[x]; i; i = edge[i].next)
        {
            int y = edge[i].to;
            if (dep[y] == 0 && edge[i].val)
            {
                dep[y] = dep[x] + 1;
                q[++ta] = y;
                if (y == t)
                {
                    return true;
                }
            }
        }
    }
    return false;
}
inline void bfs(int s, int t)
{
    for (register int i = 0; i <= (n << 2 | 1); i++)
    {
        dep[i] = -1;
        gap[i] = 0;
    }
    q[he = ta = 1] = t;
    dep[t] = 0;
    gap[0] = 1;
    while (he <= ta)
    {
        int u = q[he++];
        for (register int i = head[u]; i; i = edge[i].next)
        {
            int y = edge[i].to;
            if (dep[y] < 0)
            {
                dep[y] = dep[u] + 1;
                gap[dep[y]]++;
                q[++ta] = y;
            }
        }
    }
}
inline int dfss(int x, int t,int flow)
{
    if (x == t)
    {
        return flow;
    }
    int used = 0;
    for (register int i = cur[x]; i; i = edge[i].next)
    {
        cur[x] = i;
        int y = edge[i].to;
        int w = edge[i].val;
        // cout << "x=" << x << ' ' << "y=" << y << ' ' << "w=" << w << endl;
        if (dep[y] == dep[x] + 1 && w)
        {
            int minn = dfss(y, t, min(flow - used, edge[i].val));
            if (minn)
            {
                used += minn;
                edge[i].val -= minn;
                edge[i ^ 1].val += minn;
                if (used == flow)
                {
                    return flow;
                }
            }
        }
    }
    if (used == 0)
    {
        dep[x] = 0;
    }
    return used;
}
int dinic(int s, int t)
{
    int res = 0;
    while (check(s, t))
    {
        memcpy(cur, head, sizeof(head));
        res += dfss(s, t, 1e16);
        // cout << "res=" << res << endl;
    }
    return res;
}
// int cur[10009];
inline int dfs(int x, int t, int flow)
{
    if (x == t || !flow)
    {
        return flow;
    }
    int used = 0;
    for (register int i = cur[x]; i; i = edge[i].next)
    {
        cur[x] = i;
        int y = edge[i].to;
        int w = edge[i].val;
        // cout << "x=" << x << " y=" << y << " w=" << w << endl;
        if (dep[x] == dep[y] + 1 && w)
        {
            int minn = dfs(y, t, min(flow - used, w));
            if (minn)
            {
                used += minn;
                edge[i].val -= minn;
                edge[i ^ 1].val += minn;
                if (used == flow)
                {
                    return flow;
                }
            }
        }
    }
    if (--(gap[dep[x]]) == 0)
    {
        // cout << "gap[" << dep[x] << "]=0\n";
        dep[s] = n + 1;
    }
    dep[x]++;
    gap[dep[x]]++;
    return used;
}
inline int isap(int s, int t)
{
    bfs(s, t);
    // cout << "ggg\n";
    int max_flow = 0;
    while (dep[s] < n)
    {
        for (int i = 0; i <= (n << 2 | 1); i++)
        {
            cur[i] = head[i];
        }
        // cout << "dep[" << s << "]=" << dep[s] << endl;
        max_flow += dfs(s, t, 1e16);
    }
    return max_flow;
}
int a[10009], b[10009];
struct no1de
{
    int c, id;
    inline bool operator<(const no1de &b) const { return c < b.c; }
} c[10009];

inline void cl()
{
    memset(head, 0, sizeof(head)), mx = 0, cnt = 1;
}
signed main()
{
    int T = read();
    while (T--)
    {
        cl();
        n = read();
        for (register int i = 1; i <= n; i++)
        {
            a[i] = read();
        }
        for (register int i = 1; i <= n; i++)
        {
            b[i] = read();
        }
        for (register int i = 1; i <= n; i++)
        {
            c[i].c = read(), c[i].id = i;
        }
        for (register int i = 1; i <= n; i++)
        {
            f[i] = 1;
            for (int j = 1; j <= i - 1; j++)
            {
                if (a[j] < a[i])
                {
                    f[i] = max(f[i], f[j] + 1);
                }
            }
            mx = max(mx, f[i]);
        }
        s = 0, t = n << 1 | 1, top = 0;
        for (register int i = 1; i <= n; i++)
        {
            add(i, i + n, b[i]);
        }
        for (register int i = 1; i <= n; i++)
        {
            if (f[i] == 1)
            {
                add(s, i, 1e16);
            }
        }
        for (register int i = 1; i <= n; i++)
        {
            if (f[i] == mx)
            {
                add(i + n, t, 1e16);
            }
        }
        for (register int i = 1; i <= n; i++)
        {
            for (int j = 1; j <= i - 1; j++)
            {
                if (a[j] < a[i] && f[i] == f[j] + 1)
                {
                    add(j + n, i, 1e16);
                }
            }
        }
        int flow = dinic(s, t);
        // cout <<"flow=" << flow << endl;
        sort(c + 1, c + n + 1);
        for (register int i = 1; i <= n; i++)
        {
            int u = c[i].id;
            if (check(u, u + n))
            {
                continue;
            }
            // cout << "i=" << i << " u=" << u << endl;
            int ooo = dinic(t, u + n), oo = dinic(u, s);
            // cout << "ooo=" << ooo << " oo=" << oo << endl;
            st[++top] = u;
        }
        sort(st + 1, st + 1 + top);
        printf("%lld %lld\n", flow, top);
        for (register int i = 1; i <= top; i++)
        {
            printf("%lld ", st[i]);
        }
        cout << endl;
    }
    return 0;
}
```
