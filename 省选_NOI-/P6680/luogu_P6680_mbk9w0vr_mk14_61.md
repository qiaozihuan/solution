联考 T2，又被窗飞了哈哈哈。

## 思路

不难发现（~~其实主包没发现~~）可以从小到大枚举 $a$。

对于当前的 $a$，操作就是将所有 $a$ 的儿子划分给 $a$ 的所有儿子（当然要满足 $b < c$）。我们可以将每个点的所有儿子连成一个完全图，但这样的话一朵菊花肯定炸飞。

考虑优化，将点 $a$ 的所有儿子仅划分给其编号最小的儿子 $x$，这样未被更新的所有点一定会成为 $x$ 的儿子，会在 $a = x$ 时被更新，用 `set` 启发式合并维护，时间复杂度 $\mathcal{O}(n \log^2n)$。

:::info[对于时间复杂度的说明]{open}
由于启发式合并，每个点移动到另一个集合时，此集合大小一定翻倍，因此每个点最多移动 $\log n$ 次，加上 `set` 自带的 $\log$，时间复杂度共为 $\mathcal{O}(n \log^2 n)$。
:::

~~本题的难点其实就是不难发现~~。

## code

代码巨好写。

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 7;
int n, m;
long long ans;
set<int> s[N];
int main() {
    cin >> n >> m;
    for (int i = 1, u, v; i <= m; i ++)
        cin >> u >> v, s[u].insert(v);
    for (int i = 1; i <= n; i ++) {
        if (s[i].empty())
            continue;
        s[i].erase(i);
        ans += s[i].size();
        int to = *s[i].begin();
        if (s[to].size() < s[i].size())
            swap(s[to], s[i]);
        while (!s[i].empty()) {
            s[to].insert(*s[i].begin());
            s[i].erase(*s[i].begin());
        }
    }
    cout << ans;
    return 0;
}
```
