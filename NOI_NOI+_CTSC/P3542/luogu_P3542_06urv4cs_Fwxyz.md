联考题，考场没有一点思路，乱打然后没分。

#### 解题思路
我们可以先把所有点的可以取到的最大值通过一次 dfs 算出来，注意判重。

显然，对于一个数，他只能被确定为它的最大值。我们考虑从特殊到一般，对于最大值为 1 且只有一个最大值为 1 的，显然可以确定。对于最大值为 3 且只有两个最大值为 1 或 2，也可以确定它的最大值为 3。

推广到一般情况，令 $s_x$ 表示最大值为 1 到 $x$ 的点的数量。对于一个最大值为 $x$，当 $s_x=x$ 即最大值为 1 到 $x$ 的都可以把 $x$ 个点放满（不一定唯一）。那么什么时候可以唯一确定 $x$ 呢？显然是只有一个最大值为 $x$ 的情况。

代码就很好写了。
#### 代码部分
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int n, f[N], s[N], h[N], c, rt;
bool v[N];
struct Edge{int v, nxt;}e[N];
void add (int a, int b)
{
    e[++ c] = {b, h[a]};
    h[a] = c;
}
void dfs (int u, int ff)
{
    while (! f[u] && v[ff] && ff > 1)-- ff;//判重。
    if (! f[u])f[u] = ff;
    ++ s[f[u]];//前缀和统计。
    for (int i = h[u]; i; i = e[i].nxt)dfs (e[i].v, f[u] - 1);
}
signed main ()
{
    ios::sync_with_stdio (0), cin.tie (0), cout.tie (0);
    cin >> n;
    for (int i = 1, p; i <= n; ++ i)
    {
        cin >> p >> f[i];
        if (p ^ i)add (p, i);
        else rt = i;
        v[f[i]] = 1;//标记。
    }
    if (! f[rt])f[rt] = n;//根的最大值为 n。
    dfs (rt, f[rt]);
    for (int i = 1; i <= n; ++ i)s[i] += s[i - 1];
    for (int i = 1; i <= n; ++ i)
        cout << ((s[f[i]] == f[i] && s[f[i]] - s[f[i] - 1] == 1)/*同上*/
         || v[f[i]]/*不考虑原来就确定的点就会只有 48 分*/ ? f[i] : 0) << '\n';
    return 0;
}
```
