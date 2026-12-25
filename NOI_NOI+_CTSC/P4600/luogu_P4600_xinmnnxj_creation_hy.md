虽然但是，倍增这不是能过吗，，

询问如果只有一个串就是 AC 自动机板子了嘛，后缀等于前缀的最长串的定义就是这个点的 fail。

那两个串根据 LCA 的定义不就是求 fail 树上的 LCA 吗。。。

然后用倍增就好了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
const int mod = 1e9 + 7;
int n, m, head[N], to[N], nxt[N], etot;
ll val[N];
vector<int> pos[N];
inline void link(int u, int v)
{
    to[etot] = v;
    nxt[etot] = head[u];
    head[u] = etot++;
}
struct ACAM
{
    int t[N][26], fail[N], tot;
    inline void insert(int id, string s)
    {
        int n = s.size();
        s = ' ' + s, pos[id].resize(n + 1);
        for (int i = 1, p = 0; i <= n; i++)
        {
            int c = s[i] - 'a';
            if (!t[p][c])
                val[t[p][c] = ++tot] = (val[p] * 26 + c) % mod;
            pos[id][i] = p = t[p][c];
        }
    }
    inline void build()
    {
        queue<int> q;
        for (int i = 0; i < 26; i++)
            if (t[0][i])
                q.emplace(t[0][i]);
        while (!q.empty())
        {
            int x = q.front();
            q.pop();
            link(fail[x], x);
            for (int i = 0; i < 26; i++)
                if (t[x][i])
                    fail[t[x][i]] = t[fail[x]][i], q.emplace(t[x][i]);
                else
                    t[x][i] = t[fail[x]][i];
        }
    }
} ac;
int g[N][20], dep[N];
inline void dfs(int x, int fa)
{
    g[x][0] = fa, dep[x] = dep[fa] + 1;
    for (int i = 1; i <= 19; i++)
        g[x][i] = g[g[x][i - 1]][i - 1];
    for (int i = head[x]; ~i; i = nxt[i])
        if (to[i] != fa)
            dfs(to[i], x);
}
inline int LCA(int x, int y)
{
    if (dep[x] < dep[y])
        swap(x, y);
    for (int i = 19; ~i; i--)
        if (dep[g[x][i]] >= dep[y])
            x = g[x][i];
    if (x == y)
        return x;
    for (int i = 19; ~i; i--)
        if (g[x][i] != g[y][i])
            x = g[x][i], y = g[y][i];
    return g[x][0];
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    memset(head, -1, sizeof(head));
    cin >> n;
    string s;
    for (int i = 1; i <= n; i++)
        cin >> s, ac.insert(i, s);
    ac.build();
    for (int i = head[0]; ~i; i = nxt[i])
        dfs(to[i], 0);
    cin >> m;
    while (m--)
    {
        int x1, x2, y1, y2;
        cin >> x1 >> y1 >> x2 >> y2;
        cout << val[LCA(pos[x1][y1], pos[x2][y2])] << '\n';
    }
    return 0;
}
```
