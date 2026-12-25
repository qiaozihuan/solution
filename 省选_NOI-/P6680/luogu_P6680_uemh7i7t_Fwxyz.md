考察算法：启发式合并。

### 解题思路
你会发现从小到大处理，每次只把最小的向其他的连边不会影响最终答案，因为其他要连的边会在统计与当前点相连的最小的点的时候补全。

那么现在考虑怎么合并两个边集，暴力合并为 $\mathcal{O}(n)$，但是我们知道有个东西叫启发式合并，所以我们把它启发式合并就变成均摊 $\mathcal{O}(\log n)$ 的了，再加上我们用 `set` 维护边集，总复杂度为 $\mathcal{O}(n\log^2 n)$。当然，你也可以用别的数据结构启发式合并可以做到 $\mathcal{O}(n\log n)$。

### 代码部分
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 5;
int n, m, u, v, ans;
set <int> s[N];
signed main ()
{
    ios::sync_with_stdio (0);
    cin.tie (0);
    cin >> n >> m;
    while (m --)
        cin >> u >> v,
        s[u].insert (v);
    for (int i = 1; i <= n; ++ i)
    {
        ans += s[i].size ();
        if (! s[i].size ())
            continue;
        int x = *(s[i].begin ());
        s[i].erase (x);
        if (s[i].size () > s[x].size ())
            swap (s[i], s[x]);
        for (auto y : s[i])
            s[x].insert (y);
    }
    cout << ans;
    return 0;
}
```
