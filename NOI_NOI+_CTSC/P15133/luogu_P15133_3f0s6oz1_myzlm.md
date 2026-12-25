### P15133 最后的滑动窗口问题 题解

~~我们充分发扬人类智慧，我居然场切了一道黑题~~

### 先读题目

给一个长度为 $n$ 的数组 $a$，$q$ 次询问，每次给出 $l, r, k$，要求在子数组 $a_l \dots a_r$ 中，**所有长度为 $k$ 的连续子段的最小值**加起来求和。

$n, q \le 10^5$，$k$ 每次询问都可能不一样。

### 我一开始的思路：ST 表 + 暴力枚举

看到“区间最小值”，我立马想到 ST 表或者单调队列。ST 表可以 $O(1)$ 回答任意区间的最小值。然后对于每个询问 $[l, r]$，只要枚举起始位置 $i$ 从 $l$ 到 $r - k + 1$，查询 $\min(a_i \dots a_{i + k - 1})$，累加起来就行了。

代码大概长这样（~~st 表没有人不会写吧~~）：

```cpp
while (q--) {
    int l, r, k, ans = 0;
    cin >> l >> r >> k;
    for (int i = l; i + k - 1 <= r; ++i) {
        int j = i + k - 1;
        int len = lg2[j - i + 1];
        ans += min(st[i][len], st[j - (1 << len) + 1][len]);
    }
    cout << ans << '\n';
}
```

这是 $O(nq)$ 的，因为每个询问最坏要枚举 $O(n)$ 个窗口。题目 $n, q$ 都是 $10^5$。

### 优化方向：提前算出每个区间的答案

既然每次询问都要遍历窗口很慢，那能不能事先把 **“每个区间里，对于所有长度 $d$，所有长度为 $d$ 的窗口最小值之和”** 都存下来？这样询问时就可以直接查表，不用重新遍历了。但存所有区间是不现实的——区间总数 $O(n^2)$，存不下。不过线段树的结点个数是 $O(n \log n)$ 的，而每个结点恰好代表一个区间。我们可以用线段树来存。

具体想法：对于线段树上每个结点，它管的区间是 $[L, R]$，我们在这个结点里维护一个数组 `f[d]`，表示**该区间内所有长度为 $d$ 的连续子段的最小值之和**（$d = 1 \sim (R - L + 1)$）。这样一来，如果询问的 $[l, r]$ 正好完全包含某个结点，我们就可以直接取它的 `f[k]` 返回，不用再往下递归了。而对于不完全覆盖的部分，我们可以递归下去，并在当前结点处理那些**跨过区间中点**的窗口。

### 结点里到底要存啥

为了能合并左右儿子的信息，我设计了这些成员：

- `n`：当前区间的长度。
- `ln, rn`：左右两半的长度，`ln = mid - L + 1`，`rn = R - mid`。这里 `mid = (L + R) / 2`。
- `lm[i]`：从 `mid` 向左数 $i$ 个元素的最小值。说得更直白一点，就是子段 $[mid - i + 1, mid]$ 的最小值。$i$ 从 $1$ 到 `ln`。
- `sl[i]`：`lm[1] + lm[2] + ... + lm[i]`，即 `lm` 的前缀和。
- `rm[i]`：从 `mid + 1` 向右数 $i$ 个元素的最小值，即子段 $[mid + 1, mid + i]$ 的最小值。$i$ 从 $1$ 到 `rn`。
- `sr[i]`：`rm[1] + rm[2] + ... + rm[i]`，即 `rm` 的前缀和。
- `f[d]`：该区间内，所有长度为 $d$ 的窗口的最小值之和。

注意：`lm` 和 `rm` 这两个数组是**单调不增**的。你往左延伸得越长，最小值只会变小或不变；往右也一样。这个单调性是后面很多优化的基础。

### 建树：怎么从左右儿子得到当前结点的 `f`

对于结点 $u$，它的左右儿子已经建好了，我需要拼出它自己的 `f` 数组。

任何一个长度为 $d$ 的窗口，它在当前区间内的位置只有三种情况：

1. **完全在左儿子区间里**。这样的窗口的贡献就是 `L.f[d]`（前提是 $d \le L.n$）。
2. **完全在右儿子区间里**。贡献是 `R.f[d]`（前提是 $d \le R.n$）。
3. **跨越中点**。这种窗口一定包含 `mid` 和 `mid + 1` 这两个相邻位置。假如窗口的左半部分（在 `mid` 左边）取了 $i$ 个元素，右半部分取了 $j$ 个元素，则 $i + j = d$ 且 $i, j \ge 1$。此时窗口的最小值就是 $\min(lm[i], rm[j])$。

