## [P11164 [BalkanOI 2023] Permutations](https://www.luogu.com.cn/problem/P11164)

> 给出 $1\sim n$ 的排列 $p_i$。$q$ 次询问给出 $l,r$，求满足下列条件的 $1\sim n$ 的排列数目：
>
> - 排列的前缀为 $p_l \sim p_r$。
> - 排列的 LDS 长度 $\le 2$。LDS 为最长下降子序列。
>
> 对 $10^9+7$ 取模。
>
> $n , q \le 3 \times 10^5$，2 秒，250 MB。

先考虑没有前缀限制怎么做，打表发现答案数列的前几项是 $1,1,2,5,14,42,\cdots$，猜测答案为 Catalan 数 $C_n$。

我们尝试将合法排列和格路计数的模型建立双射。

首先考虑从排列构造格路。我们求出前缀最大值 $s_i=\max \limits_{j=1}^i p_i$，然后将 $(i,s_i)$ 画在平面上，先向上再向右走即可。因为 $s_i \ge i$ 必成立，所以这是一条始终在 $y=x$ 上方的格路。

接着考虑从格路构造排列。先求出每个横坐标对应的高度 $s_i$。对于 $s_i>s_{i-1}$ 的位置 $i$，必有 $p_i=s_i$，即 $p_i$ 是前缀最大值。对于非前缀最大值，我们让它们按照严格递增的顺序，依次填入剩下的空位。

在这个构造中，前缀最大值和非前缀最大值构成的子序列都是递增的。由 Dilworth 定理，$\text{LDS} \le 2$ 当且仅当排列可以被划分为至多两个递增子序列。可以看到，这确实是满足要求的。

现在我们强制排列的前缀为 $a_1,a_2,\cdots,a_k$，这相当于固定了格路的前半段。先假设我们会判定无解，下面按有解讨论。

记 $m=\max\limits_{i=1}^k a_i$，此时格路的起点变成 $(k,m)$。对于 $<m$ 的非前缀最大值，它们已经被钦定了相对顺序，即按严格递增填入空位，故不会产生贡献。我们只要关注 $>m$ 的数。用格路计数的语言来刻画，就是说从 $(k,m)$ 出发不越过 $y=x$ 走到 $(n,n)$ 的格路数目。

用单线反射容斥来算，总方案数 $\dbinom{2n-m-k}{n-k}$，将起点关于 $y=x-1$ 作对称，不合法方案数转化成 $(m+1,k-1) \to (n,n)$ 的朴素格路计数。问题的答案是
$$
\binom{2n-m-k}{n-k}-\binom{2n-m-k}{n-m-1}
$$
原题中 $k=r-l+1$，$m$ 是区间 $\max$。现在的难点在于判无解，这是一个和数数没有关系的纯 ds 题。

设 $[l,r]$ 的区间 $\operatorname{mex}$ 为 $x$，将 $x$ 加到 $p_r$ 后面，则前缀不合法当且仅当序列 $p_l,p_{l+1},\cdots,p_r,x$ 的 $\text{LDS}>2$。等价于下列两个条件至少有一个成立：

- $\exists l \le i<j<k \le r, p_i>p_j>p_k$。
- $\exists l \le i<j \le r, p_i>p_j>x$。

根据区间 $\operatorname{mex}$ 等于补集 $\min$ 的经典结论，$x$ 可以用前后缀 $\min$ 算出来。对上面两个条件分别讨论：

- 第一个条件：我们用单调栈求出 $f_j=\max\limits_{i<j\land  p_i >p_j} i$ 和 $g_j=\min\limits_{j < k\land p_j>p_k} k$。条件转化为 $\exists j \in [l,r], [f_j,g_j] \subseteq [l,r]$。

  这等价于 $\exists i \in [l,r],l \le \min(i,f_i) \land \max(i,g_i) \le r$。由 $i \ge f_i, i \le g_i$ 可以发现 $i \in [l,r]$ 的条件没有用。因此只要判断 $\forall i, [f_i,g_i] \subseteq [l,r]$ 成立。

  将 $(f_i,g_i)$ 画到二维平面上，询问变成 2-side 矩形数点，扫描线，维护 $x$ 坐标历史 $\max$ 直接判定即可。

