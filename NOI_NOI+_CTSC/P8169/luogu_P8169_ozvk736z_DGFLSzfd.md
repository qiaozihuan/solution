## 思路

Sub1 是统计一下 `o` 的个数。Sub2 是跑一遍广搜看可达性。其它的部分分意义不大，做法很接近正解的思路了。

题目非常良心的给了五个样例，并做了详细的解释，基本上看完就有思路了。

大概可以通过这些样例得到想法：
- 样例四，可以通过周边环境确定起点从而分别做最优决策。
- 样例二，答案总是以最坏的情况来算，所以走动策略应该对于任意一起点来说是安全的。比如，假设有两个起点，第一步要往上走，那么两个起点的上方都必须不是墙和炸弹。
- 样例五，样例二和样例四所结合。展现了一种先走一些位置从而分辨起点再分别走的策略。

正解呼之欲出。定义一个状态 $({S,x,y})$ 进行广搜，$S$ 表示当前情况下可能的起点集合，$x$、$y$ 表示起点的相对位移。

转移有两个维度：

一种是**位置上的转移**，$(S, x, y) \longrightarrow (S, x + dx, y + dy)$。

需要满足 $\forall (s_x, s_y) \in S,\ G(s_x + x + dx, s_y + y + dy) \notin \{\texttt{\#}, \texttt{X}\}$。  
其中四个移动方向为 $(dx, dy) \in \{(-1, 0), (1, 0), (0, -1), (0, 1)\}$，网格矩阵为 $G$。

因为只要有一个可能的起点这么走不行，那么最坏情况下，起点是它，这个走法就不行，不论其它的可能起点行不行。

一种是**做 $S$ 的转移（分裂**）。通过周边特征的不同，我们可以缩小可能的起点范围。

记 $H(r, c)$ 为位置 $(r, c)$ 处 $3 \times 3$ 视野的特征码（三进制压缩一下，注意 `S`、`X` 和 `.` 视为相同）。当前状态 $(S, x, y)$ 能够触发集合分裂的充要条件是：

$$\exists (s_x, s_y), (t_x, t_y) \in S,\quad H(s_x + x, s_y + y) \neq H(t_x + x, t_y + y)$$

满足该条件时，按特征码 $v$ 将 $S$ 划分为若干非空等价类：

$$S_v = \left\{ (s_x, s_y) \in S \;\middle\vert{}\; H(s_x + x, s_y + y) = v \right\}$$

由于安全区域内可无损回溯至起点，状态转移为：

$$(S, x, y) \longrightarrow (S_v, 0, 0), \quad \forall S_v \neq \emptyset$$

**分裂集合应该优先于位置上的转移**。因为分裂出来的集合移动的灵活度是大于等于原来的。

如何统计答案？两种思路。

可以直接标记每个起点可达的位置，在 BFS 的时候顺便做了。

也可以递归处理。说人话就是让分裂到不能分的 $S$ 算捡钱贡献。

每次分裂相当于是重新 BFS，设 $\text{solve}(S)$ 表示当前候选起点集合为 $S$ 时的答案。在从 $(S, 0, 0)$ 开始的 BFS 中：

- 若触发分裂：$\text{solve}(S) = \min_{1 \le i \le k} \text{solve}(S_i)$

- 若未触发分裂：BFS 结束时，说明安全区 $R(S)$ 内所有起点的视野完全一致，无法再获取更多信息。此时任取一个代表元 $u_0 \in S$，直接统计 $R(S)$ 内金币数量即可：
  $$\text{solve}(S) = \sum_{(x, y) \in R(S)} \left[ G(s_{x, u_0} + x,\ s_{y, u_0} + y) = \texttt{o} \right]$$


处理上有些技巧。相对位移 $(x, y)$ 可能为负，实现时可以任取 $u_0 \in S$，直接用 $u_0$ 的绝对坐标 $(s_{x, u_0} + x,\ s_{y, u_0} + y)$ 作为 $vis$ 数组下标，并配合时间戳避免每次初始化。

单次 BFS 耗时 $O(SNM)$。递归树最坏为每次仅剥离 $1$ 个起点的链，总时间复杂度为 $O(S^2NM)$。写到这其实足够了，兼顾了复杂度和代码的实现难度。

通过位运算同时优化合法性检查和集合分裂判断，可以达到 $O(SNM)$。但事实上这么说不严谨，应该写作 $O(\lceil \frac{S^2}{\omega} \rceil NM) $ 才对。本题 $S \le 60 < \omega = 64$，才直接退化成了 $O(NMS)$。

## 代码
代码是 $O(S^2NM)$ 的版本。
::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 405, S = 61;
int dx[4] = {-1, 1, 0, 0}, dy[4] = {0, 0, -1, 1};
vector<int> sx, sy;
int n, m, tim, vis[N][N], code[N][N];
char g[N][N];

int solve(vector<int> c)
{
    tim++;
    int u0 = c[0];
    queue<pair<int, int>> q;
    q.push({sx[u0], sy[u0]});
    vis[sx[u0]][sy[u0]] = tim;
    int coin = 0;
    
    while (!q.empty())
    {
        auto [x, y] = q.front();
        q.pop();
        int ox = x - sx[u0], oy = y - sy[u0];
        if (c.size() > 1)
        {
            bool diff = false;
            int base = code[x][y];
            for (int u : c)
            {
                if (code[sx[u] + ox][sy[u] + oy] != base)
                {
                    diff = true;
                    break;
                }
            }
            if (diff)
            {
                map<int, vector<int>> mp;
                for (int u : c)
                    mp[code[sx[u] + ox][sy[u] + oy]].push_back(u);
                int ans = 1e9;
                for (auto &[k, sub] : mp)
                    ans = min(ans, solve(sub));
                return ans;
            }
        }
        if (g[x][y] == 'o')
            coin++;
        for (int d = 0; d < 4; d++)
        {
            int nx = x + dx[d], ny = y + dy[d];
            if (vis[nx][ny] == tim)
                continue;
            bool ok = true;
            for (int u : c)
            {
                char ch = g[sx[u] + ox + dx[d]][sy[u] + oy + dy[d]];
                if (ch == '#' or ch == 'X')
                {
                    ok = false;
                    break;
                }
            }
            if (ok)
            {
                vis[nx][ny] = tim;
                q.push({nx, ny});
            }
        }
    }
    return coin;
}
int dx8[] = {0, 1, 0, -1, 1, 1, -1, -1, 0}, dy8[] = {1, 0, -1, 0, 1, -1, 1, -1, 0};

int main()
{
    cin.tie(0)->sync_with_stdio(0);
    int n, m;
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            cin >> g[i][j];
            if (g[i][j] == 'S')
            {
                sx.push_back(i);
                sy.push_back(j);
            }
        }
    }

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            int res = 0;
            for (int d = 0; d < 9; d++)
            {
                int x = i + dx8[d], y = j + dy8[d];
                int val;
                if (g[x][y] == '.' or g[x][y] == 'S' or g[x][y] == 'X')
                    val = 0;
                else if (g[x][y] == 'o')
                    val = 1;
                else
                    val = 2;
                res = res * 3 + val;
            }
            code[i][j] = res;
        }
    }
    int k = sx.size();
    vector<int> tmp;
    for (int i = 0; i < k; i++)
        tmp.push_back(i);

    cout << solve(tmp);

    return 0;
}

```

::::

赛时忘删测试，暴砍 0 分。
