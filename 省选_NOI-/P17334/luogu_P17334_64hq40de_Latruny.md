## Preface

搜反悔贪心来的，刚开始愣是没看出是反悔贪心。

## Solution

考虑化简这个式子。

看到区间和，记 $s_i$ 为数组 $a$ 的前缀和。

考虑位置 $i$ 对答案的贡献。记 $d_i$ 表示 $i$ 左右有 $d_i$ 个数比它小，则 $d_i \in \{0, 1, 2\}$。

显然，若 $p_i$ 为 $\max$，则贡献为 $s_{p_i}$。若为 $\min$，则贡献为 $-s_{p_i - 1}$。则 $i$ 的贡献为 $d_{p_i}s_{p_i} - (2 - d_{p_i})s_{p_i}$。

我们令 $k_i = d_i - 1 \in \{-1, 0, 1\}$，原式为

$$\begin{aligned} \sum\limits_{i = 1} ^ n (d_{p_i}s_{p_i} - (2 - d_{p_i})s_{p_i}) &= d_is_i - (2 - d_i)s_i \\ &= \sum\limits_{i = 1} ^ n k_i(s_i + s_{i - 1}) + \sum\limits_{i = 1} ^ n(s_i + s_{i - 1}) - 2\sum\limits_{i = 1} ^ n s_{i - 1} \\ &= s_n + \sum\limits_{i = 1} ^ n k_i(s_i + s_{i - 1}) \end{aligned}$$

考虑最大化 $\sum_{i = 1} ^ n k_i(s_i + s_{i - 1})$。

我们考察 $k$ 的性质。不难知 $k_1 = -1$，$k_n = 1$，且 $k$ 的前缀和不大于 $0$。证明[官方题解](https://www.luogu.com.cn/article/8i2nr72g)中有叙述，这里不再赘述。

接下来贪心的形状就很明显了。对于每个 $i$，我们贪心的选择 $k_i = 1$，接着将 $s_i + s_{i - 1}$ 放入大根堆中（注意要放两次，因为 $k_i = 1$ 可以减两次），由于此时前缀和大于一，则从大根堆中取最大的丢掉，并更新对应的 $k$ 即可。记得清空堆。

时间复杂度 $\mathcal{O}(Tn \log n)$。

## Code

注意开 ```long long```。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

constexpr int N = 2e5 + 5;

int n, a[N], s[N], t[N], k[N];
priority_queue<pair<int, int>> q;

void solve() {
    cin >> n;
    for(int i = 1; i <= n; ++i) {
        cin >> a[i];
        s[i] = s[i - 1] + a[i];
        t[i] = s[i] + s[i - 1];
    }
    if(n == 1) return cout << a[1] << '\n', void();
    k[1] = -1;
    for(int i = 2; i < n; ++i) {
        k[i] = 1;
        q.push({t[i], i}), q.push({t[i], i});
        --k[q.top().second], q.pop();
    }
    int ans = s[n]; k[n] = 1;
    for(int i = 1; i <= n; ++i) ans += k[i] * t[i];
    cout << ans << '\n';
    while(!q.empty()) q.pop();
} 

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    int T; cin >> T;
    while(T--) solve();
        
    return 0;
}
```

> 还有一束日光正在为你送达。
