~~好难呀！~~


------------
注意：本人实力较弱，部分思路参考[大佬博客](https://blog.csdn.net/glorious_dream/article/details/126254904?ops_request_misc=&request_id=&biz_id=102&utm_term=P5306%20%5BCOCI2018-2019&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-0-126254904.142^v93^insert_down28v1&spm=1018.2226.3001.4187#5%5D%20Transp&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-0-126254904.142^v93^insert_down28v1)。

------------
## 警钟敲烂：
这道题今天上午做了 $2$ 小时，搞了半天 Splay 才发现是点分治，所以各位，一定要思维开拓！！！

------------
## 大致思路：
这道题是一道经典的**点分治**题目，因为这道题要求一个数对 $(u,v)$ 是大货车可以走的路线，而这个 $(u,v)$ 又没限制在哪，所以分治是个很好的思路。

我们先来根据点分治的性质模拟一下分治的过程：首先找到 $root$，也就是**分治开始节点**，接着对于根为 $root$ 的这棵树进行操作，最后把 $root$ 删掉。

接着，操作便是这道题很难的一步，首先，我们要确定 $i$ 和 $j$ 要在 $root$ 的两棵不同的子树中，最后统计答案的时候，把 $i$ 和 $j$ 在一棵子树的情况给删掉就行。至于怎么处理 $i$ 与 $j$ 之间的距离（注意，是题目中的），同时也要判断可行性，我们就可以这样做：

1. 把 $i$ 到 $j$ 的路径，分为 $i$ 到 $root$ 和 $root$ 到 $j$。我们建立两个数组 $w_i$，$d_i$ 分别记录这条路径的点权之和，和边权之和。

2. 从 $i$ 到 $root$：对于满足条件的节点 $k$，需要保证 $w_i - w_k\ge d_i - d_k$，因为我们**需要保证这么多油需要跑完整个路程**，而我们**需要在每个点加油**，也就是点权转化为了油量，根据小学知识，我们可以把这个式子移项，可以得到 $(w_i - w_k) - (d_i - d_k) \ge 0$。所以我们记录最大的 $w_k - d_k$，也就是就可以判断 $i$ 到 $root$ 是否合法。

3. 同理，从 $root$ 到 $j$：这种情况，该路径的起点**不一定**是 $root$，可以从另一个子树的 $u$ 为起点。设以 $u$ 为起点到 $root$，剩余的油量是 $x$，则路径上的任意一点 $k$，需要满足 $x - w[d[k]] \ge d[k]$（同理，也是为了满足第二条中的要求），为了简化公式，我们定义$fa[k]$ 表示 $k$ 的父亲。变换一下，式子就变成 $x + (w[fa[k]] - d[k]) \ge 0$。这时我们维护路径上 $w[fa[k]] - d[k]$ 的最小值就可以了。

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
const int M = 2e5 + 10;
int n;
int head[M], siz[M], maxp[M], vis[M], a[M];
int w[M], d[M], tmp1[M], tmp2[M], q1[M], q2[M];
int root, sum, ans, cnt, cnt1, cnt2;
struct edge
{
    int to, nxt, w;
} edge[M];
void add(int u, int v, int w)
{
    edge[++cnt].to = v;
    edge[cnt].w = w;
    edge[cnt].nxt = head[u];
    head[u] = cnt;
}
void zson(int u, int fa)
{
    siz[u] = 1;
    maxp[u] = 0;
    for (int i = head[u]; i; i = edge[i].nxt)
    {
        int v = edge[i].to;
        if (vis[v] || v == fa)
        {
            continue;
        }
        zson(v, u);
        siz[u] += siz[v];
        maxp[u] = max(maxp[u], siz[v]);
    }
    maxp[u] = max(maxp[u], sum - siz[u]);
    if (maxp[u] < maxp[root])
    {
        root = u;
    }
}
void dfs(int u, int fa, int mx, int mi)
{
    if (w[u] - d[u] >= mx)
    {
        tmp1[++cnt1] = w[u] - d[u];
    }
    tmp2[++cnt2] = mi;
    for (int i = head[u]; i; i = edge[i].nxt)
    {
        int v = edge[i].to;
        if (v == fa || vis[v])
        {
            continue;
        }
        d[v] = d[u] + edge[i].w;
        w[v] = w[u] + a[v];
        dfs(v, u, max(mx, w[u] - d[u]), min(mi, w[u] - d[v]));
    }
}
void solve(int u)
{
    int res1 = 0, tot2 = 0;
    d[u] = 0, w[u] = a[u];
    for (int i = head[u]; i; i = edge[i].nxt)
    {
        int v = edge[i].to;
        if (vis[v])
        {
            continue;
        }
        cnt1 = cnt2 = 0;
        d[v] = edge[i].w, w[v] = w[u] + a[v];
        dfs(v, u, w[u] - d[u], w[u] - d[v]);
        sort(tmp1 + 1, tmp1 + cnt1 + 1);
        sort(tmp2 + 1, tmp2 + cnt2 + 1);
        int l = 1;
        for (int i = cnt2; i >= 1; --i)
        {
            while (l <= cnt1 && tmp1[l] + tmp2[i] - a[u] < 0)
            {
                l++;
            }
            ans -= cnt1 - l + 1;
        }
        for (int i(1); i <= cnt1; ++i)
        {
            q1[++res1] = tmp1[i];
        }
        for (int i(1); i <= cnt2; ++i)
        {
            q2[++tot2] = tmp2[i];
        }
    }
    sort(q1 + 1, q1 + res1 + 1);
    sort(q2 + 1, q2 + tot2 + 1);
    int l = 1;
    for (int i(tot2); i >= 1; --i)
    {
        if (q2[i] >= 0)
        {
            ans++;
        }
        while (l <= res1 && q1[l] + q2[i] - a[u] < 0)
        {
            l++;
        }
        ans += res1 - l + 1;
    }
    ans += res1;
}
void work(int u)
{
    vis[u] = 1; 
    solve(u);   
    for (int i = head[u]; i; i = edge[i].nxt)
    {
        int v = edge[i].to;
        if (vis[v])
        {
            continue;
        }
        maxp[root = 0] = sum = siz[v]; 
        zson(v, 0);
        zson(root, 0); 
        work(root);       
    }
}
signed main()
{
    n = read();
    for (int i = 1; i <= n; i++)
    {
        a[i] = read();
    }
    for (int i = 1; i < n; i++)
    {
        int u = read(), v = read(), w = read();
        add(u, v, w);
        add(v, u, w);
    }
    maxp[0] = sum = n;
    zson(1, 0);
    zson(root, 0);
    work(root);
    cout << ans << endl;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121596996)
