# 知识点
- 二分图，建议大家先看一下我的 **[这篇专栏](https://www.luogu.com.cn/article/lrjw6tm4)**；
- 最小点覆盖，**[konig 定理证明](https://zhuanlan.zhihu.com/p/674117712)**。

# 相似题目
- **[P10937 車的放置](https://www.luogu.com.cn/problem/P10937)**

# 思路
这是一道经典的“马走日”问题，我们要让马走日时，走到的点和当前点的颜色不同，所以我们要把整个棋盘每个点交替染色，也就是相邻两点颜色不相同。然后在建图时判断奇偶性，求最大独立集即可。


```cpp
#include <bits/stdc++.h>
#define N 500005
#define wzx 205
using namespace std;
int n, m, e, u, v, pre[N], k = 0, match[N], dx[] = {0, -2, -2, -1, -1, 1, 1, 2, 2}, dy[] = {0, -1, 1, -2, 2, -2, 2, -1, 1};
bool mp[wzx][wzx];
bool vis[N];
struct Edge
{
    int to, ne;
} a[N];
void add(int u, int v)
{
    a[++k] = (Edge){v, pre[u]};
    pre[u] = k;
}
bool dfs(int x)
{
    for (int i = pre[x]; i; i = a[i].ne)
    {
        int to = a[i].to;
        if (!vis[to])
        {
            vis[to] = 1;
            if (!match[to] || dfs(match[to]))
            {
                match[to] = x;
                return true;
            }
        }
    }
    return false;
}
int main()
{
    cin >> n >> m >> e;
    for (int i = 1; i <= e; i++)
    {
        cin >> u >> v;
        mp[u][v] = true;
    }
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            if (!mp[i][j])
                for (int k = 1; k <= 8; k++)
                {
                    int xx = i + dx[k], yy = j + dy[k];
                    if (xx < 1 || xx > n || yy < 1 || yy > m || mp[xx][yy])
						continue;
					if ((xx + yy) & 1)
                        add((i - 1) * m + j, (xx - 1) * m + yy);
                }
    int res = 0;
    for (int i = 1; i <= n * m; i++)
    {
        memset(vis, 0, sizeof vis);
        res += dfs(i);
        // if (dfs(i))
        //     res++;
    }
    cout << ((n * m) - e - res);
    return 0;
}
```

![](https://jrenc.azurewebsites.net/api/signature?code=zHZRCCItO-yB8t7d2KyitELFDwADnXIotkeeIQL3juyNAzFucnyrWA%3D%3D&name=thanks%20for%20reading%20%20%20%20%20%20%20%20by%20%40Enoch(1069719)&animate=true&speed=0.5&color=blue)
