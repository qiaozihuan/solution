### 题面分析

这道题的题面有些复杂，先总结几个要点。

1. 题目之间的关系可以看作是一片森林
2. 一个点可以直接回想，也可以通过父亲联想。
3. 一个节点只能在脑海里出现一次。
4. 脑海里最多存放 $k$ 个事件。
5. 可以以任意顺序完成题目。

由于考虑 $k$ 个时间的限制，想到能用动态规划来解决。

### 定义状态

状态的定义十分显然，$dp_{i,j}$ 表示对于第 $i$ 个节点，最多使用 $j$ 个单位空间，要使以其为根的子树除自己外所有节点被完成的最少时间。特别的，如果 $j$ 为 $0$，那么表示第 $i$ 个节点没有被选中。

这里为什么排除第 $i$ 个节点呢，原因是有回想和联想两种方式，将其排除的话，在其父亲节点进行转移时会更加方便。

### 边界条件

首先将其全部初始化为 $0$，然后对于需要用到的事件 $i$，由于一定要选中，所以给 $dp_{i,0}$ 赋极大值。

对于每个根 $root_i$，将其所在的树产生的贡献累加，得到答案。

如何计算贡献呢？显然，每棵树都有 $k$ 的空间，对于每棵树的根只有选或不选两种，易得贡献的计算公式：

$$
\min(dp_{i,0}, dp_{i,k} + r_i)
$$

答案即：

$$
\sum_{i \in R} \min(dp_{i,0}, dp_{i,k} + r_i)
$$

其中 $R$ 表示所有没有父亲节点的节点。

### 转移方程

先考虑两种特殊情况，空间为 $0$ 和空间为 $1$ 的情况，因为此时没有足够的空间让该节点和其子节点同时存在，所以其子节点都只能单独计算贡献，所以与上面计算一颗树的贡献的方法相同，将贡献累加即可。

对于其他的情况，设我们目前遍历到节点 $u$，空间为 $i$。

我们在计算 $dp_{u,i}$ 时，对于 $u$ 的子节点 $v$，我们分两种情况讨论。

1. 通过 $u$ 联想 $v$，脑容量会少 $1$，贡献即 $dp_{v,i-1}+t_v$。
2. 将以该子节点为根的子树单独计算贡献。

这时我们考虑这种转移的正确性，如果用 $dp_{v,i}$ 转移 $dp_{u,i}$，那么以 $v$ 为子树，最多使用了 $i$ 个单位空间，此时如果保留 $u$ 节点，最多使用了 $i+1$ 个单位空间，不满足 $dp_{u,i}$ 的要求，所以 $u$ 节点必将会被删除，这时候后面的子节点无法通过 $u$ 联想 $v$。

但我们在处理最后一个通过联想得到的节点 $v$ 时，$u$ 节点可以被删除，那么贡献就可以是 $dp_{u,i} + t_i$，不一定要用原本的转移方程。

所以我们需要对于每个子节点，取最大的 $\min(dp_{v,i-1}+t_v,dp_{i,0},dp_{i,k}+r_i) - (dp_{u,i} + t_i)$，最后在 $dp_{v,i}$ 上减去即可。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

inline int read(){int x = 0, f = 1;char ch = getchar();while (ch < '0' || ch > '9'){if (ch == '-') f = -1; ch = getchar();}while (ch >= '0' && ch <= '9'){x = x * 10 + ch - 48; ch = getchar();}return x * f;}

int T;
int n, m, k, ans;
bool ned[100005]; // ned[i] 表示节点i是否被需要
vector<int> roots; // roots 存储所有根节点
int dp[100005][15]; // dp[i][j] 表示第i个节点，最多使用j个单位空间，要使以其为根的子树除自己外所有节点被完成的最少时间
vector<int> e[100005]; // e[i] 存储第i个节点的子节点
int p[100005], r[100005], t[100005], x[100005];

void dfs(int u, int fa)
{
    int maxx[15] = {}; // maxx[i] 表示转移dp[u][i]时，最多能省多少时间
    if(ned[u]) dp[u][0] = 1e18; // 被需要，不能不选

    for(int i : e[u]) // 遍历子节点
    {
        dfs(i, u); // 处理子节点

        if(!ned[u])
            dp[u][0] += min(dp[i][k] + r[i], dp[i][0]);
        dp[u][1] += min(dp[i][k] + r[i], dp[i][0]); //两种特殊情况

        for(int j = 2; j <= k; j++) // 遍历空间
        {
            int x = min({dp[i][0], dp[i][j-1] + t[i], dp[i][k] + r[i]}); 
            dp[u][j] += x; // 转移
            maxx[j] = max(maxx[j], x - (dp[i][j] + t[i])); // 考虑删除u节点的情况
        }
    }
    for(int j = 2; j <= k; j++)
        dp[u][j] -= maxx[j];
}

signed main()
{
    cin.tie(0)->sync_with_stdio(0);
    T = read();
    while(T--)
    {
        ans = 0;
        for(int i = 0; i < 100005; i++) e[i].clear();
        roots.clear();
        memset(p, 0, sizeof(p));
        memset(r, 0, sizeof(r));
        memset(t, 0, sizeof(t));
        memset(x, 0, sizeof(x));
        memset(ned, 0, sizeof(ned));
        memset(dp, 0, sizeof(dp));
        n = read(), m = read(), k = read();
        for(int i = 1; i <= n; i++) p[i] = read(), e[p[i]].push_back(i);
        for(int i = 1; i <= n; i++) r[i] = read();
        for(int i = 1; i <= n; i++) t[i] = read();
        for(int i = 1; i <= m; i++) x[i] = read(), ned[x[i]] = 1;
        for(int i = 1; i <= n; i++)
            if(p[i] == 0)
                roots.push_back(i);
        for(int i : roots)
            dfs(i, 0), ans += min(dp[i][k] + r[i], dp[i][0]); // 计算所有根节点的总和
        cout << ans << '\n';
    }
    return 0;
}
```
