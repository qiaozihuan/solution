首先你要发现，直接对着操作计数显然是没有前途的。

考虑什么样的 $a$ 是合法的。我们断言，一个排列 $a$ 能被生成的充要条件是：对于每个位置 $i$，填入的元素 $v=a_i$ 必定满足 $x_v \le i$ 或 $y_v \le \max_{1 \le k < i} a_k$。



先看必要性。假设排列 $a$ 被某种神秘顺序成功生成了，考虑元素 $a_i$ 被插入的那一刻，它最终停在了位置 $i$。这说明当它检查到位置 $i$ 时，必定触发了停止条件：要么 $x_{a_i} \le i$，要么 $y_{a_i} \le$ 当时位置 $i$ 之前已填入元素的最大值。注意到整个填入过程是增量的，随着其他元素的不断填入，位置 $i$ 之前的前缀最大值只会单调不降。所以当时的前缀最大值一定 $\le$ 最终排列里的 $\max_{1 \le k < i} a_k$。既然当时条件都能成立，那最终的条件显然更会成立，这是好理解的。

再看充分性。假设排列 $a$ 满足了这个条件，我们只需要找出一个能生成它的顺序就行。一个直接的思路是，我们就按 $a_1, a_2, \dots, a_n$ 的顺序硬填。当轮到插入 $a_i$ 时，前面的位置 $1 \sim i-1$ 已经严丝合缝地被占满了，所以 $a_i$ 连判定的机会都没有，肯定会一路滑到第 $i$ 个空位。此时，因为题目条件满足，且当前的前缀最大值恰好就是最终的前缀最大值，所以 $a_i$ 必然顺理成章地停在位置 $i$。所有元素都能顺利归位，充分性得证。


这一步之后，问题就变成了单纯的序列计数问题。考虑到判定条件只跟当前位置 $i$ 和前缀最大值有关，可以设 $dp_{i, j}$ 表示填了前 $i$ 个数，前缀最大值为 $j$ 的方案数。

考虑第 $i$ 个位置填入的数 $v$，可以根据 $v$ 是否成为新的最大值来转移。

如果不更新最大值，即 $v < j$，此时判定条件变为 $x_v \le i$ 或 $y_v \le j$。难点在于每次填数不能选前面用过的，如果记录所有的数字使用状态的话非多项式复杂度是无法避免的。

令 $S$ 为满足 $v < j$ 且当前合法的元素集合。注意到前 $i-1$ 个位置中，除了恰好一个最大值 $j$ 之外，剩余的 $i-2$ 个数都严格小于 $j$。既然这 $i-2$ 个数在更靠前的位置都能合法填入，现在位置 $i$ 变大了，最大值 $j$ 没变，约束只可能更宽松，所以这 $i-2$ 个数必然都在集合 $S$ 中。约束具有单调性，所以当前真正剩下可选的元素个数恰好就是 $|S| - (i-2)$，直接乘进方案数里即可。

如果更新最大值，即填入的 $v$ 是一个全新的最大值（$v > j$），此时判定条件依然是 $x_v \le i$ 或 $y_v \le j$。因为我们是从上一层的 $j$ 转移到 $v$，这就变成了对 $j$ 的限制：若 $x_v \le i$ 成立，任意 $j < v$ 均可；若不成立，则必须满足 $j \ge y_v$。

所以合法的 $j$ 必定是一段连续的区间。对上一层的 $dp$ 值做个前缀和，这一步就能直接 $O(1)$ 转移了。

关于求第一种情况里的合法元素个数 $|S|$，正向的“或”条件是不好处理的，正难则反，考虑反过来求不合法的情况。

如果在外面开二维数组预处理会占用 $O(n^2)$ 的空间，可不可以做到线性空间呢？

可以发现，对于固定的位置 $i$，当内层循环的最大值 $j$ 递增时，不合法条件 $y_v > j$ 会变得越来越严格。所以我们可以动态维护一个变量 $cnt$，表示满足 $v < j$ 且 $x_v > i$ 且 $y_v > j$ 的元素个数。

当 $j$ 变为 $j+1$ 时，$cnt$ 会发生两个变化：
- 首先是新考察的元素 $v=j$ 可能会加入不合法集合，只要判断 $x_j > i$ 且 $y_j > j+1$ 即可。
- 其次是以前不合法的元素，可能因为门槛提高到了 $j+1$ 而变得合法了。这部分元素恰好满足 $y_v = j+1$ 且 $v < j$。

