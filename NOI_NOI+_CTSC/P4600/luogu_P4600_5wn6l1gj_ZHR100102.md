[Blog](https://www.cnblogs.com/zhr0102/p/19499887)

好久没写串串题了。可惜遇到了道没啥思维含量的典题。

题意可以转化为：给你一颗字典树，多次询问，每次询问给定两个点 $u, v$，问你字典树上 $\text{root}\to u$ 和 $\text{root}\to v$ 路径上的字符串 $S, T$ 的最长公共后缀的哈希值。

最长公共后缀容易想到 ACAM，因为其 fail 树具有良好的性质：节点 $u$ 的父亲为字典树上到根链的最长后缀对应的节点。

建出 fail 树后就是简单的了，直接求 $u, v$ 的 LCA，输出 LCA 处的哈希值即可。

时间复杂度 $O(|\sum| L + L \log L)$。如果求 LCA 使用的是树剖，需要注意在求重儿子的时候特判 $\text{son}_u = 0$ 的情况。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 1000005;
const ll mod = 1e9 + 7;
int n, q;
vector<string> ts;
vector<int> ys[N];
vector<int> g[N];
ll tw[N];
struct ACAM{
    int ch[N][26], ne[N], idx;
    void insert(string s, int id)
    {
        int p = 0, fa = 0;
        for(int i = 0; i < s.length(); i++)
        {
            fa = p;
            int c = s[i] - 'a';
            if(ch[p][c] == 0) ch[p][c] = ++idx;
            p = ch[p][c];
            tw[p] = (tw[fa] * 26 + c) % mod;
            ys[id].push_back(p);
        }
    }
    void build()
    {
        queue<int> q;
        for(int i = 0; i < 26; i++)
            if(ch[0][i])
                q.push(ch[0][i]);
        while(!q.empty())
        {
            int u = q.front();
            q.pop();
            for(int i = 0; i < 26; i++)
            {
                int v = ch[u][i];
                if(v)
                {
                    q.push(v);
                    ne[v] = ch[ne[u]][i];
                }
                else ch[u][i] = ch[ne[u]][i];
            }
        }
        for(int i = 1; i <= idx; i++) g[ne[i]].push_back(i);
    }
} acam;
int fa[N], top[N], sz[N], dep[N], son[N];
void dfs1(int u, int father)
{
    fa[u] = father; sz[u] = 1; dep[u] = dep[father] + 1;
    for(auto v : g[u])
    {
        dfs1(v, u);
        sz[u] += sz[v];
        if(son[u] == 0 || sz[v] > sz[son[u]]) son[u] = v;
    }
}
void dfs2(int u, int tp)
{
    top[u] = tp;
    if(son[u] == 0) return;
    dfs2(son[u], tp);
    for(auto v : g[u])
    {
        if(v == fa[u] || v == son[u]) continue;
        dfs2(v, v);
    }
}
int getlca(int u, int v)
{
    while(top[u] != top[v])
    {
        if(dep[top[u]] > dep[top[v]]) swap(u, v);
        v = fa[top[v]];
    }
    if(dep[u] > dep[v]) swap(u, v);
    return u;
}
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for(int i = 1; i <= n; i++)
    {
        string s;
        cin >> s;
        ts.push_back(s);
        acam.insert(s, i);
    }
    acam.build();    
    dfs1(0, 0);
    dfs2(0, 0);
    cin >> q;
    while(q--)
    {
        int a, b, c, d;
        cin >> a >> b >> c >> d;
        b--, d--;
        cout << tw[getlca(ys[a][b], ys[c][d])] << "\n";
    }
    return 0;
}
```
