> ECUST Programming Championship 2026 其他试题的官方题解参见[此合集](https://www.luogu.com.cn/article/ig81u5ts)。
> 
> 本题设计了 $\mathcal{O}(n)$ 预处理， $\mathcal{O}(1)$ 查询的算法，但线段树做法只要常数优秀亦可以通过，这题亦为 [Problem D 左灯右行 / Left & Right](https://www.luogu.com.cn/problem/P16396) 的交互器版本。

## 题意

给定 $n$ 个有向四元环 $N_i - N_{i + 1} - S_{i + 1} - S_i - N_i$, 给出边权和环方向，询问 $Q$ 组点之间的最短路。

## 解法

下面的讨论以向右讨论为基础，向左的情况是完全一样的就省略了。

画图观察可以发现以下两个事实：

- 从一列向右的出点（$U_i/D_i$ 中有向右出边的那个）向右走，走到另一列来自左的入点（$U_j/D_j$ 中有从左入边的那个），不经过重复点的情况下路径是唯一的。
- 我们把同向的环连在一起形成若干个极大的同向环块，同列点之间的最短路不会跨过环。

第一个结论是因为这些点都是必经点，割去任意一个我们要去的两个图就不连通。

第二个结论是因为若要离开同向环块，一定要经由跨环块列那一列的边至少两次，这一定比不上直接折返的。

因此由必经点的结论，把不同列的最短路拆成三段（同列在我们下面的处理下会更简单）：

- 从起点到同列向右的出点；
- 起点列右出点到终点列左入点；
- 终点列左入店到同列终点。



因此，我们总共需要处理两种查询，这分别对应了上面的两种性质：

- 从 $i$ 列的右出点到 $j$ 列的左入点的路径，对应上面三段的第二段。
- 同列之间的上下转移最短路，对应上面三段的第一段和第三段。

这里同列只需要调用第二个查询就行了。


两个查询都可以用线性 DP 预处理。

::::info[查询跨列]
我们用前缀和维护这个东西。

记 $e_i$ 表示 $1$ 列出点到 $i$ 列入点的距离， $i$ 列入点是从 $i - 1$ 号环进来的。
记 $s_i$ 表示 $1$ 列出点到 $i$ 列出点的距离， $i$ 列出点是从 $i$ 号环出去的。

转移有两种：

$$
  s_i = e_i +  \begin{cases}
    0, & \text{dir}(L_i) =  \text{dir}(L_{i + 1}),\\
    \min(r_{k - 1}, l_k), & \text{dir}(L_i) \ne\text{dir}(L_{i + 1}).\\
  \end{cases}
$$
$$
  e_{i + 1} = s_i +   \begin{cases}
    u_i, & \text{dir}(L_i) =  \text{O},\\
    d_i, & \text{dir}(L_i) = \text{I}.\\
  \end{cases}
$$

这样只需要依照
$$
  s_1 \rightarrow e_2 \rightarrow s_2 \rightarrow e_3 \ldots \rightarrow e_{n - 1} \rightarrow s_{n - 1} \rightarrow e_{n}
$$

转移即可，可得 $i$ 列右出点到 $j$ 列左入点代价即为 $e_j - s_i$。
::::

::::info[查询同列]
记 $f_i$ 为 $i$ 列从 $N_i \rightarrow S_i$ 的南下最短路，记 $g_i$ 为 $i$ 列从 $S_i \rightarrow N_i$ 的北上最短路。

此处我们每次只讨论一个环方向相同的连续段，按照方向是 O 处理，I 的情况是完全类似的，故略去。我们来用线性 DP 处理。

此时北岸只能东行而南岸只能西行，因此我们计算 $f_i$ 从东向西也即 $i$ 从大到小递推处理，注意第 $i$ 列左边是 $i - 1$ 环右边是 $i$ 环：

$$
  f_i = \min \begin{cases}
    r_{i - 1}, &i > 1;\\
    u_i + f_{i + 1} + d_i, &i < n.
  \end{cases}
$$

同理：
$$
  g_i = \min \begin{cases}
    l_i, & i < n;\\
    d_{i - 1} + g_{i  - 1} + u_{i - 1}, &i > 1.
  \end{cases}
$$
::::

最后我们把上面三个查询计算加起来就行了，注意我们需要预处理双向的情况。

总体预处理是线性的，查询是常数的。

::::success[STD Code]
```cpp
#include <bits/stdc++.h>
using ll = int64_t;
using std::cin, std::cout, std::endl, std::vector, std::pair;

void solve()
{
    int n, q;
    cin >> n >> q;
    vector<vector<int>> g(n - 1);
    vector<int> dir(n - 1);
    // UDLR
    // dir = 0: O, URDL, dir = 1: I, ULDR
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < 4; j++)
        {
            int x;
            cin >> x;
            g[i].push_back(x);
        }
    }
    std::string s;
    cin >> s;
    for (int i = 0; i < n - 1; i++)
    {
        if (s[i] == 'O')
            dir[i] = 0;
        else
            dir[i] = 1;
    }

    vector<ll> LS(n), RS(n);
    vector<ll> LE(n), RE(n);
    vector<ll> U(n, 1e18), D(n, 1e18);

    vector<int> EDepart(n), EArrive(n), WDepart(n), WArrive(n);
    for (int i = 0; i < n; i++)
    {
        if (i != 0)
        {
            if (dir[i - 1] == 0)
            {
                RE[i] = RS[i - 1] + g[i - 1][0];
                EArrive[i] = 0;
            }
            else
            {
                RE[i] = RS[i - 1] + g[i - 1][1];
                EArrive[i] = 1;
            }
        }
        if (i != n - 1)
        {
            if (dir[i] == 0)
            {
                EDepart[i] = 0;
            }
            else
            {
                EDepart[i] = 1;
            }
            if (i != 0 && dir[i - 1] == dir[i])
            {
                RS[i] = RE[i];
            }
            else
            {
                RS[i] = RE[i] + g[i][2];
                if (i != 0)
                    RS[i] = std::min(RS[i], RE[i] + g[i - 1][3]);
            }
        }
    }

    for (int i = n - 1; i >= 0; i--)
    {
        if (i != n - 1)
        {
            if (dir[i] == 0)
            {
                LE[i] = LS[i + 1] + g[i][1];
                WArrive[i] = 1;
            }
            else
            {
                LE[i] = LS[i + 1] + g[i][0];
                WArrive[i] = 0;
            }
        }
        if (i != 0)
        {
            if (dir[i - 1] == 0)
            {
                WDepart[i] = 1;
            }
            else
            {
                WDepart[i] = 0;
            }
            if (i != n - 1 && dir[i - 1] == dir[i])
            {
                LS[i] = LE[i];
            }
            else
            {
                LS[i] = LE[i] + g[i - 1][3];
                if (i != n - 1)
                    LS[i] = std::min(LS[i], LE[i] + g[i][2]);
            }
        }
    }

    auto OLoop = [&](int l, int r)
    {
        D[r + 1] = std::min<ll>(g[r][3], D[r + 1]);
        if (r + 1 < n - 1)
        {
            D[r + 1] = std::min<ll>(D[r + 1], g[r + 1][2]);
        }
        for (int i = r; i >= l; i--)
        {
            if (i != l)
                D[i] = std::min<ll>(g[i - 1][3], D[i]);
            D[i] = std::min<ll>(D[i], D[i + 1] + g[i][0] + g[i][1]);
        }
        U[l] = std::min<ll>(g[l][2], U[l]);
        if (l >= 1)
        {
            U[l] = std::min<ll>(U[l], g[l - 1][3]);
        }
        for (int i = l + 1; i <= r + 1; i++)
        {
            if (i != r + 1)
                U[i] = std::min<ll>(g[i][2], U[i]);
            U[i] = std::min<ll>(U[i], U[i - 1] + g[i - 1][0] + g[i - 1][1]);
        }
    };

    auto ILoop = [&](int l, int r)
    {
        D[l] = std::min<ll>(g[l][2], D[l]);
        if (l >= 1)
        {
            D[l] = std::min<ll>(D[l], g[l - 1][3]);
        }
        for (int i = l + 1; i <= r + 1; i++)
        {
            if (i != r + 1)
                D[i] = std::min<ll>(g[i][2], D[i]);
            D[i] = std::min<ll>(D[i], D[i - 1] + g[i - 1][0] + g[i - 1][1]);
        }
        U[r + 1] = std::min<ll>(g[r][3], U[r + 1]);
        if (r + 1 < n - 1)
        {
            U[r + 1] = std::min<ll>(U[r + 1], g[r + 1][2]);
        }
        for (int i = r; i >= l; i--)
        {
            if (i != l)
                U[i] = std::min<ll>(g[i - 1][3], U[i]);
            U[i] = std::min<ll>(U[i], U[i + 1] + g[i][0] + g[i][1]);
        }
    };
    int at = 0;
    for (int i = 0; i < n - 1; i++)
    {
        int st = at;
        if (at >= n - 1)
            break;
        while (at < n - 1 && dir[at] == dir[st])
            at += 1;
        if (dir[st] == 0)
            OLoop(st, at - 1);
        else
            ILoop(st, at - 1);
    }

    for (int i = 1; i <= q; i++)
    {
        char b1, b2;
        int x, y;
        cin >> b1 >> x >> b2 >> y;
        x -= 1;
        y -= 1;
        b1 = (b1 == 'N' ? 0 : 1);
        b2 = (b2 == 'N' ? 0 : 1);
        if (x < y)
        {
            ll cost = 0;
            if (b1 != EDepart[x])
            {
                cost += (b1 == 0) ? D[x] : U[x];
            }
            cost += RE[y] - RS[x];
            if (b2 != EArrive[y])
            {
                cost += (b2 == 0) ? U[y] : D[y];
            }
            cout << cost << endl;
        }
        if (x == y)
        {
            if (b1 != b2)
            {
                if (b1 == 0 && b2 == 1)
                {
                    cout << D[x] << endl;
                }
                else
                {
                    cout << U[x] << endl;
                }
            }
            else
            {
                cout << 0 << endl;
            }
        }
        if (x > y)
        {
            ll cost = 0;
            if (b1 != WDepart[x])
            {
                cost += (b1 == 0) ? D[x] : U[x];
            }
            cost += LE[y] - LS[x];
            if (b2 != WArrive[y])
            {
                cost += (b2 == 0) ? U[y] : D[y];
            }
            cout << cost << endl;
        }
    }

    return;
}

int main()
{
    std::ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int testcases = 1;
    cin >> testcases;
    for (int i = 1; i <= testcases; i++)
        solve();
}
```


::::
