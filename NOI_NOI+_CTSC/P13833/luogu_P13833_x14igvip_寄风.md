设 $V$ 为值域。

首先分析一下怎么求 $f$ 的值，根据经典结论，将 $a$ 排序后计算相邻两项的异或最小值即可。

因为算 $f$ 要排序，所以考虑按照顺序去填数，让 $l$ 去匹配他。先考虑从小向大填，发现处理 $l$ 的唯一方式是状压 $l$ 进状态，无法接受。从大向小填，发现之前未填的合法位置在现在都是合法的（因为填进去的数单调），那 $l$ 就可以当作系数处理了。写一个暴力，设 $dp_{i,j,k}$ 表示当前填到了第 $i$ 个数，上一个数填了 $j$，目前的异或最小值是 $k$，转移是简单的。

这个状态就爆了，怎么优化掉这个 $k$？转判定是一个可能的思路，分析 $f$ 的值域，我们有结论：$f$ 的值域是 $\frac{V}{n}$ 级别的。

:::info[证明]
若 $f(a) \geq 2^k$，那么充要条件是 $\lfloor \frac{a_i}{2^k} \rfloor$ 互不相同，即 $\lfloor \frac{V}{2^k} \rfloor \geq n-1$。那么我们可以找到最大的 $k$ 满足以上条件，那么 $2^k$ 就是 $\frac{V}{n}$ 级别的，而将其乘以 $2$ 就是 $f$ 的上界，所以 $f$ 的值域也是 $\frac{V}{n}$ 级别的。
:::

考虑改写答案方式：$\sum f(a)=\sum_{i=0}^V\sum[f(a)>i]$，正确性显然。

现在我们把问题转化为了判断是否有 $f(a)>i$，这就可以把上面的 dp 状态中的 $k$ 去掉，从而做到  $O(V^3)$。

:::info[代码]
```cpp
    int n = rd();
    vi l(n);
    for (int i = 0; i < n; i++) {
        l[i] = rd();
    }
    int V = (*std::max_element(all(l)));
    vi vl(V + 1), ct(V + 1);
    for (auto i : l) vl[i]++;
    ct[0] = vl[0];
    for (int i = 1; i <= V; i++) {
        ct[i] = ct[i - 1] + vl[i];
    }

    std::vector<vi> dp(n + 1, vi (V + 1, 0));
    int up = 2 * V / (n - 1) + 1;
    int res = 0;
    for (int nw = 1; ; nw++) {
        for (int i = 0; i <= n; i++) {
            for (int j = 0; j <= V; j++) dp[i][j] = 0;
        }
        for (int i = 0; i <= V; i++) dp[1][i] = (n - (i ? ct[i - 1] : 0));
        for (int i = 2; i <= n; i++) {
            for (int j = 0; j <= V; j++) {
                for (int x = j; x <= V; x++) {
                    if ((j ^ x) >= nw) {
                        (dp[i][j] += dp[i - 1][x] * (n - i + 1 - (j ? ct[j - 1] : 0)) % mod) %= mod;
                    }
                }
            }
        }
        int ans = 0;
        for (int i = 0; i <= V; i++) (ans += dp[n][i]) %= mod;
        if (!ans) break;
        (res += ans) %= mod;
    }
    pt(res);
```
:::

考虑如何优化，经典的，枚举当前填数 $j$ 和上一个填的数 $j'$ 异或值和当前枚举答案 $ans$ 的最高不同位，同时枚举 $j$，去掉后面的没影响的位后可以算出 $j'$ 的去掉后面的位后的值。发现转移是离线的区间加区间求和的形式，前缀和与差分处理即可，单次复杂度是 $O(\sum 2^i)$，也就是 $O(V)$ 的，一共做 $O(V)$ 次，所以我们做到了 $O(V^2)$。

:::info[代码]
```cpp
    int n = rd();
    vi l(n);
    for (int i = 0; i < n; i++) {
        l[i] = rd();
    }
    int V = (*std::max_element(all(l)));
    vi vl(V + 1), ct(V + 1);
    for (auto i : l) vl[i]++;
    ct[0] = vl[0];
    for (int i = 1; i <= V; i++) {
        ct[i] = ct[i - 1] + vl[i];
    }

    std::vector<vi> dp(n + 1, vi (V + 2, 0));
    int res = 0;
    for (int nw = 0; ; nw++) {
        for (int i = 0; i <= n; i++) {
            for (int j = 0; j <= V; j++) dp[i][j] = 0;
        }
        for (int i = 0; i <= V; i++) dp[1][i] = (n - (i ? ct[i - 1] : 0));
        // std::cerr << '\n';
        // std::cerr << nw << '\n';
        for (int j = 1; j <= V; j++) {
            (dp[1][j] += dp[1][j - 1]) %= mod;
        }
        for (int i = 2; i <= n; i++) {
            for (int k = 13; k >= 0; k--) {
                int lim = V / (1 << k);
                int now = nw / (1 << k);
                if (now & 1) continue;
                for (int j = 0; j <= lim; j++) {
                    int nx = (now + 1) ^ j;
                    assert(nx != j);
                    if (nx < j) {
                        continue;
                    }
                    int ql = nx * (1 << k), qr = (nx + 1) * (1 << k) - 1, ul = j * (1 << k), ur = (j + 1) * (1 << k) - 1;
                    if (ql > V || ul > V) continue;
                    qr = std::min(qr, V), ur = std::min(ur, V);
                    // std::cerr << i << ' ' << j << ' ' << k << ' ' << ql << ' ' << qr << ' ' << ul << ' ' << ur << '\n';
                    int val = dp[i - 1][qr] - (ql ? dp[i - 1][ql - 1] : 0);
                    ((val %= mod) += mod) %= mod;
                    // std::cerr << val << '\n';
                    (dp[i][ul] += val) %= mod, (dp[i][ur + 1] += mod - val) %= mod;
                }
            }
            for (int j = 1; j <= V; j++) {
                (dp[i][j] += dp[i][j - 1]) %= mod;
            }
            for (int j = 0; j <= V; j++) {
                (dp[i][j] *= (n - i + 1 - (j ? ct[j - 1] : 0))) %= mod;
            }
            for (int j = 1; j <= V; j++) {
                (dp[i][j] += dp[i][j - 1]) %= mod;
            }
        }
        int ans = dp[n][V];
        // std::cerr << "\n\n";
        // for (int i = 0; i <= V; i++) (ans += dp[n][i]) %= mod;
        if (!ans) break;
        (res += ans) %= mod;
    }
    pt(res);
```
:::
