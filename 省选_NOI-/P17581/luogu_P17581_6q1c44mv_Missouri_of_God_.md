upd：11.25 把左右移不分的地方修改了一下。

有说法的。

[P17581 [JAG 2026 Summer Camp #3] Forbidden Word](https://www.luogu.com.cn/problem/P17581)

### 思路

分为横着与竖着考虑。

对于横着，我们发现如果在原文中可以直接匹配违禁词，那么必须要通过换行将其截断。考虑做一个 kmp，找到所有 $T$ 在 $S$ 中匹配的起点位置，这个时候枚举每一个宽度 $i$，并枚举每一行的末尾对应原文的位置 $j$，我们考虑什么时候 $[j-i+1,j]$ 中有违禁词没有被截断。

不难发现，假设一个违禁词匹配的起点位置为 $x$，那么 $x$ 到 $x+m-2$ 中，如果有一个位置之后换了行，那么该违禁词就被截断。因此，如果在区间 $[j-i+1,j-m+1]$ 中如果存在一个违禁词匹配的起点位置，那么该位置就不会被截断，使用前缀和维护即可。时间复杂度 $\displaystyle O(\sum_{i=1}^n\frac{n}{i})$ 即 $O(n\ln n)$。

对于竖着匹配，我们依旧枚举宽度 $i$，我们发现，对于某个位置 $j$ 尝试竖着匹配，每次对应的字符为 $j,j+i,\cdots,j+(m-1)i$，也就是说，每次一个字符匹配位置 $y$ 之后，下一个字符匹配的位置就是 $y+i$。考虑记录 $T$ 中每一个字符出现的位置集合 $pos_{T_{j}}$，一次匹配就相当于：

1. 固定 $pos_{T_0}$。
2. 将 $pos_{T_1}$ 中所有位置加 $i$；将 $pos_{T_2}$ 中所有位置加 $2i$……将 $pos_{T_{m-1}}$ 中所有位置加 $m-1$。

最后就看是否存在某一个位置，使得 $pos_{T_{0\sim m-1}}$ 都包含该位置。

对于右移操作，可以使用 bitset 维护。具体地，每次跟 $pos_{T_j}$ 按位与之后，就左移 $i$ 位，最后看有没有位置上是 $1$ 即可。时间复杂度 $\displaystyle O(\frac{n^2}{\omega})$。

**一点小细节**：由于竖着匹配时行数至少要有 $m$ 行，所以要保证 $\displaystyle\lceil\frac{n}{i}\rceil\ge m$，枚举时做一个剪枝，可以防止复杂度多带一个 $m$。

### 代码

:::success[AC]
```cpp line-numbers
#include <bits/stdc++.h>
#define ll long long

using namespace std;

ll t_, n, m, nxt[200010], d[200010], has;
string s, t;
bool ans[200010];
bitset<200010> pos[26];

inline void getNext() {
    for (ll i = 0; i <= m; i++) nxt[i] = 0;
    for (ll i = 1; i < m; i++) {
        ll j = nxt[i];
        while (j && t[i] != t[j]) j = nxt[j];
        if (t[i] == t[j]) nxt[i + 1] = j + 1;
    }
}

inline void kmp() {
    getNext();
    ll j = 0;
    for (ll i = 0; i < n; i++) {
        while (j && s[i] != t[j]) j = nxt[j];
        if (s[i] == t[j]) j++;
        if (j == m) d[i - m + 2]++;
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cerr.tie(nullptr);

    cin >> t_;

    while (t_--) {
        cin >> n >> m;
        cin >> s >> t;
        has = 0;
        for (ll i = 0; i <= n; i++) d[i] = 0;
        kmp();
        for (ll i = 0; i <= n; i++) ans[i] = false, d[i] += d[i - 1];
        for (ll i = 1; i <= n; i++)
            for (ll j = i; j <= (n + i - 1) / i * i && !ans[i]; j += i)
                if (min(n, j - m + 1) >= j - i + 1)
                    if (d[min(n, j - m + 1)] - d[j - i] > 0) ans[i] = true;
        for (auto & i : pos) i.reset();
        for (ll i = 0; i < n; i++) pos[s[i] - 'a'][i] = true;
        ll up = m == 1 ? n : n / (m - 1);
        for (ll i = 1; i <= up; i++) {
            if (ans[i]) continue;
            bitset<200010> nw = pos[t[0] - 'a'];
            for (ll j = 1; j < t.size(); j++) nw <<= i, nw &= pos[t[j] - 'a'];
            if (nw.count()) ans[i] = true;
        }
        for (ll i = 1; i <= n; i++) cout << ans[i];
        cout << '\n';
    }

    return 0;
}
```
:::

#### 一些小问题

关于我 $\texttt{\color{e74c3c}{WA}}$ 三次的原因：按位与 $m$ 次之后又左移了一次，~~然后把 $1$ 移丢了~~。