- 第二个条件：仍用单调栈求得 $f_j$，条件转化为 $\exists j \in [l,r], l \le f_j \land p_j>x$。我们写成 $\max\limits_{i \in [l,r]\land f_i \ge l} p_i>x$。

  将 $(i,f_i)$ 画到二维平面上，询问是 3-side 矩形求 $\max$，扫描线，树状数组支持单点修改后缀 $\max$ 即可。

视 $n,q$ 同阶，判定部分 $O(n \log n)$，计数部分 $O(n)$。

:::::info[代码]

```cpp line-numbers
const int N = 3e5 + 5, inf = 1e9;
int n, q, a[N], f[N], g[N], pre[N], suf[N];
bool wa[N];
comb<mint, 2 * N> C(2*N-1);
using node1 = tuple<int, int, int, int, int>;  // (y, x, type, id, l)
using node2 = tuple<int, int, int, int>;   // (l, r, x, id)
vector<node1> q1; vector<node2> q2;
pair<int, int> q0[N];

struct table {
    int st[20][N];
    void build() {
        copy(a + 1, a + n + 1, st[0] + 1);
        for (int i = 1; (1 << i) <= n; i++) 
            for (int j = 1; j + (1 << i) - 1 <= n; j++)
                st[i][j] = max(st[i - 1][j], st[i - 1][j + (1 << (i - 1))]);
    }
    int ask(int l, int r) {
        int k = lg(r - l + 1);
        return max(st[k][l], st[k][r - (1 << k) + 1]);
    }
} R;
void prework() {
    R.build();
    stack<int> st;
    for (int i = 1; i <= n; i++) {
        while (!st.empty() && a[st.top()] < a[i]) st.pop();
        f[i] = st.empty() ? 0 : st.top(), st.emplace(i);
    }
    while (!st.empty()) st.pop();
    for (int i = n; i >= 1; i--) {
        while (!st.empty() && a[st.top()] > a[i]) st.pop();
        g[i] = st.empty() ? n + 1 : st.top(), st.emplace(i);
    }
    pre[0] = suf[n + 1] = inf;
    for (int i = 1; i <= n; i++) pre[i] = min(pre[i - 1], a[i]);
    for (int i = n; i >= 1; i--) suf[i] = min(suf[i + 1], a[i]);
    for (int i = 1; i <= n; i++) q1.emplace_back(g[i], f[i], 0, -1, -1);
}

struct segtree {
    int tr[N];
    void add(int x, int c) {
        for (; x >= 1; x -= lowbit(x)) chkmax(tr[x], c);
    }
    int ask(int x) {
        int res = -inf;
        for (; x <= n; x += lowbit(x)) chkmax(res, tr[x]);
        return res;
    }
} T;

void solve1() {
    sort(q1.begin(), q1.end(), [](const node1& a, const node1& b) -> bool {
        if ($0(a) == $0(b)) return $2(a) < $2(b);
        return $0(a) < $0(b);
    });
    int h = -inf;
    for (auto [y, x, type, id, l] : q1) {
        if (type == 0) chkmax(h, x);
        else wa[id] |= h >= l;
    }
}
void solve2() {
    int i = 1;
    sort(q2.begin(), q2.end(), [](const node2& a, const node2& b) -> bool {
        return $1(a) < $1(b);
    });
    for (auto [l, r, x, id] : q2) {
        for (; i <= r; i++) T.add(f[i], a[i]);
        wa[id] |= T.ask(l) > x;
    }
}

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    prework(), cin >> q;
    for (int i = 1, l, r; i <= q; i++) {
        cin >> l >> r; q0[i] = {l, r};
        int x = min(pre[l - 1], suf[r + 1]);
        q1.emplace_back(r, 0, 1, i, l), q2.emplace_back(l, r, x, i);
    }
    solve1(), solve2();
    for (int i = 1; i <= q; i++) {
        if (wa[i]) {
            cout << 0 << '\n'; continue;
        }
        auto [l, r] = q0[i]; 
        int k = r - l + 1, m = R.ask(l, r);
        cout << C(2 * n - m - k, n - k) - C(2 * n - m - k, n - m - 1) << '\n';
    }
} 
```

:::::
