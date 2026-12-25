我有八秒时限！

台下观众欣喜若狂： “分块！分块！分块！……”

---

题意即要求对序列实现区间加值、区间赋值和区间查询 $\sum_{i=l}^r(\min_{j = l}^i a_j)\times(\max_{j = l}^i a_j)$。

这个查询的式子实在不好拆成 $\log$ 数据结构能做的样子，而 2e5 8s 又很像是放根号过去的，所以考虑分块能不能做。

修改操作是容易的，我们用 $add_b$ 和 $cov_b$ 数组懒标 $b$ 块内的整体加值和整体赋值，整块标记散块暴力即可。

设查询区间为 $[X, Y]$。同样地散块暴力做，而对于一个整块 $b$，定义：

- $L_b$ 和 $R_b$ 表示块 $b$ 的左右端点。
- 对 $L_b\le i\le R_b$，$pmx_i = \max_{j=L_b}^i a_j$，$pmn_i = \min_{j=L_b}^ia_j$。
- $mn = \min_{j=X}^{L_b - 1} a_j$，$mx = \max_{j=X}^{L_b - 1}a_j$。

于是这个整块内的对查询的贡献就是：

$$\sum_{i=L_b}^{R_b}(\min(mn, pmn_i)\times\max(mx, pmx_i))$$

又由定义，显然 $pmn$ 在 $[L_b, R_b]$ 内是单调不增的，那么前面的这个 $\min$ 存在一个分界线 $pos_1$ 前后分别取 $mn$ 和 $pmn_i$。这个 $pos_1$ 即为最小的 $i$ 使得 $pmn_i < mn$，可以二分求得。

同理，后面的 $\max$ 存在分界线 $pos_2$ 前后分别取 $mx$ 和 $pmx_i$，而 $pos_2$ 为最小的 $i$ 使得 $pmx_i > mx$，同样可以二分求得。

那么根据 $pos_1$ 和 $pos_2$ 可以将贡献分为三段：

- $[L_b, \min(pos_1, pos_2))$

  乘号两边分别取 $mn$ 和 $mx$，贡献为 $(mn\times mx) \times (\min(pos_1, pos_2) - L_b)$。
  
- $[\min(pos_1, pos_2), \max(pos_1, pos_2))$
  
  - 若 $pos_1 < pos_2$，乘号两边分别取 $pmn_i$ 和 $mx$，贡献为 $\Big(\sum_{j=\min(pos_1, pos_2)}^{\max(pos_1, pos_2)-1}pmn_j\Big)\times mx$，对 $pmn$ 预处理前缀和即可。
  - 若 $pos_1 > pos_2$，乘号两边分别取 $mn$ 和 $pmx_i$，贡献为 $\Big(\sum_{j=\min(pos_1, pos_2)}^{\max(pos_1, pos_2)-1}pmx_j\Big)\times mn$，对 $pmx$ 预处理前缀和即可。
  
- $[\max(pos_1, pos_2), R_b]$

  乘号两边分别取 $pmn_i$ 和 $pmx_i$，贡献为 $\sum_{j=\min(pos_1, pos_2)}^{\max(pos_1, pos_2)-1}(pmn_j\times pmx_j)$，对 $pmn\times pmx$ 预处理前缀和即可。

取模用 `unsigned long long` 自然溢出，做完了。时间复杂度 $\mathcal O(n\sqrt{n\log n})$

---

下面是一些实现细节。

- 虽然题面保证赋值操作的 $v > 0$，但可能在整块赋值为 $v$ 后再对着这个整块来一次 $-v$ 操作导致需要记录的赋值为 $0$，所以最好使 $cov_b = -1$ 时表示块 $b$ 无赋值而不是 $cov_b = 0$。

- 在查询处理整块时，若当前块有整块赋值标记 $cov_b$，可以直接贡献 $(R_b - L_b + 1)\times (\min(mn, cov_b)\times\max(mx, cov_b))$ 跑路。

