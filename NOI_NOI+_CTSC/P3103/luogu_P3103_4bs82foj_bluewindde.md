zyf 学长去年讲了，三月份补了，今天 @[modfisher](https://www.luogu.com.cn/user/605226) 追忆过去翻出这道题，于是记录这种做法。

---

把奶牛的位置和时间画成 x-t 图，横轴为位置，纵轴为时间。样例的 x-t 图如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/5lzjdysp.png?x-oss-process=image/resize,m_lfit,h_400)

奶牛看作二维平面上的点，原题中向右移动变为平面上向右上方移动，等待变为向上方移动。奶牛在平面上的移动轨迹组成一条折线。

如下左图，如果一头奶牛移动后折线将与另一头奶牛的折线相交，称其将要“撞上”另一条折线。根据题意，一头奶牛坐到座位上前，它左边与它挨着的奶牛都不能动，所以折线永远不交。如果一头奶牛将要撞上另一头，那么这头奶牛必须等待至其坐下，对应折线需要向上移动，如下右图。

![](https://cdn.luogu.com.cn/upload/image_hosting/gqrdqieo.png?x-oss-process=image/resize,m_lfit,h_300)

明显折线在斜向移动时不会相撞，所以只需要维护竖直的部分。明显一头奶牛只会受到其后面的奶牛影响，倒序处理。

考虑添加一头奶牛，如果它撞到很多条竖线，只需要考虑最后一条的高度，因为其它竖线对 $y = x$ 作差的结果一定小于最后一条竖线，通过平移能够消除其它竖线的影响，如下图。（这张图存在一点缺陷，落座时产生的竖线不需要被平移，平移了也没错，请注意区分）

![](https://cdn.luogu.com.cn/upload/image_hosting/clj8alyp.png?x-oss-process=image/resize,m_lfit,h_400)

相撞后由于等待产生的新竖线恰在原竖线左边一个单位，且高度与被撞上的竖线相等，可以看作被撞上的竖线向左平移了一个单位，因为被撞上的竖线不会再被撞。

平面上本来没有竖线，落座的奶牛多了，也便有了竖线。只有落座时会添加竖线，其总数为 $n$。

设竖线的最高点为 $(x, y)$（最低点的位置没有影响），维护点 $(x, y - x)$ 以消除斜向移动的影响。如果当前奶牛的座位为 $x_0$，则 $x \leqslant x_0$ 的所有竖线中，$y - x$ 最大的竖线就是撞上的最后一条竖线。处理答案后把撞上的竖线向左平移一个单位。最后插入落座的竖线。

平衡树维护 $y - x$ 的前缀最大值容易处理上述操作。注意插入落座的竖线后要将其后面 $y - x$ 小于它的竖线删除，以维护前缀最大值性质。时间复杂度 $O(n \log n)$。

```cpp
#include <chrono>
#include <iostream>
#include <random>

using namespace std;

mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());

int n;
struct {
    int a, b;
} a[200005];

int cnt;
struct fhq {
    int ls, rs, pri, x, y, val, tag;
} d[200005];
static inline void pushup(int p) {
    d[p].val = max(d[p].y, max(d[d[p].ls].val, d[d[p].rs].val));
}
static inline void pushtag(int p, int c) {
    if (!p)
        return;
    d[p].x -= c;
    d[p].y += c;
    d[p].val += c;
    d[p].tag += c;
}
static inline void pushdown(int p) {
    pushtag(d[p].ls, d[p].tag);
    pushtag(d[p].rs, d[p].tag);
    d[p].tag = 0;
}
static inline void split(int x, int p, int &u, int &v) {
    if (!p) {
        u = v = 0;
        return;
    }
    pushdown(p);
    if (d[p].x <= x)
        u = p, split(x, d[p].rs, d[p].rs, v);
    else
        v = p, split(x, d[p].ls, u, d[p].ls);
    pushup(p);
}
static inline void splity(int x, int p, int &u, int &v) {
    if (!p) {
        u = v = 0;
        return;
    }
    pushdown(p);
    if (d[p].y <= x)
        u = p, splity(x, d[p].rs, d[p].rs, v);
    else
        v = p, splity(x, d[p].ls, u, d[p].ls);
    pushup(p);
}
static inline int merge(int u, int v) {
    if (!u || !v)
        return u | v;
    if (d[u].pri > d[v].pri) {
        pushdown(u);
        d[u].rs = merge(d[u].rs, v);
        pushup(u);
        return u;
    } else {
        pushdown(v);
        d[v].ls = merge(u, d[v].ls);
        pushup(v);
        return v;
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; ++i)
        cin >> a[i].a >> a[i].b;
    int rt = ++cnt, ans = 0;
    for (int i = n; i; --i) {
        int u, v;
        split(a[i].a, rt, u, v);
        int x = d[u].val + a[i].a + a[i].b;
        ans = max(ans, x);
        pushtag(u, 1);
        int w = x - a[i].a + 1, z;
        splity(w, v, z, v);
        d[++cnt].pri = rnd();
        d[cnt].x = a[i].a;
        d[cnt].y = w;
        rt = merge(u, merge(cnt, v));
    }
    cout << ans << endl;
    return 0;
}
```
