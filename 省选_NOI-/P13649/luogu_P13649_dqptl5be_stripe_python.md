竞选本题最搞笑做法。

首先考虑 DP。将所有点按 $y_i$ 降序排序造出拓扑序，然后记 $f_i$ 为考虑了前 $i$ 个点的最大得分，转移枚举一个 $j$ 满足 $\max(|x_i-x_j|,y_i-y_j) \le e_i$ 且 $i<j$，将 $f_i+s_j$ 转移到 $f_j$。

朴素转移是 $O(n^2)$ 的，根据实现方式可以获得 $39 \sim 70$ 分。

观察转移条件，不难整理为如下形式：

- $x_i-e_i \le x_j \le x_i+e_i$。
- $y_i-e_i \le y_j \le y_i$。

因此我们需要做 4-side 矩形的 chkmax 和单点查询，kdt 维护即可，复杂度 $O(n \sqrt{n})$。

然后你会发现只有 $80 \sim 87$ 分，原因是 $y_i$ 相同时转移会爆掉。

我们仔细阅读题面，我们发现[题目中 $y_i$ 有重时保证 $e_i $ 全相同](https://www.luogu.com.cn/article/waqp35yr)。

所以将 $y_i$ 相同且可以转移的元素缩成一段，同一层的连通块 $f$ 值相同，仍然用这个做法转移即可。

```cpp line-numbers
const int N = 2e5 + 5, inf = 1e9;
int n, h;
struct node {
    int x, y, e, w;
} a[N];
i64 f[N];

using point = pair<int, int>;
point b[N];
struct rect {
    int x1, y1, x2, y2, s;
    rect() : x1(inf), y1(inf), x2(-inf), y2(-inf), s(0) {}
} rec[N << 2];
i64 tag[N << 2];
#define ls (rt << 1)
#define rs (rt << 1 | 1)
void build(int l = 1, int r = n, int rt = 1) {
    rec[rt].s = r - l + 1;
    for (int i = l; i <= r; i++) {
        chkmin(rec[rt].x1, b[i].fi), chkmax(rec[rt].x2, b[i].fi);
        chkmin(rec[rt].y1, b[i].se), chkmax(rec[rt].y2, b[i].se);
    }
    if (l == r) return;
    int mid = (l + r) >> 1;
    int d = rec[rt].x2 - rec[rt].x1 < rec[rt].y2 - rec[rt].y1; 
    nth_element(b + l, b + mid, b + r + 1, [&](const point& a, const point& b) -> bool {
        if (d == 0) return $0(a) < $0(b);
        return $1(a) < $1(b);
    });
    build(l, mid, ls), build(mid + 1, r, rs);
}
void change(int x1, int y1, int x2, int y2, i64 c, int rt = 1) {
    if (c <= tag[rt]) return;
    if (rec[rt].x2 < x1 || rec[rt].x1 > x2) return;
    if (rec[rt].y2 < y1 || rec[rt].y1 > y2) return;
    if (x1 <= rec[rt].x1 && rec[rt].x2 <= x2 && 
        y1 <= rec[rt].y1 && rec[rt].y2 <= y2) return chkmax(tag[rt], c), void();
    if (rec[rt].s == 1) return;
    change(x1, y1, x2, y2, c, ls), change(x1, y1, x2, y2, c, rs);
}
i64 ask(int x, int y, int rt = 1) {
    if (!(rec[rt].x1 <= x && x <= rec[rt].x2 && rec[rt].y1 <= y && y <= rec[rt].y2)) return -1e18;
    if (rec[rt].s == 1) return tag[rt];
    return max({ask(x, y, ls), ask(x, y, rs), tag[rt]});
}

void _main() {
    cin >> n >> h; 
    for (int i = 1; i <= n; i++) {
        cin >> a[i].x >> a[i].y >> a[i].w >> a[i].e;
        b[i] = {a[i].x, a[i].y}; 
    }
    build();
    sort(a + 1, a + n + 1, [](const node& a, const node& b) -> bool {
        if (a.y == b.y) return a.x < b.x;
        return a.y > b.y;
    });
    for (int i = 1; i <= n; ) {
        int j = i;
        while (j <= n && a[j].y == a[i].y) j++; 
        for (int l = i, r = i; l < j; l = r + 1, r = l) {
            while (r + 1 < j && a[r + 1].x - a[r].x <= a[r].e) r++;
            i64 mx = 0, sum = 0;
            for (int k = l; k <= r; k++) chkmax(mx, ask(a[k].x, a[k].y)), sum += a[k].w;
            fill(f + l, f + r + 1, mx + sum);
            change(a[l].x - a[l].e, a[l].y - a[l].e, a[r].x + a[r].e, a[r].y, mx + sum);
        }
        i = j;
    }
    cout << *max_element(f + 1, f + n + 1);
}
```
