> 给定一个 $H \times W$的二维平面，左右边界和上下边界连通。
>
> 现有 $n$ 个 4-side 矩形 $(x_1,y_1) \times (x_2,y_2)$，你只知道这两个对顶点坐标，最大化被所有矩形覆盖的整点数并输出。
>
> $n \le 5 \times 10^5$，$H,W \le 10^9$，3 秒，256 MB。

### 解法一

我们可以在 $x$ 轴上取 $[x_1,x_2]$ 或其补集，在 $y$ 轴上取 $[y_1,y_2]$ 或其补集，故两个维度是独立的，分别求解后将答案相乘即为所求。

将问题描述为，给定 $n$ 个区间 $[l_i,r_i]$，每个区间可以取 $[l_i,r_i]$ 或 $[1,l_i) \cup (r_i,n]$，最大化被所有区间覆盖的位置数。

对坐标离散化后枚举 $x$，钦定 $x$ 位置最终被覆盖，则需要对 $x \in [l_i,r_i]$ 的 $[l_i,r_i]$ 区间 $+1$，对 $x \notin [l_i,r_i]$ 的 $[1,l_i) \cup (r_i,n]$ 区间 $+1$。答案为 $=n$ 的位置数。

对 $x$ 扫描线，将 $[l_i,r_i]$ 挂在 $x$ 进入和离开的两个时刻，总共只需要 $O(n)$ 次区间 $\pm 1$，查询 $=n$ 的位置数。比较简单的半群构造是，维护区间 $\max$ 和 $\max$ 个数。复杂度 $O(q \log n)$。

### 解法二

还是转化为数轴上的问题。

设 $S_x$ 为覆盖 $x$ 位置的线段集合，按照 $S_x$ 对位置划分等价类，取出元素个数最多的等价类即为最优。

比较两个集合是否相同，容易想到 Sum Hash。对每个区间随机两个整数 $a_i,b_i$，令区间 $[l_i,r_i]$ 加上 $a_i$，区间 $[1,l_i) \cup (r_i,n]$ 加上 $b_i$。两个整点的 Hash 值相同就认为 $S_x$ 相同。

前缀和优化即可，复杂度 $O(n \log n)$，瓶颈在离散化。

```cpp line-numbers
const int N = 1e6 + 5;
int n, h, w, m, d[N];
struct node {
    int l, r;
} a[N], b[N];

u64 f[N];
i64 solve(node* a, int h) {
    m = 0;
    for (int i = 1; i <= n; i++) d[++m] = a[i].l, d[++m] = a[i].r;
    d[++m] = h;
    sort(d + 1, d + m + 1), m = unique(d + 1, d + m + 1) - d - 1;
    fill(f + 1, f + m + 1, 0);
    for (int i = 1; i <= n; i++) {
        int l = lower_bound(d + 1, d + m + 1, a[i].l) - d;
        int r = lower_bound(d + 1, d + m + 1, a[i].r) - d;
        if (l > r) swap(l, r);
        u64 u = rand64(), v = rand64();
        f[l + 1] += u, f[r + 1] -= u;
        f[1] += v, f[l + 1] -= v, f[r + 1] += v;
    }
    umap<u64, i64> mp;
    for (int i = 1; i <= m; i++) 
        f[i] += f[i - 1], mp[f[i]] += d[i] - d[i - 1];
    i64 res = 0;
    for (auto [k, v] : mp) chkmax(res, v);
    return res;
}

void _main() {
    cin >> n >> h >> w;
    for (int i = 1; i <= n; i++) cin >> a[i].l >> b[i].l >> a[i].r >> b[i].r;
    cout << solve(a, h) * solve(b, w);
}
```
