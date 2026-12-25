最好的最坏，考虑二分答案。

那么接下来问题变为，每个学生可以选择 $2$ 个老师其中的一个，并且印象超过一定数值的一定不能选同一个老师。

很经典的 2-SAT 问题，具体的，我们不关心是具体是哪个老师，都用 $0$ 和 $1$ 代替，建图的时候把不能选的那个老师特判掉即可（即不建边）。

::::info[关于 2-SAT 问题]
符号约定：$\vee$ 表示逻辑或，$\neg$ 表示逻辑非。

有如下一个问题：有 $n$ 个变量 $x_1,x_2,x_3,\dots,x_n$，有若干个限制，每个要求如下：若 $x_i$ 为 $y_1$ 时 $x_j$ 必须为 $y_2$。

另外这里说一句，这个是大部分题目的建模本质，例如限制是 $x_i\vee x_j$，可以转化为 $x_i$ 为假是 $x_j$ 必须为真，$x_j$ 为假时 $x_i$ 必须为真。

考虑把每个点拆成 $x_i$ 和 $\neg x_i$，对于一个限制，即 $x_i$ 为 $y_1$ 时 $x_j$ 必须为 $y_2$，我们将对应的 $i$ 和 $j$ 连边（$x_i$ 对应真，$\neg x_i$ 对应假，选择哪个由 $y$ 决定）。

那么你可以得到一个类似可以拓扑排序的结构，但是显然存在环，不能拓扑排序。显然对于强连通分量，如果知道其中任意一个点，可以推出分量内的其他所有点。

于是对原图缩点。显然如果 $x_i$ 和 $\neg x_i$ 在一个连通分量内直接无解。

否则考虑缩完点后这个 DAG 的拓扑序，对于一组 $x_i,\neg x_i$，肯定不能让其中一个约束到另外一个，那么直接选择拓扑序大的那一个即可。

:::success[洛谷上 2-SAT 模板题的代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
bool vis[N << 1];
int top, stk[N << 1];
int n, m, cntscc, scc[N << 1];
vector<int> g[N << 1], ng[N << 1];
void dfs1(int u)
{
    vis[u] = 1;
    for(auto v : g[u])
    {
        if(!vis[v]) dfs1(v);
    }
    stk[++top] = u;
    return;
}
void dfs2(int u, int col)
{
    scc[u] = col;
    for(auto v : ng[u])
    {
        if(!scc[v]) dfs2(v, col);
    }
    return;
}
void Kosaraju()
{
    for(int i = 1; i <= (n << 1); i++) 
    {
        if(!vis[i]) dfs1(i);
    }
    while(top) 
    {
        int x = stk[top--];
        if(!scc[x]) dfs2(x, ++cntscc);
    }
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n >> m;
    for(int id = 1, i, a, j, b; id <= m; id++)
    {
        cin >> i >> a >> j >> b;
        auto get = [&](int x, bool v)
        {
            return (v ? x : x + n);
        };
        g[get(i, !a)].push_back(get(j, b)), g[get(j, !b)].push_back(get(i, a));
        ng[get(j, b)].push_back(get(i, !a)), ng[get(i, a)].push_back(get(j, !b));
    }
    Kosaraju();
    for(int i = 1; i <= n; i++)
    {
        if(scc[i] == scc[i + n])
        {
            cout << "IMPOSSIBLE";
            return 0;
        }
    }
    cout << "POSSIBLE\n";
    for(int i = 1; i <= n; cout << (scc[i] > scc[i + n]) << " ", i++);
    return 0;
}
```
:::

注：对于 Kosaraju，因为是先在正图是跑的，按照**出栈顺序**在反图上跑，所以所在强连通分量编号大的必然离源点远。

请大家在写代码的时候动脑子。这不能简单的背下来，要会理解算法，因为这里 Tarjan 是反过来的，但是我习惯用 Kosaraju 缩点。
::::

对于本题，直接枚举所有学生建图即可，时间复杂度 $O(n^2\log n)$。我相信就多套了一层二分不用放代码的。