因此，跨越中点部分的贡献可以写成：

$$
c[d] = \sum_{i = 1}^{ln} \sum_{j = 1}^{rn} [i + j = d] \cdot \min(lm[i], rm[j])
$$

如果直接双重循环计算这个式子，一个结点就要花 $O(ln \cdot rn)$ 的时间，整棵树是 $O(n^2)$ 的，完全不行。必须优化。

#### 利用单调性，把求和转成差分

`lm[i]` 和 `rm[j]` 都是单调不增的。对于固定的 $i$，`rm[j]` 随着 $j$ 增大而减小，我们可以找出一个分界点 `rk[i]`：**第一个满足 $rm[j] \le lm[i]$ 的 $j$**（若不存在则设为 $rn + 1$）。那么：

- 当 $j < rk[i]$ 时，$rm[j] > lm[i]$，因此 $\min = lm[i]$；
- 当 $j \ge rk[i]$ 时，$rm[j] \le lm[i]$，因此 $\min = rm[j]$。

为了方便对称处理，再对每个 $j$ 定义 `lx[j]`：**满足 $rk[i] \le j$ 的最大 $i$**（即左边有多少个 $i$ 使得 $j \ge rk[i]$，此时取 $rm[j]$ 为最小值）。

利用这两个数组，就能把二重求和拆成两组区间加法，用差分维护：

- **`d1` 数组**：处理 `lm[i]` 作为最小值的情况。对于每个 $i$，当 $j \in [1, rk[i] - 1]$ 时，`lm[i]` 贡献到 $d = i + j$ 上，也就是对 $d \in [i + 1, i + rk[i] - 1]$ 加上 `lm[i]`。
- **`d2` 数组**：处理 `rm[j]` 作为最小值的情况。对于每个 $j$，当 $i \in [1, lx[j]]$ 时（此时满足 $j \ge rk[i]$），`rm[j]` 贡献到 $d = i + j$ 上，也就是对 $d \in [j + 1, j + lx[j]]$ 加上 `rm[j]`。

然后对 `d1` 和 `d2` 分别求前缀和，再把两个前缀和相加，就得到了跨中点部分的 $c[d]$。整个过程只需要 $O(ln + rn)$ 时间。

这样一来，当前结点的 `f` 就能合并了：

`f[d] = (d <= L.n ? L.f[d] : 0) + (d <= R.n ? R.f[d] : 0) + c[d]`（当 $d \ge 2$ 时加上 `c[d]`）。

### 查询怎么搞？

查询函数 `qry(u, l, r, ql, qr, k)`，这里我传参时 `ql` 和 `qr` 表示的是**窗口起始位置的合法区间**。对于询问 $[l, r]$ 长度 $k$，起始位置可以是 $l$ 到 $r - k + 1$，所以我调用时传 `qry(1, 1, n, l, r - k + 1, k)`。

在递归中：

- 如果当前结点区间 $[l, r]$ 完全包含在 $[ql, qr]$ 内，直接返回 `f[k]`。
- 否则，先算**跨当前结点中点 $mid$ 的窗口**的贡献。什么样的窗口会跨 $mid$？它的起始位置 $s$ 必须满足窗口包含 $mid$，即 $s \le mid$ 且 $s + k - 1 \ge mid + 1$。解出 $s$ 的范围：$s \in [mid - k + 2, mid]$。同时 $s$ 还要在 $[ql, qr]$ 内。所以我们取 `xl = max(ql, mid - k + 2)`，`xr = min(qr, mid)`。如果 `xl <= xr`，说明存在这样的窗口。
- 现在 $s$ 在 $[xl, xr]$ 内，它对应的左半长度 $i = mid - s + 1$。所以 $i$ 的范围是 `[m - xr + 1, m - xl + 1]`。再考虑 $i$ 自身的限制：$i$ 最小为 $1$，最大为 $ln$；且 $j = k - i$ 必须在 $[1, rn]$ 内。于是得到合法的 $i$ 范围 $[l1, r1]$。
- 在这个 $i$ 范围内，我们需要快速求出 $\sum \min(lm[i], rm[k - i])$。同样利用二分找到分界点 `pos`：满足 $lm[i] \ge rm[k - i]$ 的最大 $i$。对于 $i \le pos$，$lm[i] \ge rm[k - i]$，最小值是 $rm[k - i]$，可以用 `sr` 的前缀和相减来求；对于 $i > pos$，最小值是 $lm[i]$，用 `sl` 前缀和求。
- 搞定跨中点部分后，剩下的窗口要么完全在左儿子，要么完全在右儿子。对于左儿子，窗口起始位置不能超过 `mid - k + 1`（否则窗口会跨到右边），所以左儿子递归范围是 `[ql, min(qr, mid - k + 1)]`。右儿子起始位置至少 `mid + 1`，递归范围 `[max(ql, mid + 1), qr]`。

