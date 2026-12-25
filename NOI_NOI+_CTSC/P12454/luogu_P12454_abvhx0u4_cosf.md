来一个非常劣的 $O(\sum \lvert S_i \rvert k\log k)$ 的做法，需要卡常才能通过。

考虑倒序 dp。设 $f_{i, j, l}$ 表示当前选择了第 $i$ 个串的第 $j$ 个字符，后缀一共有 $l$ 个字符的最小**字符串**。并且设辅 $g_{i, l}$ 表示后 $i$ 个字符串选 $l$ 个字符的最小**字符串**。那么有转移：

- $f_{i, j, l} \gets S_{i, j} + \min(f_{i, j + 1, l - 1}, g_{i + 1, l - 1})$；
- $g_{i, l} \gets \min_j f_{i, j, l}$。

转移的次数是 $O(\sum \lvert S_i \rvert k)$ 的。

显然我们不能存储这个字符串。但是因为每个字符串都是在上一个的基础上添加一个前缀字符，所以可以用反 Trie 维护。比较大小时只需倍增哈希。

```cpp

#include <iostream>
#include <vector>
using namespace std;

#define MAXN 4005
#define MAXM 8002006
#define MAXL 8

#define MUL1 1145141u

using uint = unsigned int;
using ull = unsigned long long;

int n, k;

string S;
int pos[MAXN], sz[MAXN];

int f[MAXN][MAXN];
int g[MAXN][MAXN];
int idx = 1;

struct Node
{
    char ch;
    ull pv;
    uint hs1;
    int fa[MAXL];
} t[MAXM];

uint p1[MAXN];
int p3[MAXL] = {1, 3, 9, 27, 81, 243, 729, 2187};

inline bool cmp(int u, int v)
{
    if (!u || !v)
    {
        return !!u;
    }
    if (t[u].pv != t[v].pv)
    {
        return t[u].pv < t[v].pv;
    }
    uint uw = t[u].hs1, vw = t[v].hs1;
    int pw = 0;
    for (int i = MAXL - 1; ~i; i--)
    {
        if (t[t[u].fa[i]].hs1 * p1[pw + p3[i]] - uw == t[t[v].fa[i]].hs1 * p1[pw + p3[i]] - vw)
        {
            pw += p3[i];
            u = t[u].fa[i], v = t[v].fa[i];
        }
        if (t[t[u].fa[i]].hs1 * p1[pw + p3[i]] - uw == t[t[v].fa[i]].hs1 * p1[pw + p3[i]] - vw)
        {
            pw += p3[i];
            u = t[u].fa[i], v = t[v].fa[i];
        }
    }
    return t[u].pv < t[v].pv;
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> k;
    S = ' ';
    for (int i = 1; i <= n; i++)
    {
        string s;
        cin >> s;
        pos[i] = S.size() - 1;
        sz[i] = s.size();
        S += s;
    }
    t[0].hs1 = t[0].ch = 127;
    g[n + 1][0] = 1;
    p1[0] = 1;
    for (int i = 1; i < MAXN; i++)
    {
        p1[i] = p1[i - 1] * MUL1;
    }
    for (int i = n; i; i--)
    {
        for (int j = sz[i]; j; j--)
        {
            for (int l = 1; l <= k; l++)
            {
                if (l + pos[i] + j < k)
                {
                    continue;
                }
                int p = g[i + 1][l - 1];
                if (j != sz[i])
                {
                    p = min(p, f[pos[i] + j + 1][l - 1], cmp);
                }
                if (p)
                {
                    int q = f[pos[i] + j][l] = ++idx;;
                    t[q].fa[0] = p;
                    t[q].ch = S[pos[i] + j];
                    t[q].pv = (t[p].pv >> 5) | (ull(t[q].ch - 'a') << 55);
                    t[q].hs1 = (t[p].hs1 * MUL1 + (uint)t[q].ch);
                    for (int s = 1; s < MAXL; s++)
                    {
                        t[q].fa[s] = t[t[t[q].fa[s - 1]].fa[s - 1]].fa[s - 1];
                    }
                    g[i][l] = min(g[i][l], q, cmp);
                }
            }
        }
    }
    for (int p = g[1][k]; p != 1; p = t[p].fa[0])
    {
        cout << t[p].ch;
    }
    cout << '\n';
    return 0;
}

```
