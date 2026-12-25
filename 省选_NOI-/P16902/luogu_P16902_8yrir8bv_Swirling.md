简单题，赛时写错了一个点痛挂 $48$pts。

从 $A$ 推出 $B$ 是简单的，容易使用单调栈找前驱后继的做法完成，即 $B_i = (i - p_i) \times (s_i - i)$。

考虑从小到大往里面放数构造。这就是类似一个笛卡尔树分治的结构。假设当前处理到了 $[l, r]$。那么如果有 $l \le i \le r$ 满足 $b_i = (i - l + 1) \times (r - i + 1)$，就可以放置 $a_i$。但是有可能存在当前 $[l, r]$ 的最小值和上一层处理的最小值相同，$i$ 的前后缀不止 $l, r$，$b_i > (i - l + 1) \times (r - i + 1)$。此时我们应该取 $a_i$ 为上一层的答案。

但是这个的复杂度好像是 $\mathcal{O}(n^2)$ 的，显然可以构造 $[n, n - 1, n - 2, \dots, 1]$ 的样例卡掉它，神秘分治做法冉冉坠机。好吧其实不是的哥们，优化还挺简单的，可以考虑按照 $[l, r, l + 1, r - 1, \cdots]$ 的顺序枚举，如果存在合法的就跳出循环。这个是 $\mathcal{O}(n \log n)$ 的。

:::info[证明]{open}

令 $n = r - l + 1$，那么有 $\displaystyle T(n) = \max _{i = 1} ^ {n}\{\min(i, n - i + 1) + T(i - 1) + T(n - i)\}$。

可以使用摊还分析的方法进行证明。我们将 $\min(i, n - i + 1)$ 看作分割线 $i$ 左右较短的一段的所有位置打上一个标记，那么总时间复杂度就可以看作计算数组所有数的标记个数之和。

我们考虑什么样的位置才会打上标记。一个位置 $x \in [l, r]$ 会被打上一次标记当且仅当它所属的区间 $[l, r]$ 是分割线两侧较短的一段，也就是说打上一次标记所需的区间长度至少翻倍。而这样的区间至多有 $\log n$ 个，所以一个位置 $x$ 的被标记次数不超过 $\mathcal{O}(\log n)$。

故而总时间复杂度为 $\mathcal{O}(n \log n)$。

:::

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii std::pair< int, int >
const int N = 5e6 + 5;
int n, A[N], B[N];
signed main() {
    // freopen("melborp.in", "r", stdin), freopen("melborp.out", "w", stdout);
    std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
    std::cin >> n;
    for (int i = 1; i <= n; ++i) std::cin >> B[i];
    auto slv = [&](auto &f, int l, int r, int o) -> void {
        for (int x = 1; x <= r - l + 1; ++x) {
            int i = (x & 1) ? (l + (x / 2)) : (r - (x / 2) + 1), V = (i - l + 1) * (r - i + 1);
            if (B[i] >= V) return A[i] = (o + (B[i] == V)), f(f, l, i - 1, A[i]), f(f, i + 1, r, A[i]);
        }
    }; slv(slv, 1, n, 0);
    for (int i = 1; i <= n; ++i) std::cout << A[i] << " \n"[i == n];
    return 0;
}
```

:::