查询的复杂度：每个查询可能访问 $O(\log n)$ 个结点，每个结点内有一次二分，所以是 $O(\log^2 n)$。

### 整体复杂度

- 时间：建树 $O(n \log n)$，总查询 $O(q \log^2 n)$，足以通过 $10^5$。
- 空间：每个结点存若干个 vector，长度和等于区间长度，所有结点总长度约为 $O(n \log n)$，实际占用大概几十 MB，没问题。

### 完整代码（~~注释写了我几万年~~）

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int N = 100010;
int n, q, a[N];
struct node {              // 线段树结点结构体
    int n, ln, rn;         // n:区间长度，ln:左半部分长度，rn:右半部分长度
    vector<int> lm, rm;    // lm[i]:从分界点向左 i 个元素的最小值，rm[i]:从分界点向右 i 个元素的最小值
    vector<int> sl, sr;    // sl:lm 的前缀和，sr:rm 的前缀和
    vector<int> f;         // f[d]:本区间内所有长度为 d 的连续子数组的最小值之和
} t[N * 4];                // 线段树数组，大小为 4 倍 N

// 递归建树，u 为当前结点编号，区间为 [l, r]
void bld(int u, int l, int r) {
    node &p = t[u];        // 引用当前结点，方便书写
    p.n = r - l + 1;       // 计算当前区间长度
    if (l == r) {          // 叶子结点
        p.ln = 1;          // 左部分长度为 1
        p.rn = 0;          // 右部分长度为 0
        p.f.resize(2, 0);  // f 数组大小为 2，f[0]=0
        p.f[1] = a[l];     // 长度为 1 的子数组只有它自己，最小值为 a[l]
        p.lm.resize(2);    // lm 数组大小为 2
        p.lm[1] = a[l];    // 向左 1 个的最小值为 a[l]
        p.sl.resize(2, 0); // sl 前缀和数组，sl[0]=0
        p.sl[1] = a[l];    // sl[1] = a[l]
        p.rm.resize(1);    // 右部分为空，rm 大小为 1（仅占位）
        p.sr.resize(1, 0); // sr 大小为 1
        return;
    }
    int m = (l + r) / 2;   // 区间中点
    int lc = u * 2, rc = u * 2 + 1; // 左右孩子编号
    bld(lc, l, m);         // 递归建左子树
    bld(rc, m + 1, r);     // 递归建右子树

    node &L = t[lc], &R = t[rc]; // 引用左右孩子
    p.ln = m - l + 1;      // 左部分长度
    p.rn = r - m;          // 右部分长度
    int tl = p.ln, tr = p.rn; // 用缩写表示左右长度

    // 预处理从分界点向左的各长度最小值及其前缀和
    p.lm.resize(tl + 1);          // lm 下标 1..tl
    p.sl.assign(tl + 1, 0);       // sl 初始化为 0
    int mn = 2000000000;          // 初始最小值设为极大值
    for (int i = 1; i <= tl; ++i) {
        mn = min(mn, a[m - i + 1]); // 从分界点向左扩展，更新最小值
        p.lm[i] = mn;              // 长度为 i 的左缀最小值
        p.sl[i] = p.sl[i - 1] + mn; // 更新左缀最小值的前缀和
    }

    // 预处理从分界点向右的各长度最小值及其前缀和
    p.rm.resize(tr + 1);          // rm 下标 1..tr
    p.sr.assign(tr + 1, 0);       // sr 初始化为 0
    mn = 2000000000;              // 重置最小值
    for (int i = 1; i <= tr; ++i) {
        mn = min(mn, a[m + i]);   // 从分界点向右扩展，更新最小值
        p.rm[i] = mn;             // 长度为 i 的右缀最小值
        p.sr[i] = p.sr[i - 1] + mn; // 更新右缀最小值的前缀和
    }

    // 计算跨左右区间的长度为 d 的子数组的最小值之和
    vector<int> c(p.n + 1, 0);    // c[d] 临时存储跨区间部分的和
    if (tl && tr) {               // 仅当左右部分均非空时才有跨区间子数组
        vector<int> rk(tl + 1);   // rk[i]：第一个满足 rm[j] <= lm[i] 的右长度 j
        int rp = 1;
        for (int i = 1; i <= tl; ++i) {
            while (rp <= tr && p.rm[rp] > p.lm[i]) rp++;
            rk[i] = rp;
        }
        vector<int> lx(tr + 1, 0); // lx[j]：满足 rk[i] <= j 的最大左长度 i
        int lp = 0;
        for (int j = 1; j <= tr; ++j) {
            while (lp < tl && rk[lp + 1] <= j) lp++;
            lx[j] = lp;
        }

        // 用差分数组统计跨区间贡献，避免 O(n^2)
        vector<int> d1(p.n + 2, 0), d2(p.n + 2, 0); // 差分数组
        // d1: lm[i] 作为最小值的部分，j 在 [1, rk[i]-1] 范围
        for (int i = 1; i <= tl; ++i) {
            if (rk[i] > 1) {
                int st = i + 1;           // d 的起始值
                int ed = i + rk[i] - 1;   // d 的终止值
                d1[st] += p.lm[i];
                d1[ed + 1] -= p.lm[i];
            }
        }
        // d2: rm[j] 作为最小值的部分，i 在 [1, lx[j]] 范围
        for (int j = 1; j <= tr; ++j) {
            if (lx[j] >= 1) {
                int st = j + 1;
                int ed = j + lx[j];
                d2[st] += p.rm[j];
                d2[ed + 1] -= p.rm[j];
            }
        }

        int c1 = 0, c2 = 0;
        for (int s = 2; s <= p.n; ++s) {
            c1 += d1[s]; c2 += d2[s];
            c[s] = c1 + c2;      // 得到跨区间长度为 s 的最小值和
        }
    }

    // 合并左右子树和跨区间部分，得到完整的 f 数组
    p.f.assign(p.n + 1, 0);      // 分配空间
    for (int d = 1; d <= p.n; ++d) {
        int val = 0;
        if (d <= L.n) val += L.f[d]; // 完全在左部分
        if (d <= R.n) val += R.f[d]; // 完全在右部分
        if (d >= 2) val += c[d];     // 跨左右部分
        p.f[d] = val;
    }
}

