首先注意到这是一棵森林。

如果不是树，无解输出 $-1$ 就好了。

考虑树情况，还要求方案数。

显然 DP，我们构造答案的上界。

::::success[构造方法]
比较显然，树剖是一种方法
::::
答案上界是 $\log$ 级别的，不妨将其放入状态。

状态还有一维肯定是当前在那个子树

然后还不够，还有一个限制是每个点只能在一条线上。

加一维表示当前子树根向子树内多少个点连了边。

显然这一维的范围是 $0 \sim 2$。

转移其实就是说不往子树里修，不便利度要加一。

转移完这是一个做个前缀和就好了。

::::error[坑点]
判断一个答案是否有解的方法是看有没有合法方案，所以注意取模时刚好等于模数或其倍数时，取模成模数。
::::

## Code:
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
const int LN=19;
int f[N][LN][3],n,m,p;
vector <int> e[N];
inline void mod(int &x)
{
    x=(x-1)%p+1;
}
void dfs(int u,int fa)
{
    for(int i=1;i<=18;i++) f[u][i][0]=1;
    for(int i=0;i<e[u].size();i++)
    {
        int v=e[u][i];
        if(v==fa) continue;
        dfs(v,u);
        for(int j=1;j<=18;j++)
        {
            f[u][j][2]=f[v][j-1][2]*f[u][j][2]+f[v][j][1]*f[u][j][1];mod(f[u][j][2]);
            f[u][j][1]=f[v][j-1][2]*f[u][j][1]+f[v][j][1]*f[u][j][0];mod(f[u][j][1]);
            f[u][j][0]=f[v][j-1][2]*f[u][j][0];mod(f[u][j][0]);
        }
    }
    for(int j=1;j<=18;j++)
    {
        f[u][j][1]+=f[u][j][0];mod(f[u][j][1]);
        f[u][j][2]+=f[u][j][1];mod(f[u][j][2]);
    }
}
signed main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n>>m>>p;
    if(m!=n-1) 
    {
        cout<<-1<<'\n'<<-1;
        exit(0);
    }
    for(int i=1;i<=m;i++)
    {
        int u,v;cin>>u>>v;
        e[u].push_back(v);e[v].push_back(u);
    }
    dfs(1,0);
    for(int i=1;i<=18;i++)
    {
        if(f[1][i][2])
        {
            cout<<i-1<<'\n'<<f[1][i][2]%p;
            exit(0);
        }
    }
    return 0;
}
```

[AC记录](https://www.luogu.com.cn/record/297108133)
