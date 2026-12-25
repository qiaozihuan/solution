教练真会搬题，搬了一个没题解、没代码的题。~~我猜他也不会。~~

这场模拟赛直接让这题通过数量翻倍。

---

观察到这题的数据范围特别的小（$n \le 10^3$），所以，可以考虑 $O(n^2\log n)$ 的做法。

注意到，对于起点、终点有序点对 $(i, j)$，它的下一对是唯一确定的（例如样例中 $(1, 2) \to (2, 6)$），因此，如果我们向指向的点连一条边，我们会得到一个内向基环树森林。

显然，对于点 $i$，它能成为绿色的充要条件是存在一个 $j$，使得 $(i, j)$ 存在于某一个环中。

接下来考虑蓝色点。显然，蓝色点不能出现于环中。它的条件是，存在两个点 $j, k$，满足基环树中，$(i, j)$ 为 $(i, k)$ 的祖先。因此，考虑对每一个基环树的子树分别 dfs，并且维护一个桶 $dp_i$，表示 $i$ 是否在祖先中存在，存在了几次。因此，对于一个节点 $(i, j)$，如果 $dp_i$ 不为 $0$，则说明 $i$ 可以为一个蓝色节点。

因为绿色节点优先级比蓝色节点高，所以可以分别维护绿色和蓝色，这样即使在 dfs 中把某个绿色点标成了蓝色点，最终输出时也是绿色的。

---

实际上本题最难写的是，找出 $(i, j)$ 指向的点。

对于 $i$，将所有异于 $i$ 的点 $j$ 分为四类：

1. $x_j = x_i, y_j \gt y_i$。
2. $x_j \lt x_i$。
3. $x_j = x_i, y_j \lt y_i$。
4. $x_j \gt x_i$。

对于第 2、4 类，按照斜率从小到大排序。将四类连在一起，即得到从十二点方向的逆时针顺序。因此，我们可以通过双指针来得到所有以 $i$ 为终点的节点去到哪一个节点。

---

代码很长，注意细节。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <array>
using namespace std;

#define MAXN 1005
#define MAXM 1000006
#define o(x, y) (((x) - 1) * n + (y))
#define gx(x) (((x) - 1) / n + 1)
#define gy(x) (((x) - 1) % n + 1)

using ll = long long;
using pll = array<ll, 2>;

int n, t;

pll v[MAXN];

vector<int> u, l, d, r; // 四类点

int s[MAXN << 2];
int idx = 0;

vector<int> e[MAXM], f[MAXM]; // 内向图、外向图

/* 比较器 */

bool lu(int a, int b)
{
    return v[a][1] < v[b][1];
}

bool cl(int a, int b)
{
    if (v[a][1] * v[b][0] == v[b][1] * v[a][0])
    {
        return v[a][0] > v[b][0];
    }
    return v[a][1] * v[b][0] < v[b][1] * v[a][0];
}

bool dl(int a, int b)
{
    return v[a][1] * v[b][0] < v[b][1] * v[a][0];
}

bool rd(int a, int b)
{
    return v[a][1] > v[b][1];
}

bool cr(int a, int b)
{
    if (v[a][1] * v[b][0] == v[b][1] * v[a][0])
    {
        return v[a][0] < v[b][0];
    }
    return v[a][1] * v[b][0] < v[b][1] * v[a][0];
}

bool dr(int a, int b)
{
    return v[a][1] * v[b][0] < v[b][1] * v[a][0];
}

bool ins[MAXM], vis[MAXM]; // 是否遍历到了、是否曾经遍历过
bool rng[MAXM]; // 是否在环上

bool ir = false; // 是否继续标记环

bool dfs1(int p) // 找环
{
    if (ins[p] == true)
    {
        ir = true;
        ins[p] = false;
        rng[p] = true;
        vis[p] = true;
        return true;
    }
    ins[p] = true;
    for (int u : e[p])
    {
        if (vis[u])
        {
            continue;
        }
        bool r = dfs1(u);
        if (r)
        {
            rng[p] = ir;
            if (!ins[p])
            {
                ir = false;
            }
            vis[p] = true;
            return ins[p];
        }
    }
    vis[p] = true;
    return false;
}

bool G[MAXN], B[MAXN]; // 绿色点、蓝色点

int dp[MAXN]; // 桶

void dfs2(int p) // 找蓝色点
{
    if (dp[gx(p)])
    {
        B[gx(p)] = true;
    }
    dp[gx(p)]++;
    for (int u : f[p])
    {
        dfs2(u);
    }
    dp[gx(p)]--;
}

