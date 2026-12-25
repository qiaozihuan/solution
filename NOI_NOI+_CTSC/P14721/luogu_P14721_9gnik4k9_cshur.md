问题在于如何判定一种方案合法，如果会判定，就会构造一种方案，并求出方案个数。k 的限制背包即可。

考虑一个河豚只会对父亲、自己、儿子节点造成影响。经过一些思考后，发现状态可以简化为：

* $f_{x,0}$：父亲节点必须有一个河豚给自己
* $f_{x,2}$：可以给一个河豚到父亲
* $f_{x,1}$：不需要父亲给，也不能给父亲

:::warning[注意]
如果一个节点需要河豚，那么必须**立刻**给他！所以如果 $x$ 的河豚由 $u$ 提供，那么**初始** $u$ 必须有河豚，而不能从哪里导过来。
:::

考虑转移，分两种情况。

### 1. 当前节点不放置河豚

则显然有：
* $f_{x,0}=\prod f_{u,1}$。
* $f_{x,1}=\prod (f_{u,1} + f_{u,2}) - \prod f_{u,1}$。
* $f_{x,2} = 0$。

### 2. 当前节点放置河豚

* 不需要来自父亲的补给，所以 $f_{x,0} = 0$
* 这个河豚可以给自己和父亲，当前节点需不需要河豚不重要，所以有 $f_{x,2}$ 为当前节点不放置河豚的方案之和。
* 可以有至多一个儿子与自己共享河豚，所以有 $f_{x,1}$ 为恰好存在一个儿子需要父亲补给，其余自给自足的方案数。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
constexpr int N = 6005;
constexpr ll mod = 998244353;
bool b1;

int n; vector<int> G[N];
int siz[N];

vector<array<ll,3> > f[N]; ll f1[N][3],g[N],f2[4][N],g2[4][N];
void dfs(int x,int fa)
{
    siz[x] = 1;
    for(int u : G[x]) if(u != fa) dfs(u,x),siz[x] += siz[u];
    f[x].resize(siz[x] + 5);
    
    f[x][0][0] = 1; int ssiz = 1;
    for(int u : G[x]) if(u != fa)
    {
        fill(g,g + ssiz + siz[u] + 1,0);
        for(int i = 0; i <= ssiz; i++)
            for(int j = 0; j <= siz[u]; j++)
                g[i + j] = (g[i + j] + f[x][i][0] * f[u][j][1] % mod) % mod;
        ssiz += siz[u];
        for(int i = 0; i <= ssiz; i++) f[x][i][0] = g[i];
    }
    f[x][0][1] = 1; ssiz = 1;
    for(int u : G[x]) if(u != fa)
    {
        fill(g,g + ssiz + siz[u] + 1,0);
        for(int i = 0; i <= ssiz; i++)
            for(int j = 0; j <= siz[u]; j++)
                g[i + j] = (g[i + j] + f[x][i][1] * (f[u][j][1] + f[u][j][2]) % mod) % mod;
        ssiz += siz[u];
        for(int i = 0; i <= ssiz; i++) f[x][i][1] = g[i];
    }
    for(int i = 0; i <= siz[x]; i++)
        f[x][i][1] = (f[x][i][1] - f[x][i][0]) % mod;
        
    memset(f1,0,sizeof(f1));
    for(int i = 0; i <= siz[x]; i++) f1[i][2] = (f[x][i][0] + f[x][i][1] + f[x][i][2]) % mod;
    memset(f2,0,sizeof(f2)); f2[0][0] = 1; ssiz = 1;
    for(int u : G[x]) if(u != fa)
    {
        for(int i = 0; i < 4; i++)
            fill(g2[i],g2[i] + siz[u] + ssiz + 1,0);
        for(int i = 0; i <= ssiz; i++)
            for(int j = 0; j <= siz[u]; j++)
            {
                for(int op2 : {1,3})
                    g2[op2][i + j] = (g2[op2][i + j] + f2[op2 ^ 1][i] * f[u][j][0] % mod) % mod;
                for(int op2 : {0,1,2,3})
                    g2[op2][i + j] = (g2[op2][i + j] + f2[op2][i] * f[u][j][1] % mod) % mod;
                for (int op2 = 0; op2 < 4; op2++)
                    g2[op2][i + j] = (g2[op2][i + j] + f2[op2][i] * f[u][j][2] % mod) % mod,
                    g2[op2 | 2][i + j] = (g2[op2 | 2][i + j] + f2[op2][i] * f[u][j][2] % mod) % mod;
            }
        ssiz += siz[u];
        for(int i = 0; i < 4; i++)
            memcpy(f2[i],g2[i],sizeof(ll) * (ssiz + 1));
    }
    for(int i = 0; i <= siz[x]; i++) f1[i][1] = (f1[i][1] + f2[1][i]) % mod;
    for(int op = 0; op <= 2; op++)
    for(int i = siz[x] - 1; i >= 0; i--)
        f1[i + 1][op] = f1[i][op];
      
    f1[0][0] = f1[0][1] = f1[0][2] = 0;
    for(int op = 0; op <= 2; op++)
    for(int i = 0; i <= siz[x]; i++)
        f[x][i][op] = (f[x][i][op] + f1[i][op]) % mod;
}

bool b2;

std::vector<int> solve(int nn, std::vector<int> U, std::vector<int> V)
{
    n = nn;
    for(int i = 1,u,v; i < n; i++)
        u = U[i - 1] + 1,v = V[i - 1] + 1,G[u].push_back(v),G[v].push_back(u);
    dfs(1,0);

    vector<int> ans;
    for(int i = 0; i <= n; i++)
        ans.push_back((f[1][i][1] + f[1][i][2] + 2ll * mod) % mod);
    return ans;
}
/*
0: 0-0, 2-0, 1-...
1: 
*/
:::
