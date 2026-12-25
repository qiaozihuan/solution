加训简单题！

下文令输入的最终序列 $B$，需要计数的初始序列为 $A$。

---

如果 $b_u = 0$，那么 $a_u$ 只可能为 $\texttt{OR} 0,\texttt{AND} 1 ,\texttt{AND} 0$，$b_u = 1$ 同理可以推出来三种。

下面先对 $b_u = 0$ 进行讨论：

由于 $\texttt{AND} 0$ 是不会变的，我们称它为**稳定节点**。

由于 $\texttt{AND} 1$ 初始不满足条件，我们称它们为**不稳定节点**。

由于 $\texttt{OR} 0$ 初始满足条件，但一不小心就会变得再也满足不了条件（$\texttt{OR} 1$），我们称它们为**敏感节点**。

对于一个点 $u$，如果存在节点 $v$ 与它有直接连边，且 $b_u \neq b_v$，我们称 $u$ 为**边界节点**。

下面我将给出初始序列合法的充要判定条件：

1. 不稳定节点和敏感节点不相邻。
2. 边界节点不能是敏感节点。
3. 同色连通块（针对 $B$ 序列）要么内部存在一个敏感节点或稳定节点；要么存在一个边界节点为不稳定节点，它向外连接的异色节点也是边界节点。

这个判定对于 $b_u=1$ 的情况是一样的。

设 $f_{u,0/1/2,0/1}$ 状态为仅考虑 $u$ 子树内， $u$ 的类型和 $u$ 所在连通块是否满足条件 3，满足状态所定的方案数。转移可以自己手推，也可以看我的代码验证。

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5+10,mod = 998244353;

int n;
int b[N];
vector<int> e[N];
int tp[N];
ll f[N][3][2];

void dfs(int u,int fa)
{
    for(int v:e[u])
    {
        if(v == fa) continue;
        if(b[v] != b[u]) tp[u] = tp[v] = 1;
        dfs(v,u);
    }
    if(!tp[u])
    {
        f[u][0][1] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            f[u][0][1] = f[u][0][1] * (f[v][0][1] + f[v][2][1]) % mod;
        }

        f[u][1][0] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            f[u][1][0] = f[u][1][0] * f[v][1][0] % mod;
        }
        f[u][1][1] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            f[u][1][1] = f[u][1][1] * (f[v][1][0] + f[v][1][1] + f[v][2][1]) % mod;
        }
        f[u][1][1] = (f[u][1][1] + mod - f[u][1][0]) % mod;

        f[u][2][1] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            ll sum=0;
            for(int o:{0,1,2}) for(int vis:{0,1}) sum += f[v][o][vis];
            f[u][2][1] = f[u][2][1] * sum % mod;
            // cerr << v << ' ' << sum << '\n';
        }
    }
    else
    {
        f[u][1][0] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            if(b[u] == b[v]) f[u][1][0] = f[u][1][0] * f[v][1][0] % mod;
            else f[u][1][0] = f[u][1][0] * f[v][2][1] % mod;
        }
        f[u][1][1] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            f[u][1][1] = f[u][1][1] * (f[v][1][0] + f[v][1][1] + f[v][2][1]) % mod;
        }
        f[u][1][1] = (f[u][1][1] + mod - f[u][1][0]) % mod;

        f[u][2][1] = 1;
        for(int v:e[u])
        {
            if(v == fa) continue;
            if(b[u] == b[v]) f[u][2][1] = f[u][2][1] * (f[v][0][1] + f[v][1][0] + f[v][1][1] + f[v][2][1]) % mod;
            else f[u][2][1] = f[u][2][1] * (f[v][1][1] + f[v][2][1]) % mod;
        }
    }
    // for(int i=0;i<3;i++)
    // {
    //     for(int j:{0,1})
    //     {
    //         if(f[u][i][j])
    //         cout << u << ' ' << i << ' ' << j << ' ' << f[u][i][j] << '\n';
    //     }
    // }
}

int main()
{
    cin >> n;
    for(int i=1;i<=n;i++)
    {
        cin >> b[i];
    }
    for(int i=1,u,v;i<n;i++)
    {
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs(1,0);
    ll ans=0;
    for(int i=0;i<3;i++) ans = (ans + f[1][i][1]) % mod;
    cout << ans;
}
```

::::