int main()
{
    cin >> n >> t;
    for (int i = 1; i <= n; i++)
    {
        cin >> v[i][0] >> v[i][1];
    }
    for (int i = 1; i <= n; i++)
    {
        idx = 0;
        u.clear();
        l.clear();
        d.clear();
        r.clear();
        for (int j = 1; j <= n; j++)
        {
            if (i == j)
            {
                continue;
            }
            v[j][0] -= v[i][0];
            v[j][1] -= v[i][1];
            if (v[j][0] == 0 && v[j][1] > 0)
            {
                u.push_back(j);
            }
            else if (v[j][0] < 0)
            {
                l.push_back(j);
            }
            else if (v[j][0] == 0)
            {
                d.push_back(j);
            }
            else
            {
                r.push_back(j);
            }
        }
        sort(u.begin(), u.end(), lu);
        sort(l.begin(), l.end(), cl);
        sort(d.begin(), d.end(), rd);
        sort(r.begin(), r.end(), cr);
        for (int j : u) // 找到了四类点。需要复制三份，才不会越界（实测）
        {
            s[++idx] = j;
            s[idx + n - 1] = j;
            s[idx + 2 * n - 2] = j;
        }
        for (int j : l)
        {
            s[++idx] = j;
            s[idx + n - 1] = j;
            s[idx + 2 * n - 2] = j;
        }
        int mid = idx;
        for (int j : d)
        {
            s[++idx] = j;
            s[idx + n - 1] = j;
            s[idx + 2 * n - 2] = j;
        }
        for (int j : r)
        {
            s[++idx] = j;
            s[idx + n - 1] = j;
            s[idx + 2 * n - 2] = j;
        }
        for (int l = 1, r = mid + 1; l <= mid; l++) // 双指针
        {
            if (v[s[l]][0] == 0)
            {
                e[o(s[l], i)].push_back(o(i, s[r + t - 1]));
                f[o(i, s[r + t - 1])].push_back(o(s[l], i));
                continue;
            }
            while (v[s[r]][0] == 0 && v[s[r]][1] < 0)
            {
                r++;
            }
            v[0] = {-v[s[l]][0], -v[s[l]][1]};
            while (v[s[r]][0] > 0 && dr(s[r], 0))
            {
                r++;
            }
            e[o(s[l], i)].push_back(o(i, s[r + t - 1]));
            f[o(i, s[r + t - 1])].push_back(o(s[l], i));
        }
        for (int l = mid + 1, r = n; l < n; l++)
        {
            if (v[s[l]][0] == 0)
            {
                e[o(s[l], i)].push_back(o(i, s[r + t - 1]));
                f[o(i, s[r + t - 1])].push_back(o(s[l], i));
                continue;
            }
            while (v[s[r]][0] == 0 && v[s[r]][1] > 0)
            {
                r++;
            }
            v[0] = {-v[s[l]][0], -v[s[l]][1]};
            while (v[s[r]][0] < 0 && dl(s[r], 0))
            {
                r++;
            }
            e[o(s[l], i)].push_back(o(i, s[r + t - 1]));
            f[o(i, s[r + t - 1])].push_back(o(s[l], i));
        }
        for (int j = 1; j <= n; j++)
        {
            if (i == j)
            {
                continue;
            }
            v[j][0] += v[i][0];
            v[j][1] += v[i][1];
        }
    }
    for (int i = 1; i <= n * n; i++) // 找环。注意判掉 (i, i) 等非法点
    {
        if (e[i].empty())
        {
            continue;
        }
        if (!vis[i])
        {
            ir = false;
            dfs1(i);
        }
    }
    for (int i = 1; i <= n * n; i++) // 标记绿色
    {
        if (e[i].empty())
        {
            continue;
        }
        if (rng[i])
        {
            G[gx(i)] = 1;
            G[gy(i)] = 1;
        }
    }
    for (int i = 1; i <= n * n; i++)// 找蓝色点
    {
        if (e[i].empty())
        {
            continue;
        }
        if (!rng[i] && rng[e[i][0]]) // 一个点能否作为一个子树的根
        {
            dfs2(i);
        }
    }
    for (int i = 1; i <= n; i++)
    {
        if (G[i])
        {
            cout << 'G';
        }
        else if (B[i])
        {
            cout << 'B';
        }
        else
        {
            cout << 'R';
        }
    }
    cout << endl;
    return 0;
}

```
