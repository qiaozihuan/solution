## 题解
首先，看到题目数据范围很小，不难想到**状态压缩**。有一个朴素的想法就是设 $f_{i, j, s}$ 表示当前进行到第 $i$ 个数，前十个字母状态为 $j$，已经匹配的子串集合为 $s$。这个时候转移是顺理成章的，但是状态 $j$ 的**时空复杂度**都很高，导致三维状态时空复杂度很高。所以，这个时候我们要想着将 $j$ 降维，那么对于字符串的题无非就那几种方法，这里我们可以用 **AC** **自动机**这个利器，它常常很方便用于这种**需要出现关键词**的状态转移，那么此时我们就设 $j$ 表示在自动机上的位置，然后有转移：
$$
  f_{i, tr_{j, k}, s | st_{tr_{j, k}}} = f_{i, tr_{j, k}, s | st_{tr_{j, k}}} + f_{i, j, k}
$$
其中 $tr_{j, k}$ 数组表示的是 $\operatorname{trie}$ 图上的边，$st_{i}$ 表示的是节点 $i$ 的可以满足的点集合。



所以说我们只要建立出自动机，然后枚举状态刷表即可。但是本题很毒瘤的是它还要输出状态，所以说我们还要先进行**记忆化搜索**，找出所有**合法状态**，然后再暴搜一遍，根据合法状态转移输出方案。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 30;
int n, m;
int tr[N * 15][26], ne[N * 15], idx;
int q[N * 15];
int st[N * 15];
bool vis[N][N * 15][1 << 10];
int f[N][N * 15][1 << 10], g[N][N * 15][1 << 10];
char s[N], ans[45];


void insert(int pos, char s[])
{
    int p = 0;
    for (int i = 1; s[i]; i ++ )
    {
        int& t = tr[p][s[i] - 'a'];
        if (!t) t = ++ idx;
        p = t;
    }
    st[p] |= 1 << pos;
}

void build()
{
    int tt = -1, hh = 0;
    for (int i = 0; i < 26; i ++ ) if (tr[0][i]) q[ ++ tt] = tr[0][i];
    while (hh <= tt)
    {
        int t = q[hh ++ ];
        for (int i = 0; i < 26; i ++ )
        {
            int& p = tr[t][i];
            if (!p) p = tr[ne[t]][i];
            else 
            {
                ne[p] = tr[ne[t]][i];
                st[p] |= st[ne[p]];
                q[ ++ tt] = p;
            }
        }
    }
}

bool dfs(int i, int j, int state) 
{
    if (vis[i][j][state]) return g[i][j][state];
    vis[i][j][state] = true;
    if (i == n) return g[i][j][state] = (state == (1 << m) - 1);
    for (int k = 0; k < 26; k++) 
    {
        int nj = tr[j][k];
        int ns = state | st[nj];
        g[i][j][state] |= dfs(i + 1, nj, ns);
    }
    return g[i][j][state];
}

void dfs2(int i, int j, int state) 
{
    if (i == n) 
    {
        for (int i = 1; i <= n; i ++ ) cout << ans[i];
        cout << endl;
        return;
    }
    for (int k = 0; k < 26; k ++ ) 
    {
        int nj = tr[j][k];
        int ns = state | st[nj];
        if (g[i + 1][nj][ns]) 
        {
            ans[i + 1] = k + 'a';
            dfs2(i + 1, nj, ns);
        }
    }
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for (int i = 0; i < m; i ++ )
    {
        cin >> s + 1;
        insert(i, s);
    }

    build();

    f[0][0][0] = 1;
    for (int i = 0; i < n; i ++ )
        for (int j = 0; j <= idx; j ++ )
            for (int s = 0; s < (1 << m); s ++ )
                if (f[i][j][s])
                    for (int k = 0; k < 26; k ++ )
                        f[i + 1][tr[j][k]][s | st[tr[j][k]]] += f[i][j][s];
    int res = 0;
    for (int i = 0; i <= idx; i ++ ) res += f[n][i][(1 << m) - 1];
    cout << res << endl;
    if (res <= 42) dfs(0, 0, 0), dfs2(0, 0, 0);
    return 0;
}
```
