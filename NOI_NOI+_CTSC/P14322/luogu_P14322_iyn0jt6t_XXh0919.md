原来洛谷真的什么主题的题都有啊。

但是为什么一定要放这张图当背景，日奈不是有很多好看的图吗。

## Solution

设 $P=\max_{l\le i\le y}a_i$。

注意到题目中 $x$ 是给定的，所以考虑将所有 $b_i$ 全部减去一个 $x$（减成负数就取个绝对值），于是题目条件变为 $b_y\equiv0\pmod P$，即 $P\mid b_y$。也就是说，$P$ 只可能是 $b_y$ 的因数。

所以我们预处理出每个 $b_i$ 的所有因数，并对于每一个因数 $d$ 判断它是否可能成为 $P$。由于询问的 $l$ 我们事先不知道，所以考虑固定下 $y$，找到什么样的 $l$ 能使 $P=d$。

设 $t$ 是 $d$ 在 $a$ 的前缀区间 $[1,y]$ 中最后一次出现的位置。那么显然，要使 $P=d$，$a$ 的区间 $[l,y]$ 当中必须包含 $P$，于是 $l\le t$。同时，$[l,y]$ 中不能有大于 $d$ 的数，那么设 $L_t$ 表示 $t$ 左边第一个大于 $d$ 的数，$R_t$ 表示 $t$ 右边第一个大于 $d$ 的数，则有 $L_t+1\le l$ 且 $R_t>y$。显然条件是充要的，所以整合一下，如果有 $R_t>y$，$l$ 的范围就是 $[L_t+1,t]$，否则这个 $d$ 不满足要求。$t$ 可以二分求，$L_t$ 和 $R_t$ 容易用单调栈求出。

然后就是需要注意对于 $b_y=0$ 的情况（此时已经减过 $x$），这个时候任何正整数都满足条件，也就是说范围区间是 $[1,y]$，特判一下即可。

那么现在问题变成了：有一些询问 $(l,r)$，对于每一个 $y\in[l,r]$ 和 $b_y$ 的所有因数 $d$，这些 $d$ 会产生若干区间，如果 $l$ 被其中的区间覆盖到了，这个 $y$ 就产生 $1$ 的贡献，问你总贡献是多少。

这不是扫描线吗，对于我们找到的 $[L_t+1,t]$，相当于对这个区间整体加 $1$，查询就是把每个询问拆成 $l-1$ 和 $r$ 两个点进行单点查，树状数组容易维护。

但是这个题卡空间，直接把所有因数预处理出来有炸掉的风险，所以我们可以处理每个数的最小素因子，通过这个最小素因子在线把所有因数求出来，空间就会小一些。

时间复杂度大约是 $O(n\tau(n)\log n)$，$\tau(n)$ 是约数个数函数。

没咋卡常。

实际上注意到题目的输入强制你离线。

:::success[Code]
```cpp
int n, m, x, Q;
int a[N], b[N];
struct Query {
    int y, l, id, op;
    inline bool operator < (const Query &x) const {
        return y < x.y;
    }
}q[2 * N];
int xl[N], xr[N];
int ans[N];
int spf[N];
vector<int> pos[N];
int stk[N], top;
int l[N], r[N];
int tr[N];

inline int lowbit(int x) {return x & -x;}
inline void Add(int x, int k) {++ x; for (; x <= n + 1; x += lowbit(x)) tr[x] += k;}
inline i64 Sum(int x) {i64 ans = 0; ++ x; for (; x >= 1; x -= lowbit(x)) ans += tr[x]; return ans;}//树状数组

int main () {
    cin >> n >> m >> x;
    for (int i = 2; i <= N - 15; ++ i) if (!spf[i]) for (int j = i; j <= N - 15; j += i) if (!spf[j]) spf[j] = i;//预处理最小素因子
    for (int i = 1; i <= n; ++ i) cin >> a[i], pos[a[i]].eb(i);
    for (int i = 1; i <= n; ++ i) cin >> b[i], b[i] -= x, b[i] = abs(b[i]);
    for (int i = 1; i <= m; ++ i) cin >> xl[i];
    for (int i = 1; i <= m; ++ i) cin >> xr[i];
    for (int i = 1; i <= m; ++ i) {
        q[++ Q] = {xl[i] - 1, xl[i], i, -1};
        q[++ Q] = {xr[i], xl[i], i, 1};
    }
    sort (q + 1, q + Q + 1);
    for (int i = 1; i <= n; ++ i) {
        while (top && a[stk[top]] <= a[i]) -- top;
        if (top) l[i] = stk[top];
        else l[i] = 0;
        stk[++ top] = i;
    }
    top = 0;
    for (int i = n; i >= 1; -- i) {
        while (top && a[stk[top]] <= a[i]) -- top;
        if (top) r[i] = stk[top];
        else r[i] = n + 1;
        stk[++ top] = i;
    }//如上所言
    int pp = 1;
    for (int y = 0; y <= n; ++ y) {
        if (!b[y] && y) {
            Add (1, 1), Add (y + 1, -1);
        } else if (y) {
            vector<int> d = {1};
            int tmp = b[y];
            while (tmp > 1) {
                int p = spf[tmp], cnt = 0;
                while (tmp % p == 0) {
                    tmp /= p;
                    ++ cnt;
                }
                int len = d.size();
                i64 bs = 1;
                for (int i = 1; i <= cnt; ++ i) {
                    bs *= p;
                    for (int j = 0; j < len; ++ j) d.eb(d[j] * bs);
                }
            }//处理所有因子
            for (int _m : d) {
                if (pos[_m].empty()) continue;
                int p = upper_bound(pos[_m].begin(), pos[_m].end(), y) - pos[_m].begin() - 1;
                if (p < 0) continue;
                int t = pos[_m][p];
                if (r[t] <= y) continue;//这个因子不合法
                Add(l[t] + 1, 1);
                Add(t + 1, -1);
            }
        }
        while (pp <= Q && q[pp].y == y) {
            ans[q[pp].id] += q[pp].op * Sum (q[pp].l);
            ++ pp;
        }//扫描线算答案
    }
    for (int i = 1; i <= m; ++ i) cout << ans[i] << " ";
    cout << endl;
    return 0;
}
```
:::