// 查询区间 [ql, qr] 内所有长度为 k 的子数组的最小值之和
int qry(int u, int l, int r, int ql, int qr, int k) {
    if (ql > qr) return 0;     // 空区间
    node &p = t[u];            // 当前结点
    if (ql <= l && r <= qr) {  // 结点完全包含在查询区间内
        if (k <= p.n) return p.f[k]; // 直接返回预计算的答案
        return 0;
    }
    int m = (l + r) / 2;       // 区间中点
    int ans = 0;               // 累加答案

    // 处理跨中点 m 的贡献
    // 子数组起始位置在 [xl, xr] 内，且跨越中点
    int xl = max(ql, m - k + 2); // 起始位置下界：保证子数组右端点在右部分
    int xr = min(qr, m);         // 起始位置上界：左部分内
    if (xl <= xr) {
        int a = m - xr + 1;      // 对应的左部分长度最小值
        int b = m - xl + 1;      // 对应的左部分长度最大值
        // 限制左长度范围在合法区间内
        int l1 = max(a, max(1LL, k - p.rn));
        int r1 = min(b, min(p.ln, k - 1));
        if (l1 <= r1) {
            // 二分找到最大的 L_len 使得 lm[L_len] >= rm[k - L_len]
            int lo = l1, hi = r1, ct = l1 - 1;
            while (lo <= hi) {
                int md = (lo + hi) / 2;
                if (p.lm[md] >= p.rm[k - md]) {
                    ct = md;
                    lo = md + 1;
                } else hi = md - 1;
            }
            // 累加两部分：较小值为右缀的部分 + 较小值为左缀的部分
            if (l1 <= ct) ans += p.sr[k - l1] - p.sr[k - ct - 1];
            if (ct + 1 <= r1) ans += p.sl[r1] - p.sl[ct];
        }
    }

    // 递归统计完全在左部分的贡献
    int le = min(qr, m - k + 1); // 左部分查询的右端点
    if (ql <= le) ans += qry(u * 2, l, m, ql, le, k);

    // 递归统计完全在右部分的贡献
    int rs = max(ql, m + 1);     // 右部分查询的左端点
    if (rs <= qr) ans += qry(u * 2 + 1, m + 1, r, rs, qr, k);

    return ans;
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; ++i) cin >> a[i];
    bld(1, 1, n);
    while (q--) { 
        int l, r, k;
        cin >> l >> r >> k;
        int ql = l, qr = r - k + 1;
        int ans = qry(1, 1, n, ql, qr, k);
        cout << ans << endl;
    }
    return 0;
}
```
