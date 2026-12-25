只要眼睛没有瞎都可以做出来吧这题。

题目告诉了我们一个非常重要的性质：陆地和水域都联通。

也就是不会存在陆地把水域包起来的情况。

显然行和列是两个一样的问题，可以只考虑一个，另一个一样的做法。

只考虑行，观察特殊性质，这启示我们把一行中连续的格子当作一个整体看。

当作一个整体后，如果这两块联通，我们就在这两块之间建一条边，因为前面的性质，这其中必然不存在环，也就是一棵树。

这里我没看到那个性质卡了好久。所以做题还是要仔细。

而这两个点在行上的移动步数就是这棵树上两个点所在块的距离，求 LCA 即可。

列同理，再建一棵树就行了。

代码很好写吧。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e3 + 5;
int n, q;
bool a[N][N];
set<pair<int, int>> r, c;
vector<int> rg[N * N], cg[N * N];
int lgr, depr[N * N], fr[N * N][22];
int lgc, depc[N * N], fc[N * N][22];
int totr, totc, rid[N * N], cid[N * N];
int id(int x, int y)
{
    return (x - 1) * n + y;
}
void dfsr(int u, int fa)
{
    fr[u][0] = fa;
    depr[u] = depr[fa] + 1;
    for(auto v : rg[u])
    {
        if(v == fa) continue;
        dfsr(v, u);
    }
    return;
}
void dfsc(int u, int fa)
{
    fc[u][0] = fa;
    depc[u] = depc[fa] + 1;
    for(auto v : cg[u])
    {
        if(v == fa) continue;
        dfsc(v, u);
    }
    return;
}
void init()
{
    lgr = __lg(totr), lgc = __lg(totc);
    for(int j = 1; j <= lgr; j++)
    {
        for(int i = 1; i <= totr; i++) fr[i][j] = fr[fr[i][j - 1]][j - 1];
    }
    for(int j = 1; j <= lgc; j++)
    {
        for(int i = 1; i <= totc; i++) fc[i][j] = fc[fc[i][j - 1]][j - 1];
    }
    return;
}
int lcar(int u, int v)
{
    if(depr[u] < depr[v]) swap(u, v);
    if(depr[u] != depr[v])
    {
        for(int i = lgr; i >= 0; i--)
        {
            if(depr[fr[u][i]] >= depr[v]) u = fr[u][i];
        }
    }
    if(u == v) return u;
    for(int i = lgr; i >= 0; i--)
    {
        if(fr[u][i] != fr[v][i]) u = fr[u][i], v = fr[v][i];
    }
    return fr[u][0];
}
int lcac(int u, int v)
{
    if(depc[u] < depc[v]) swap(u, v);
    if(depc[u] != depc[v])
    {
        for(int i = lgc; i >= 0; i--)
        {
            if(depc[fc[u][i]] >= depc[v]) u = fc[u][i];
        }
    }
    if(u == v) return u;
    for(int i = lgc; i >= 0; i--)
    {
        if(fc[u][i] != fc[v][i]) u = fc[u][i], v = fc[v][i];
    }
    return fc[u][0];
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> q;
    for(int i = 1; i <= n; i++) 
    {
        for(int j = 1; j <= n; j++)
        {
            char c;
            cin >> c;
            a[i][j] = c == '#';
        }
    }
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= n; j++)
        {
            if(!a[i][j]) continue;
            if(a[i][j - 1]) rid[id(i, j)] = totr;
            else rid[id(i, j)] = ++totr;
            if(i > 1 && a[i - 1][j]) r.insert({rid[id(i - 1, j)], rid[id(i, j)]});
        }
    }
    for(auto [u, v] : r)
    {
        rg[u].push_back(v);
        rg[v].push_back(u);
    }
    for(int j = 1; j <= n; j++)
    {
        for(int i = 1; i <= n; i++)
        {
            if(!a[i][j]) continue;
            if(a[i - 1][j]) cid[id(i, j)] = totc;
            else cid[id(i, j)] = ++totc;
            if(j > 1 && a[i][j - 1]) c.insert({cid[id(i, j - 1)], cid[id(i, j)]});
        }
    }
    for(auto [u, v] : c)
    {
        cg[u].push_back(v);
        cg[v].push_back(u);
    }
    dfsr(1, 0), dfsc(1, 0);
    init();
    while(q--)
    {
        int r1, c1, r2, c2;
        cin >> r1 >> c1 >> r2 >> c2;
        int rid1 = rid[id(r1, c1)], rid2 = rid[id(r2, c2)];
        int cid1 = cid[id(r1, c1)], cid2 = cid[id(r2, c2)]; 
        cout << depr[rid1] + depr[rid2] - 2 * depr[lcar(rid1, rid2)] + depc[cid1] + depc[cid2] - 2 * depc[lcac(cid1, cid2)] << "\n";
    }
    return 0;
}
```
:::
