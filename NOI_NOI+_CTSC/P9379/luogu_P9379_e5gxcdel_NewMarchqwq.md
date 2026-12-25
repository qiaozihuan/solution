把题解喂给 ds，他做了一下午都没过，然后我一眼瞪出了他写错的地方然后通过了。气笑了。

::::success[code]

由于评测机性能原因，无法在洛谷通过。qoj 上只跑了 1.1s。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;

int modpow(int a, int e) {
    int res = 1;
    while (e) {
        if (e & 1) res = (long long)res * a % MOD;
        a = (long long)a * a % MOD;
        e >>= 1;
    }
    return res;
}

const int INV10000 = modpow(10000, MOD - 2);

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);

    int T;
    cin >> T;
    while (T--) {
        int l, n;
        cin >> l >> n;
        vector<int> c(l);
        for (int i = 0; i < l; i++) cin >> c[i];

        vector<int> p(l), q(l);
        for (int i = 0; i < l; i++) {
            p[i] = (long long)c[i] * INV10000 % MOD;
            q[i] = (1 - p[i] + MOD) % MOD;
        }

        int full = (1 << l) - 1;

        // Q[mask] = ∏_{i not in mask} q_i
        vector<int> Q(1 << l, 1);
        for (int mask = 0; mask < (1 << l); mask++) {
            int prod = 1;
            for (int i = 0; i < l; i++) {
                if (!(mask & (1 << i))) {
                    prod = (long long)prod * q[i] % MOD;
                }
            }
            Q[mask] = prod;
        }

        // h[mask] = (-1)^{|mask|} / (1 - Q(mask))，mask != full
        vector<int> h(1 << l, 0);
        for (int mask = 0; mask < (1 << l); mask++) {
            if (mask == full) continue;
            int sign = (__builtin_popcount(mask) % 2 == 0) ? 1 : MOD - 1;
            int inv = modpow((1 - Q[mask] + MOD) % MOD, MOD - 2);
            h[mask] = (long long)sign * inv % MOD;
        }

        // SOS DP: F[mask] = ∑_{T ⊆ mask} h[T]
        vector<int> F = h;
        for (int i = 0; i < l; i++) {
            for (int mask = 0; mask < (1 << l); mask++) {
                if (mask & (1 << i)) {
                    F[mask] += F[mask ^ (1 << i)];
                    if (F[mask] >= MOD) F[mask] -= MOD;
                }
            }
        }

        // g[mask] = (-1)^{|mask|} * F[mask]
        vector<int> g(1 << l, 0);
        for (int mask = 0; mask < (1 << l); mask++) {
            int sign = (__builtin_popcount(mask) % 2 == 0) ? 1 : MOD - 1;
            g[mask] = (long long)sign * F[mask] % MOD;
        }
        g[full] = 0;

        // 预处理 3 的幂
        vector<int> pow3(l + 1);
        pow3[0] = 1;
        for (int i = 1; i <= l; i++) pow3[i] = pow3[i - 1] * 3;
        int total = pow3[l];

        vector<int> cnt(total, 0);
        vector<int> input_state(n);
        for (int idx = 0; idx < n; idx++) {
            string s;
            cin >> s;
            int state = 0;
            for (int i = 0; i < l; i++) {
                if (s[i] == '0') state += 1 * pow3[i];
                else state += 2 * pow3[i];
            }
            input_state[idx] = state;
            cnt[state] = 1;
        }

        // lowbit_zero[state]：最低位的 '?'（三进制 0）所在位置，-1 表示没有 '?'
        vector<int> lowbit_zero(total, -1);
        lowbit_zero[0] = 0;
        for (int state = 1; state < total; state++) {
            if (state % 3 == 0) {
                lowbit_zero[state] = 0;
            } else {
                int sub = state / 3;
                int sub_low = lowbit_zero[sub];
                if (sub_low == -1) lowbit_zero[state] = -1;
                else lowbit_zero[state] = sub_low + 1;
                if (lowbit_zero[state] == l)
                    lowbit_zero[state] = -1;
            }
        }

        // 从大到小计算 cnt
        for (int state = total - 1; state >= 0; state--) {
            int i = lowbit_zero[state];
            if (i != -1) {
                int p3 = pow3[i];
                cnt[state] = cnt[state + p3] + cnt[state + 2 * p3];
            }
        }

        // 计算 mask_of[state] 和 base_bin[state]
        vector<int> mask_of(total, 0);
        vector<int> base_bin(total, 0);
        for (int state = 1; state < total; state++) {
            int d = state % 3;
            int sub = state / 3;
            mask_of[state] = (mask_of[sub] << 1) | (d != 0 ? 1 : 0);
            base_bin[state] = (base_bin[sub] << 1) | (d == 2 ? 1 : 0);
        }

        // 初始化 val
        vector<int> val(total, 0);
        for (int state = 0; state < total; state++) {
            if (cnt[state] >= 2) {
                val[state] = g[mask_of[state]];
            }
        }

        // 从小到大传播贡献
        for (int state = 0; state < total; state++) {
            int i = lowbit_zero[state];
            if (i != -1) {
                int p3 = pow3[i];
                int v = val[state];
                if (v) {
                    val[state + p3] += v;
                    if (val[state + p3] >= MOD) val[state + p3] -= MOD;
                    val[state + 2 * p3] += v;
                    if (val[state + 2 * p3] >= MOD) val[state + 2 * p3] -= MOD;
                }
            }
        }

        for (int idx = 0; idx < n; idx++) {
            cout << val[input_state[idx]] << '\n';
        }
    }
    return 0;
}
```

::::

---

### 期望的转化

设 $$k$$ 次操作后得到位集合为 $$S$$ 的状态为 $$f(S,k)$$，且到达这个状态的概率为 $$f(S,k)$$。那么对于一个 $$s_i$$ 来说，它的期望就是所有的 $$f(S,k)$$ 之和，其中 $$S$$ 需要满足“对于 $$s_i$$ 来说，存在 $$s_j$$ 使得只知道 $$S$$ 这些位的信息是不足以唯一确定 $$s_i$$ 的”。

也即对于一个 $$s_i$$ 的答案为

$$
ans_i=\sum_{(S,k):\exists j,\;S\cap(s_i\oplus s_j)=0}f(S,k)
$$

而里面的条件可以用分配律改成 $$(S\cap s_i)\oplus(S\cap s_j)=0$$，那么我们就先不枚举 $$s_i$$，改为枚举 $$S\cap s_i$$ 和 $$S$$，显然这时的枚举量是 $$3^l$$ 的，那么现在就是判定类似是否有 $$A\oplus(B\cap s_j)=0$$，也即判断是否有 $$B\cap s_j=A$$。注意这里面所有的 $$j$$ 都得要求 $$\neq i$$。

这个东西的处理办法也很简单，发现这个等价于 $$\bigcup_{j\neq i,\,A\subset s_j}(\{1\dots n\}- s_j)\supset B$$，而这个过程是可以在输入时枚举 $$A$$ 然后更新贡献的，也就是更新 $$cnt[A][x]$$ 表示 $$A$$ 的第 $$x$$ 位出现了几次，然后查询的时候就是把 $$s_i$$ 所对应的位一减（可以在更新完所有 $$i$$ 后对于每个 $$A$$ 先处理出 cnt 为 $$1$$ 的位然后记录到 mask 里面，然后这样的话枚举 $$(S,i)$$ 的时候减就是 $$O(1)$$ 的了）即可判定是否除了 $$s_i$$ 以外它还是满足条件的。这样子就可以做到 $$3^ll$$，而且常数比较小，有 $$1/3$$ 的常数。

### 三进制 DP 的优化

其实我们还可以做得更好。考虑我们现在其实就是想知道一个由 $$(A,B)$$ bound 住的 `01?` 串到底是不是只能匹配 $$s_i$$。那么我们对着这个 `01?` 串 dp 而不是枚举每一位，尝试给它下标最小的问号处（类似 lowbit）填上 $$0$$ 或者 $$1$$，那么这个 `01?` 的答案显然就是新填的两个答案之和。初始我们就把给定的 $$s_i$$ 对应的没有 `?` 的 `01?` 串给加上贡献。这样子就是 $$3^l$$ 的了。

### 计算 $$g(S)=\sum_k f(S,k)$$

剩下的就是如何求 $$f(S,k)$$ 和 $$g(S)=\sum_k f(S,k)$$：

$$
f(S,k)=\prod_{i\in S}(1-q_i^k)\prod_{i\notin S}q_i^k,\qquad q_i=1-p_i
$$

那么我们可以把它转写成

$$
f(S,k)=\sum_{T\subset S}(-1)^{|S|-|T|}\prod_{i\notin T}q_i^k
$$

此时关于 $$k$$ 的东西已经化成了单个幂形式，如果我们能够预处理一个子集的 $$\prod q_i$$，就可以得到 $$g(S)$$ 了，而这是容易的。

这就做完了，最终复杂度 $$\Theta(2^ll\log V+3^l)$$。
