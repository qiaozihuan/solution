[P4649 [IOI2007] training 训练路径](https://www.luogu.com.cn/problem/P4649)

之前就想着能不能出一道树上状压 DP，一直没有好的想法，然后就发现 IOI 十几年前就出过了，菜菜子一枚，~~这种题果然和我想得一样毒瘤~~。

题目大意：给一棵树和一些非树边，非树边有权值可以删去，要求最终的图不存在长度为偶数的简单环，要求保留边的总权值最小。

首先简单分析一下题目就可以发现如果某一条非树边连接的两个点之间的距离为奇数那一定需要设置路障，否则直接就是一个偶环，再者如果两个非树边在树上的路径有交集，那也需要删去一个，证明大概就是单独看两条边和树边组成的环都是奇环，拼起来后总边数为偶数（这里重边算两条），然后把重边删掉，每一条重边对应两条边，所以最后的环一定是一个偶环。

所以我们稍微处理了这颗树后（把不能保留的非树边去掉），要求的就是保留的非树边总权值最大。

然后就是神仙的树上状压 DP 了。

最简单的思路是设 $f_i$ 表示只考虑 $i$ 子树内部的最大权值和，然后套路的把一条非树边放到 LCA 处考虑，然后~~看题解~~会发现转移时需要路径上的点**不考虑**某个儿子的 DP 值，然后发现可以状压儿子，即设 $f_{i,S}$ 表示在 $i$ 的子树中不考虑 $S$ 中的儿子所保留的最大权值和。

转移就是（此处借用[大佬](https://www.luogu.com.cn/article/k9hipwth)的$\LaTeX$）

$$f_{(i,S)}=\max f_{(i,S|x|y)}+val，\{ S| x\notin S, y\notin S\}$$

这里的 $val$ 是对于非树边的两端点 $u,v$，它们的$f_{u,0},f_{v, 0}$加上在两点间路径上除两端点和 LCA 的其他点不考虑某个儿子的 DP 值，这个儿子就是包含 $u$ 或者 $v$ 的那个儿子。

时间复杂度为 $\Theta (m2^{10}+mn)$。

```cpp

#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>

using namespace std;

const int N = 1010, M = 5010, S = 1 << 10;

int n, m;
int rid[N], rk[N];
int h[N], e[N << 1], ne[N << 1], idx;
int fa[N][10], dep[N];
int f[N][S];
struct Node
{
    int a, b, c;
} edge[M];
vector<int> g[N];

void add(int a, int b)
{
    e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs_lca(int u, int p)
{
    dep[u] = dep[p] + 1, fa[u][0] = p;
    for (int k = 1; k <= 9; k ++ )
        fa[u][k] = fa[fa[u][k - 1]][k - 1];
    for (int i = h[u]; ~i; i = ne[i])
        if (e[i] != p) dfs_lca(e[i], u);
}

int lca(int a, int b)
{
    if (dep[a] < dep[b]) swap(a, b);
    for (int k = 9; k >= 0; k -- )
        if (dep[fa[a][k]] >= dep[b])
            a = fa[a][k];
    if (a == b) return a;
    for (int k = 9; k >= 0; k -- )
        if (fa[a][k] != fa[b][k])
            a = fa[a][k], b = fa[b][k];
    return fa[a][0];
}

void dfs(int u)
{
    for (int i = h[u]; ~i; i = ne[i])
        if (e[i] != fa[u][0]) dfs(e[i]);
    int cnt = 0;
    for (int i = h[u]; ~i; i = ne[i])
    {
        int ver = e[i];
        if (ver != fa[u][0])
            rid[ver] = 1 << cnt, rk[cnt ++ ] = ver;
    }
    
    for (int i = 0; i < 1 << cnt; i ++ )
        for (int j = 0; j < cnt; j ++ )
            if (!(i >> j & 1))
                f[u][i] += f[rk[j]][0];
    for (int  t : g[u])
    {
        int a = edge[t].a, b = edge[t].b, c = edge[t].c;
        if (a != u)
        {
            c += f[a][0];
            while (fa[a][0] != u)
                c += f[fa[a][0]][rid[a]], a = fa[a][0];
        }
        if (b != u)
        {
            c += f[b][0];
            while (fa[b][0] != u)
                c += f[fa[b][0]][rid[b]], b = fa[b][0];
        }
        for (int i = 0; i < 1 << cnt; i ++ )
            if ((i & rid[a]) + (i & rid[b]) == 0)
                f[u][i] = max(f[u][i], f[u][i | rid[a] | rid[b]] + c);
    }
}

int main()
{
    scanf("%d%d", &n, &m);
    memset(h, -1, sizeof h);
    int res = 0, pm = 0;
    for (int i = 1; i <= m; i ++ )
    {
        int a, b, c;
        scanf("%d%d%d", &a, &b, &c);
        if (!c) add(a, b), add(b, a);
        else edge[ ++ pm] = {a, b, c}, res += c;
    }
    
    dfs_lca(1, 0), m = pm;
    for (int i = 1; i <= m; i ++ )
    {
        int a = edge[i].a, b = edge[i].b, t = lca(a, b);
        if ((dep[a] + dep[b] - 2 * dep[t]) % 2 == 0)
            g[t].push_back(i);
    }
    
    dfs(1);
    
    cout << res - f[1][0] << endl;
    
    return 0;
}

```
