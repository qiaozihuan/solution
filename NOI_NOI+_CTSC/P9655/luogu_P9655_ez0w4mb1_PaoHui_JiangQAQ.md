可能是第一次场紫。事实上这题并不难。我做法太抽象了，题解区好像没有和我做法相同的，遂写此题解。

看到括号序列想到经典做法，把左括号权值记成 $-1$ ，右括号记成 $1$ 。因为我想做树形 dp，又树形 dp 方向是儿子合并到根，但是题目描述的点集方向是从根到叶子，所以我们先把括号翻转一下，这样方向就统一成自叶子到根，下面记 $a_u$ 是 $u$ 点的权值。

我们手玩一下，考虑下面这棵树：

![树树树树树树树树树树树树树树树树树树树树树树树树](https://cdn.luogu.com.cn/upload/image_hosting/glgupzql.webp)

考虑其中深度为 $2$ 的那个点，下面画圈代表一条合法的路径：

![考虑考虑考虑考虑考虑考虑考虑考虑考虑考虑考虑考虑](https://cdn.luogu.com.cn/upload/image_hosting/kx1q5qh4.webp)

你发现像我上面这种画法虽然表现出来了路径的合法性，但是它不好向上转移，可能你没什么感觉，不过对比下面这种画法你应该可以明白：

![美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图美图](https://cdn.luogu.com.cn/upload/image_hosting/vsnke5ez.webp)

你会发现红色这条链可以继续向上延申，然后绿色和蓝色的链被这个点拦住了不能继续向上，也就是说绿色和蓝色的路径长度已经确定了，可以提前加上去，红色路径的长度虽然没有定下来，但是它只需要提前加上最底下那个点 $x$ 的深度 $dep_x$，它延申到某点 $u$ 时再减掉 $dep_u-1$ 即可（$dep_x-dep_u+1$ 就是其长度），并且容易发现这条红色路径可以随意钦定且至多有一个，下文称这样的红色路径为关键路径，蓝绿色为确定路径，于是我们设计 $dp$ 状态。

定义 $dp_{u,i}$ 代表以 $u$ 为根，那条关键路径的权值和为 $i$ 时，关键路径的最低点深度加上确定路径的长度之和的最大值。因为括号序列的经典性质，所以 $i$ 不可以取到负数。

考虑到一个 $u$ 的儿子 $v$ 的时候，转移方程如下：

$$
dp_{u,i}+dp_{v,i-a_u}-dep_u\times[dp_{u,i}>0]\to dp_{u,i},dp_{v,i-a_u}>0 
$$

$dep_u\times[dp_{u,i}>0]$ 这一项的作用就是当 $dp_{u,i}=0$ 时，直接钦定 $v$ 顶点的关键路径延申到 $u$，成为是 $u$ 顶点的关键路径，否则当 $dp_{u,i}>0$ 时，代表已经确定了关键路径，以 $v$ 顶点的关键路径会被拦住，所以得减去 $dep_u$ 确定这条路径的长度，说明其已成为一个确定路径。

算完儿子之后：

$$
dp_{u,a_u}=\max(dp_{u,a_u},dep_u),a_u=1
$$

这个也好理解，因为 $u$ 单点也可以作为一条关键路径。

答案也很好算：

$$
ans=\{dp_{u,0}-dep_u+1\}_{\max}
$$

于是我们得到 $O(n^2)$ 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
vector<int> e[500005];
int a[500005];
int f[5005][5005];
int dep[500005];
int ans;
int son[500005],mxdep[500005];
void cuttree(int u,int fa)
{
    dep[u] = dep[fa] + 1;
    for(int v : e[u])
    {
        if(v == fa) continue;
        cuttree(v,u);
        if(mxdep[v] > mxdep[son[u]]) son[u] = v; 
    }
    mxdep[u] = mxdep[son[u]] + 1;
}
void dfs(int u,int fa)
{
    for(int v : e[u])
    {
        if(v == fa) continue;
        dfs(v,u);
        for(int i = max(0ll,a[u]); i <= mxdep[v] + 1; i++)
            if(f[v][i - a[u]])
                f[u][i] += f[v][i - a[u]] - dep[u] * (f[u][i] > 0);
    }
    if(a[u] == 1) f[u][a[u]] = max(dep[u],f[u][a[u]]);
    ans = max(f[u][0] - dep[u] + 1,ans);
}
main()
{
    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        char ch;
        cin >> ch;
        if(ch == '(') a[i] = -1;
        else a[i] = 1;
    }
    for(int i = 1; i < n; i++) 
    {
        int u,v;
        cin >> u >> v;
        e[u].push_back(v),e[v].push_back(u);
    }
    cuttree(1,0);
    dfs(1,0);
    cout << ans;
}
```

代码中 $mxdep_u$ 代表 $u$ 子树的深度，我们注意到 $dp$ 的第二维不会超过 $mxdep_u + 1$，于是快乐的长链剖分优化即可。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
vector<int> e[500005];
int a[500005];
int buf[500005 * 4];
int *f[500005],*now = buf;
int dep[500005];
int ans;
int son[500005],mxdep[500005];
void cuttree(int u,int fa)
{
    dep[u] = dep[fa] + 1;
    for(int v : e[u])
    {
        if(v == fa) continue;
        cuttree(v,u);
        if(mxdep[v] > mxdep[son[u]]) son[u] = v; 
    }
    mxdep[u] = mxdep[son[u]] + 1;
}
void dfs(int u,int fa)
{
    if(son[u])
    {
        f[son[u]] = f[u] + a[u];
        dfs(son[u],u);
        if(a[u] == -1) f[son[u]][0] = 0;//注意清空这一个无用点的值，它可能会超过给它预留的空间导致贡献到错误的位置
    }
    for(int v : e[u])
    {
        if(v == fa || v == son[u]) continue;
        now += mxdep[v] + 2,f[v] = now,now += mxdep[v] + 2;
        dfs(v,u);
        for(int i = max(0ll,a[u]); i <= mxdep[v] + 1; i++)
            if(f[v][i - a[u]])
                f[u][i] += f[v][i - a[u]] - dep[u] * (f[u][i] > 0);
    }
    if(a[u] == 1) f[u][a[u]] = max(dep[u],f[u][a[u]]);
    ans = max(f[u][0] - dep[u] + 1,ans);
}
main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        char ch;
        cin >> ch;
        if(ch == '(') a[i] = -1;
        else a[i] = 1;
    }
    for(int i = 1; i < n; i++) 
    {
        int u,v;
        cin >> u >> v;
        e[u].emplace_back(v),e[v].emplace_back(u);
    }
    cuttree(1,0);
    now += mxdep[1] + 2,f[1] = now,now += mxdep[1] + 2;
    dfs(1,0);
    cout << ans;
}
```

可能我写的有点啰嗦了？本人表达能力是滚木喵，有不懂的地方或者对不上脑电波请 @ 我喵，很乐意被打扰喵，~~请狠狠的打扰我喵~~。
