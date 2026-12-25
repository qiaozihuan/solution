翻译一下原题就是，将树划分成 $k$ 个部分，每个部分有一个关键点。然后每个部分算出距离关键点最远的点，把这些距离加起来。

发现这个很难处理，但如果只保留关键点到最远点的路径，问题就变为，在树上选出 $k$ 条互不相交的路径，是的这些路径的一个端点分别为给定的 $k$ 个点。

于是可以 dp。设 $f_u$ 表示只考虑 $u$ 的子树，从该子树内的一个关键点连出一条到 $\mathit{fa}_u$ 的链的最大权值。设 $g_u$ 表示从字数内的一个非关键点连出一条到 $\mathit{fa}_u$ 的最大权值。设 $h_u$ 表示 $u \to \mathit{fa}_u$ 没被覆盖，子树内的最大权值。

则我们要求的就是 $h_{\mathit{root}}$。考虑转移，设 $s_u = \sum_{v \in \mathit{son}_u} h_u$。

若 $u$ 为关键点，则有：

$$
\begin{aligned}
f_u &= 1 + \sum_{v \in \mathit{son}_u} h_v\\
g_u &= s_u\\
h_u &= \max(s_u, \max_{v \in \mathit{son}_u} s_u + g_v - h_v)\\
\end{aligned}
$$

若 $u$ 不为关键点，则有：

$$
\begin{aligned}
f_u &= \max_{v \in \mathit{son}_u} 1 + s_u - h_v + f_v\\
g_u &= \max(s_u + 1, \max_{v \in \mathit{son}_u} 1 + s_u - h_v + g_v)\\
h_u &= \max(s_u, \max_{v, x \in \mathit{son}_u} s_u - h_v - h_x + f_v + g_x)
\end{aligned}
$$

对于最后一个式子，我们找到 $g_x - h_x$ 最大的两个 $x$，然后再枚举 $v$ 转移即可。

```cpp
#include <iostream>
#include <vector>
#include <limits>
using namespace std;

#define MAXN 500005

template <typename T>
constexpr T INF = numeric_limits<T>::max() >> 2;

int n, k;

bool sp[MAXN]; // 是否为关键点

vector<int> e[MAXN];

int f[MAXN], g[MAXN], dp[MAXN]; // dp 表示 h

void dfs(int p, int fa)
{
    int sdp = 0;
    for (int u : e[p])
    {
        if (u == fa)
        {
            continue;
        }
        dfs(u, p);
        sdp += dp[u];
    }
    if (sp[p])
    {
        f[p] = sdp + 1;
        g[p] = sdp;
        dp[p] = sdp;
        for (int u : e[p])
        {
            if (u == fa)
            {
                continue;
            }
            dp[p] = max(dp[p], sdp - dp[u] + g[u]);
        }
    }
    else
    {
        f[p] = -INF<int>;
        g[p] = sdp + 1;
        dp[p] = sdp;
        int fi = 0, se = 0;
        for (int u : e[p])
        {
            if (u == fa)
            {
                continue;
            }
            f[p] = max(f[p], sdp - dp[u] + f[u] + 1);
            g[p] = max(g[p], sdp - dp[u] + g[u] + 1);
            dp[p] = max(dp[p], sdp - dp[u] + f[u]);
            if (g[u] - dp[u] >= g[fi] - dp[fi])
            {
                se = fi;
                fi = u;
            }
            else if (g[u] - dp[u] >= g[se] - dp[se])
            {
                se = u;
            }
        }
        for (int u : e[p])
        {
            if (u == fa)
            {
                continue;
            }
            if (u == fi)
            {
                dp[p] = max(dp[p], sdp - dp[u] + f[u] - dp[se] + g[se]);
            }
            else
            {
                dp[p] = max(dp[p], sdp - dp[u] + f[u] - dp[fi] + g[fi]);
            }
        }
    }
}

int main()
{
    cin >> n >> k;
    for (int i = 1; i <= k; i++)
    {
        int x;
        cin >> x;
        sp[x] = true;
    }
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    f[0] = g[0] = -INF<int>;
    dfs(1, 1);
    cout << 2 * (n - k) - dp[1] << endl;
    return 0;
}

```