因为 $y$ 数组是静态的，我们可以对 $y$ 开一个桶，把所有满足条件的 $x_v$ 塞进桶里。每次 $j$ 增加时，把 $j+1$ 的桶里满足 $x_v > i$ 的元素从 $cnt$ 里减掉即可。

这样均摊下来每次维护依然是 $O(1)$ 的，空间复杂度降到了 $O(n)$。

```cpp
#include <bits/stdc++.h>

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;
using i128 = __int128;
using u128 = unsigned __int128;
using db = double;
using ldb = long double;

#define int i64

#define getchar() (xS == xTT && (xTT = (xS = xB) + fread(xB , 1 , 1 << 23 , stdin) ,xS == xTT) ? 0 : *xS++)
#define putchar(x) (p3 - obuf < 1000000) ? (*p3++ = x) : (fwrite(obuf , p3 - obuf , 1 , stdout) , p3 = obuf , *p3++ = x)
char xch,xB[1<<23],*xS=xB,*xTT=xB,obuf[1000000],*p3=obuf;
inline i64 rd(){
    char op = getchar();
    i64 x = 0, f = 1;
    while(op < '0' || op > '9'){
        if (op == 0) return 0;
        f = (op == '-' ? -1 : 1);
        op = getchar();
    }
    while (op >= '0' && op <= '9') {
        x = (x << 1) + (x << 3) + (op ^ 48);
        op = getchar();
    }
    return x * f;
}

static char cc[40];
template <class T>
inline void pt(T x, char c = '\n'){
    int len = 0;
    if (!x) {
        return putchar('0'), putchar(c), void();
    }
    if (x < 0) {
        x = -x;
        putchar('-');
    }
    while (x) {
        cc[len++] = x % 10 + '0';
        x /= 10;
    }
    while(len--) putchar(cc[len]);
    putchar(c);
}

using vi = std::vector<int> ;
#define eb emplace_back

class _ {
    public:
    ~_() {
        fwrite(obuf , p3 - obuf , 1 , stdout);
    }
}__;

constexpr int N = 4e5 + 5, mod = 998244353;

int n, x[N], y[N], dp[2][N], sm[N];
vi e[N];

void solve() {
    int n = rd();
    
    for (int i = 1; i <= n + 1; i++) {
        e[i].clear();
    }
    memset(dp[0], 0, sizeof(int) * (n + 1));
    memset(dp[1], 0, sizeof(int) * (n + 1));

    for (int i = 1; i <= n; i++) x[i] = rd();
    for (int i = 1; i <= n; i++) y[i] = rd();
    for (int i = 1; i <= n; i++) {
        if (y[i] > i + 1) {
            e[y[i]].eb(x[i]);
        }
    }

    for (int i = 1; i <= n; i++) {
        if (x[i] <= 1) {
            dp[0][i] = 1;
        }
    }
    
    bool fg = 0, ff = 1;

    for (int i = 2; i <= n; i++) {
        fg ^= 1, ff ^= 1;
        memset(dp[fg], 0, sizeof(int) * (n + 1));
        memset(sm, 0, sizeof(int) * (n + 2));
        
        for (int j = 1; j <= n; j++) {
            sm[j] = (sm[j - 1] + dp[ff][j]) % mod;
        }

        int ct = 0;
        
        for (int j = 1; j <= n; j++) {
            if (dp[ff][j] > 0) { 
                int tp = (j - 1) - ct - (i - 2);
                if (tp > 0) {
                    (dp[fg][j] += dp[ff][j] * tp) %= mod;
                }
            }

            if (i >= x[j]) {
                (dp[fg][j] += sm[j - 1]) %= mod;
            } else {
                if (y[j] <= j) (dp[fg][j] += sm[j - 1] - sm[y[j] - 1] + mod) %= mod;
            }

            if (x[j] > i && y[j] > j + 1) {
                ct++;
            }
            for (auto v : e[j + 1]) {  
                if (v > i) {
                    ct--;
                }
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; i++) {
        (ans += dp[fg][i]) %= mod;
    }

    pt(ans);
}

signed main() {
    int T = rd();
    while (T--) solve();
    return 0;
}
```
