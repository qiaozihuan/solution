四维数点？还离线？那当然是使用我们的 CDQ 分治啦！

容易转化成偏序问题，先回顾一下三维偏序是如何用 CDQ 的：

- 首先我们按第一维排序；
- 然后定义 $\operatorname{CDQ}(l, r)$ 为处理 $[l, r]$ 内的问题，我们先调用 $\operatorname{CDQ}(l, \text{mid})$ 与 $\operatorname{CDQ}(\text{mid} + 1, r)$ 分别递归处理左右两边的问题；
- 这时我们就只需要处理跨过了区间中点的情况，我们把左右两部分分别按第二维排序，然后树状数组离线二位数点即可。

那么四维偏序如何处理？我们只需要再套一层 CDQ 即可：

- 首先我们按第一维排序；
- 对于外层的 CDQ，我们处理完左右两边后，由于左边的第一维一定不大于右边，因此我们标记一下每个元素属于哪边，随后就可以按第二维排序并进行内层 CDQ；
- 内层的 CDQ 就是正常的三维偏序，我们标记过哪边的第一维小，只需要注意这点即可。

代码（由于写这份代码时本人已从 OI 退役，因此下文用了 C++20 语法，不过并未影响重要部分的阅读）：

```cpp
namespace LCL {
    // 这个只是为了偷懒（不想写一堆 begin）
    template <typename T> auto operator+(vector<T> &a, int b) { return ranges::begin(a) + b; }
    template <typename T> auto operator-(vector<T> &a, int b) { return ranges::begin(a) - b; }
    template <typename T> auto operator-(const typename vector<T>::iterator &a, vector<T> &b) { return a - ranges::begin(b); }
    struct node {
        // flg: 是否为第一维较大的那部分；typ：是否为查询的矩形
        // 这里的 x2 是取过相反数的
        int x1, y1, x2, y2, flg, typ, id;
    };
    bool cmp1(const node &x, const node &y) { return tie(x.x1, x.x2, x.y1, x.y2) < tie(y.x1, y.x2, y.y1, y.y2); }
    bool cmp2(const node &x, const node &y) { return tie(x.x2, x.y1, x.y2) < tie(y.x2, y.y1, y.y2); }
    bool cmp3(const node &x, const node &y) { return tie(x.y1, x.y2) < tie(y.y1, y.y2); }
    // 这里的树状数组算的是后缀信息，只需要将常规树状数组的两个循环反过来即可
    struct BIT {
        int n;
        vi tr;
        BIT(int n) : n(n), tr(n + 1, 0) {}
        void upd(int x, int v) {
            for (; x; x -= lowb(x)) tr[x] += v;
        }
        void clr(int x) {
            for (; x; x -= lowb(x)) tr[x] = 0;
        }
        int ask(int x) {
            int res = 0;
            for (; x <= n; x += lowb(x)) res += tr[x];
            return res;
        }
    };
    void main() {
        int n, m;
        rd(n, m);
        vi ans(m + 1, 0), lsh(n + m);
        vector<node> a(n + m + 1);
        rep(i, 1, n) rd(a[i].x1, a[i].y1, a[i].x2, a[i].y2), a[i].x2 = -a[i].x2, lsh[i - 1] = a[i].y2, a[i].typ = 0;
        rep(i, n + 1, n + m) rd(a[i].x1, a[i].y1, a[i].x2, a[i].y2), a[i].x2 = -a[i].x2, a[i].typ = 1, lsh[i - 1] = a[i].y2, a[i].id = i - n;
        // 离散化 y2 这一维（话说这是我第一次写 ranges 版本的离散化，不重要）
        ranges::sort(lsh);
        auto [dl, dr] = ranges::unique(lsh);
        lsh.erase(dl, dr);
        rep(i, 1, n + m) a[i].y2 = ranges::lower_bound(lsh, a[i].y2) - lsh + 1;
        BIT bit(SZ(lsh));
        // 内层 cdq
        auto scdq = [&](auto &&scdq, int l, int r) -> void {
            if (l >= r) return;
            scdq(scdq, l, mid), scdq(scdq, mid + 1, r);
            ranges::stable_sort(a + l, a + mid + 1, cmp3);
            ranges::stable_sort(a + mid + 1, a + r + 1, cmp3);
            int i = l;
            rep(j, mid + 1, r) {
                while (i <= mid && a[i].y1 <= a[j].y1) {
                    if (!a[i].flg && !a[i].typ) bit.upd(a[i].y2, 1);
                    i++;
                }
                if (a[j].flg && a[j].typ) add(ans[a[j].id], bit.ask(a[j].y2));
            }
            rep(j, l, i) bit.clr(a[j].y2);
        };
        // 外层 cdq
        auto cdq = [&](auto &&cdq, int l, int r) {
            if (l >= r) return;
            cdq(cdq, l, mid), cdq(cdq, mid + 1, r);
            // 标记哪边是 x1 小的
            rep(i, l, mid) a[i].flg = 0;
            rep(i, mid + 1, r) a[i].flg = 1;
            ranges::stable_sort(a + l, a + r + 1, cmp2);
            scdq(scdq, l, r);
        };
        ranges::stable_sort(a + 1, a + n + m + 1, cmp1), cdq(cdq, 1, n + m);
        rep(i, 1, m) wtl(ans[i]);
    }
} // namespace LCL
```
