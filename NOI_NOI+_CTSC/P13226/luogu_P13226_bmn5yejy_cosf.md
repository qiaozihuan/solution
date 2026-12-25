很好的网络流建模题。

可以把每一个单词看作一条多向“边”，它可以连接所有出现它的句子。那么我们就是要删掉尽量少的单词，使得 $1, 2$ 不连通。

最优路径中每个单词显然至多经过一次。于是就有一个较为简易的建模：

- 每个句子 $S$ 拆成左右部点 $S_\text{E}, S_\text{F}$。
- 每个单词 $W$ 拆成 $W_{\text{E}}, W_{\text{F}}$。
- $W_\text{E}$ 向 $W_\text{F}$ 连容量为 $1$ 的边。
- $S_\text{E}$ 向出现过的单词对应的 $W_\text{E}$ 连容量为 $+\infty$ 的边。
- $W_\text{F}$ 向包含它的句子对应的 $S_\text F$ 连容量为 $+\infty$ 的边。
- $S_\text F$ 向 $S_\text E$ 连容量为 $+\infty$ 的边。

容易发现这个图的 $S_{1, \text{E}} - S_{2, \text{F}}$ 最小割就是需要删除的单词数量。

运算量大概是 $25 \times (10^4)^3$，但是由于是网络流，所以就不用管了。

```cpp
#include <algorithm>
#include <iostream>
#include <sstream>
#include <queue>
#include <set>
#include <map>
using namespace std;

#define MAXN 205
#define MAXM 10005
#define MAXE 20005

int n, m;

set<string> val[MAXN];
map<string, int> id;
int nid = 0;

struct Edge
{
    int u, v, f;
} e[MAXE << 2];
int h[MAXM];
int idx = 1;

int s, t;

void add(int u, int v, int f)
{
    e[++idx] = {h[u], v, f};
    h[u] = idx;
    e[++idx] = {h[v], u, 0};
    h[v] = idx;
}

int d[MAXM], c[MAXM];

bool bfs()
{
    fill(d + 1, d + nid + 1, 0);
    queue<int> q;
    q.push(s);
    d[s] = 1;
    while (!q.empty())
    {
        int u = q.front();
        q.pop();
        for (int i = h[u]; i; i = e[i].u)
        {
            if (e[i].f && !d[e[i].v])
            {
                d[e[i].v] = d[u] + 1;
                q.push(e[i].v);
            }
        }
    }
    return d[t];
}

int dfs(int p, int f)
{
    if (p == t || !f)
    {
        return f;
    }
    int r = 0;
    for (int &i = c[p]; i; i = e[i].u)
    {
        if (e[i].f && d[e[i].v] == d[p] + 1)
        {
            int v = dfs(e[i].v, min(f - r, e[i].f));
            if (v == 0)
            {
                d[e[i].v] = 0;
            }
            e[i].f -= v;
            e[i ^ 1].f += v;
            r += v;
            if (r == f)
            {
                return r;
            }
        }
    }
    return r;
}

int flow()
{
    int f = 0;
    while (bfs())
    {
        copy(h + 1, h + nid + 1, c + 1);
        f += dfs(s, 1e9);
    }
    return f;
}

void solve()
{
    cin >> n;
    cin.ignore();
    nid = 2 * n;
    s = 1, t = 4;
    for (int i = 1; i <= n; i++)
    {
        set<string>().swap(val[i]);
        string line;
        getline(cin, line);
        istringstream lin(line);
        string s;
        while (lin >> s)
        {
            val[i].insert(s);
            if (!id.count(s))
            {
                id[s] = ++nid;
                ++nid;
                add(nid - 1, nid, 1);
            }
        }
    }
    for (int i = 1; i <= n; i++)
    {
        for (const string &s : val[i])
        {
            add(2 * i - 1, id[s], 1e9);
            add(id[s] + 1, 2 * i, 1e9);
        }
        add(2 * i, 2 * i - 1, 1e9);
    }
    cout << flow() << '\n';

    // clear
    idx = 1;
    fill(h + 1, h + nid + 1, 0);
    for (int i = 1; i <= n; i++)
    {
        set<string>().swap(val[i]);
    }
    map<string, int>().swap(id);
    nid = 0;
}

int main()
{
    int t;
    cin >> t;
    for (int _ = 1; _ <= t; _++)
    {
        cout << "Case #" << _ << ": ";
        solve();
    }
    return 0;
}
```
