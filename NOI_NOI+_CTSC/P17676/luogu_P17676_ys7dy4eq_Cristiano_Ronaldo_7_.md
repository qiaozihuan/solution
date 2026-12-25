先记现在要旋转的点是 $x,y$，旋转中心是 $x_0,y_0$，然后用三角函数推一下，可以得到：
- 当角度是 $90^\circ$，那么旋转到的点是 $(y+x_0-y_0,-x+x_0+y_0)$
- 当角度是 $180^\circ$，那么旋转到的点是 $(-x+2\times x_0,-y+2\times y)$。
- 当角度是 $270^\circ$，那么旋转的点是 $(-y+x_0+y_0,x-x_0+y_0)。$

要得到最小的面积，那么只要得到全局的最左边，最右边和最上最下的坐标即可，因为还要区间修改，不难想到线段树，维护五个 $tag$，分别为是否交换 $x$ 和 $y$ 的 $swp$，是否取反 $x$ 的 $xf$（$yf$ 同理），$x$ 的偏移量 $add_x$（$yf$ 同理），然后在修改时以**交换** $\rightarrow$ **取反** $\rightarrow$ **偏移**去维护即可。

具体细节参考一下代码。

:::success[cpp]
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using pii = pair<int, int>;
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid ((l + r) >> 1)
const int N = 2e5 + 10, inf = 1e9;
struct seg {
    int min_x, min_y, max_x, max_y, add_x, add_y;
    bool xf, yf, swp;
    seg operator*(const seg& a) {
        seg c;
        c.max_x = max(max_x, a.max_x);
        c.max_y = max(max_y, a.max_y);
        c.min_x = min(min_x, a.min_x);
        c.min_y = min(min_y, a.min_y);
        return c;
    }
    void clear_tag() {
        xf = yf = swp = add_x = add_y = 0;
    }
    void Swap() {
        swap(min_x, min_y);
        swap(max_x, max_y);
        swap(add_x, add_y);
        swap(xf, yf);
        swp ^= 1;
    }
    void Flip_x() {
        swap(min_x, max_x);
        min_x *= -1;
        max_x *= -1;
        add_x *= -1;
        xf ^= 1;
    }
    void Flip_y() {
        swap(min_y, max_y);
        min_y *= -1;
        max_y *= -1;
        add_y *= -1;
        yf ^= 1;
    }
    void add_tag(seg tag) {
        if (tag.swp) Swap();
        if (tag.xf) Flip_x();
        if (tag.yf) Flip_y();
        max_x += tag.add_x;
        min_x += tag.add_x;
        max_y += tag.add_y;
        min_y += tag.add_y;
        add_x += tag.add_x;
        add_y += tag.add_y;
    }
} tr[N << 2];
pii pt[N];
void push_up(int p) {
    tr[p] = tr[ls] * tr[rs];
}
void push_down(int p) {
    tr[ls].add_tag(tr[p]);
    tr[rs].add_tag(tr[p]);
    tr[p].clear_tag();
}
void build(int p, int l, int r) {
    if (l == r) {
        tr[p].max_x = tr[p].min_x = pt[l].first;
        tr[p].max_y = tr[p].min_y = pt[l].second;
        return;
    }
    tr[p].max_x = tr[p].max_y = inf;
    tr[p].min_x = tr[p].min_y = -inf;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    push_up(p);
}
void update(int p, int l, int r, int L, int R, seg tag) {
    if (r < L || R < l) return;
    if (L <= l && r <= R) return tr[p].add_tag(tag), void();
    push_down(p);
    update(ls, l, mid, L, R, tag);
    update(rs, mid + 1, r, L, R, tag);
    push_up(p);
}
int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n, q;
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        cin >> pt[i].first >> pt[i].second;
    }
    build(1, 1, n);
    while (q--) {
        int l, r, x, y, a;
        cin >> l >> r >> x >> y >> a;
        if (a == 90) update(1, 1, n, l, r, {0, 0, 0, 0, x - y, x + y, 0, 1, 1});
        if (a == 180) update(1, 1, n, l, r, {0, 0, 0, 0, x + x, y + y, 1, 1, 0});
        if (a == 270) update(1, 1, n, l, r, {0, 0, 0, 0, x + y, y - x, 1, 0, 1});
        cout << 1ll * (tr[1].max_x - tr[1].min_x) * (tr[1].max_y - tr[1].min_y) << "\n";
    }
    return 0;
}
```
:::