- 实现中我们维护的前缀和数组是没有带上整块标记的 $add_b$ 的，计算时记得加上。

- 特殊地，第三段贡献的式子中加上 $add_b$ 后应该是 $\sum_j (pmn_j + add_b)\times(pmx_j + add_b)$，需要拆成 $\sum_j(pmn_j\times pmx_j + pmn_j\times add_b + pmx_j\times add_b + {add_b}^2)$ 四部分分别计算，三个前缀和数组都要用到。

- 注意我们定义的前缀和数组是每块间独立的，第一项下标是从 $L_b$ 开始的。若想要查询 $\sum_{i=x}^y pmn_i$ 时 $x=L_b$，那么 `premn[y] - premn[x - 1]` 的 `premn[x - 1]` 就会访问到上一个块的最后一个位置，值不一定是 $0$。需要特殊处理。

- 贡献进答案的每个变量都要记得转 `unsigned long long`，否则可能无法自然溢出。

---

代码感觉比较清晰，可以阅读辅助理解。

```cpp line-numbers
#include <iostream>
#include <cmath>

using namespace std;
using ll = long long;
using ull = unsigned long long;

const int N = 2e5 + 5, S = 455;
int n, q; ll a[N];

int blk, bel[N], L[S], R[S];
ll pmn[N], pmx[N];
ull premn[N], premx[N], pretim[N];
ll cov[S], add[S];
inline void recalc (int b) {
    pmn[L[b]] = pmx[L[b]] = premn[L[b]] = premx[L[b]] = a[L[b]];
    pretim[L[b]] = a[L[b]] * a[L[b]];
    for (int i = L[b] + 1; i <= R[b]; ++ i) {
        pmn[i] = min(pmn[i - 1], a[i]);
        pmx[i] = max(pmx[i - 1], a[i]);
        premn[i] = premn[i - 1] + pmn[i];
        premx[i] = premx[i - 1] + pmx[i];
        pretim[i] = pretim[i - 1] + pmn[i] * pmx[i];
    }
}
inline void init () {
    int blk = sqrt(n);
    for (int i = 1; i <= blk; ++ i)
        L[i] = (i - 1) * blk + 1, R[i] = i * blk;
    if (R[blk] < n) {
        blk ++;
        L[blk] = R[blk - 1] + 1, R[blk] = n;
    }
    for (int b = 1; b <= blk; ++ b) {
        for (int i = L[b]; i <= R[b]; ++ i)
            bel[i] = b;
        recalc(b);
        cov[b] = -1;
    }
}
inline void update (int l, int r, ll val) {
    int x = bel[l], y = bel[r];
    if (x == y) {
        for (int i = L[x]; i <= R[x]; ++ i) {
            if (~cov[x]) a[i] = cov[x];
            else a[i] += add[x];    
            if (i >= l and i <= r) a[i] += val;
        }
        cov[x] = -1, add[x] = 0;
        recalc(x);
        return;
    }
    for (int i = L[x]; i <= R[x]; ++ i) {
        if (~cov[x]) a[i] = cov[x];
        else a[i] += add[x];    
        if (i >= l and i <= r) a[i] += val;
    }
    cov[x] = -1, add[x] = 0;
    recalc(x);
    for (int i = L[y]; i <= R[y]; ++ i) {
        if (~cov[y]) a[i] = cov[y];
        else a[i] += add[y];    
        if (i >= l and i <= r) a[i] += val;
    }
    cov[y] = -1, add[y] = 0;
    recalc(y);
    for (int b = x + 1; b < y; ++ b) {
        if (~cov[b]) cov[b] += val;
        else add[b] += val;
    }
}
inline void cover (int l, int r, ll val) {
    int x = bel[l], y = bel[r];
    if (x == y) {
        for (int i = L[x]; i <= R[x]; ++ i) {
            if (~cov[x]) a[i] = cov[x];
            else a[i] += add[x];
            if (i >= l and i <= r) a[i] = val;
        }
        cov[x] = -1, add[x] = 0;
        recalc(x);
        return;
    }
    for (int i = L[x]; i <= R[x]; ++ i) {
        if (~cov[x]) a[i] = cov[x];
        else a[i] += add[x];
        if (i >= l and i <= r) a[i] = val;
    }
    cov[x] = -1, add[x] = 0;
    recalc(x);
    for (int i = L[y]; i <= R[y]; ++ i) {
        if (~cov[y]) a[i] = cov[y];
        else a[i] += add[y];
        if (i >= l and i <= r) a[i] = val;
    }
    cov[y] = -1, add[y] = 0;
    recalc(y);
    for (int b = x + 1; b < y; ++ b)
        add[b] = 0, cov[b] = val;
}
inline ull query (int l, int r) {
    ull ret = 0;
    int x = bel[l], y = bel[r];
    ll mn = (1e18), mx = 0;
    for (int i = l; i <= min(R[x], r); ++ i) {
        ll cur = (~cov[x] ? cov[x] : a[i] + add[x]);
        mn = min(mn, cur), mx = max(mx, cur);
        ret += 1ull * mn * mx;
    }
    if (x == y) return ret;
    for (int b = x + 1; b < y; ++ b) {
        if (~cov[b]) {
            mn = min(mn, cov[b]), mx = max(mx, cov[b]);
            ret += 1ull * (R[b] - L[b] + 1) * mx * mn;
            continue;
        }
        int posmx = R[b] + 1, posmn = R[b] + 1;
        int tl = L[b], tr = R[b];
        while (tl <= tr) {
            int mid = tl + tr >> 1;
            if (pmx[mid] + add[b] > mx) posmx = mid, tr = mid - 1;
            else tl = mid + 1;
        }
        tl = L[b], tr = R[b];
        while (tl <= tr) {
            int mid = tl + tr >> 1;
            if (pmn[mid] + add[b] < mn) posmn = mid, tr = mid - 1;
            else tl = mid + 1;
        }
        int p1 = min(posmx, posmn), p2 = max(posmx, posmn);
        ret += 1ull * (p1 - L[b]) * mx * mn;
        ull premx_p1 = (p1 > L[b] ? premx[p1 - 1] : 0);
        ull premx_p2 = (p2 > L[b] ? premx[p2 - 1] : 0);
        ull premn_p1 = (p1 > L[b] ? premn[p1 - 1] : 0);
        ull premn_p2 = (p2 > L[b] ? premn[p2 - 1] : 0);
        if (posmx < posmn)
            ret += 1ull * (premx_p2 - premx_p1 + add[b] * (p2 - p1)) * mn;
        else
            ret += 1ull * (premn_p2 - premn_p1 + add[b] * (p2 - p1)) * mx;
        ull pretim_p2 = (p2 > L[b] ? pretim[p2 - 1] : 0);
        ret += pretim[R[b]] - pretim_p2;
        ret += 1ull * add[b] * (premx[R[b]] - premx_p2);
        ret += 1ull * add[b] * (premn[R[b]] - premn_p2);
        ret += 1ull * add[b] * add[b] * (R[b] - p2 + 1);
        mn = min(mn, pmn[R[b]] + add[b]);
        mx = max(mx, pmx[R[b]] + add[b]);
    }
    for (int i = L[y]; i <= r; ++ i) {
        ll cur = (~cov[y] ? cov[y] : a[i] + add[y]);
        mn = min(mn, cur), mx = max(mx, cur);
        ret += 1ull * mn * mx;
    }
    return ret;
}

int main () {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> q;
    for (int i = 1; i <= n; ++ i) cin >> a[i];
    init();
    while (q --) {
        int opt, l, r; ll v;
        cin >> opt >> l >> r;
        switch (opt) {
            case 1: {
                cin >> v;
                update(l, r, v);
                break;
            }
            case 2: {
                cin >> v;
                cover(l, r, v);
                break;
            }
            case 3: {
                cout << query(l, r) << '\n';
                break;
            }
        }
    }
    return 0;
}
```
