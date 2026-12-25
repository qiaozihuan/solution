你说的对虽然我不玩崩坏三但是

> 德丽莎·阿波卡利斯，手机游戏《崩坏3》及其衍生作品中的角色，天命大主教，曾任极东支部指挥官，圣芙蕾雅学园学园长，阿波卡利斯家家主，天命前S级女武神。因为天命主教奥托执行复活空之律者的计划，德丽莎带领极东支部叛离天命。柯洛斯藤事件后，德丽莎回归天命，继任主教一职。

## 思路

从 [P14957](https://www.luogu.com.cn/problem/P14957) 四维数点过来的，不难发现这就是裸的四维偏序，但是还是有一点区别。

不难设出状态 $f_i$ 表示打的最后一只崩坏兽是 $i$ 的最大可爱值，于是有 $f_i = \max\limits_{H_j\le H_i,E_j \le E_i, A_j \le A_i, D_j \le D_i}f_j + c_i$，当然可能处理 $f_i$ 时有满足的 $j$ 但 $f_j$ 还没被处理。

但是可以发现在排序后，若顺序处理 $f_i$ 就不会出现上述情况，于是在 CDQ 递归时应使用中序遍历，即先遍历左儿子再遍历当前节点最后递归右儿子，这样就可以保证顺序处理了，值得注意的是里外两层都要以上述顺序遍历。

再把树状数组维护的改为最大值即可。

几个坑点，首先要 `long long`，其次有负数极小值设 $10^{18}$，还有 [这个](https://www.luogu.com.cn/discuss/1227931)。

```c++
#include <bits/stdc++.h>
#define int long long
#define mid (l + r >> 1)
using namespace std;
const int N = 5e4 + 7, INF = 1e18;
int n, m, ans = -INF, f[N], tmp[N], num;
struct Node {
    int a, b, c, d, v;
    int id, o, oo;
}a[N], b[N], c[N];
bool cmpa(Node a, Node b) {
    // if (a.a == b.a)
    //     return a.v > b.v;
    return a.a < b.a;
}
bool cmpb(Node a, Node b) {return a.b < b.b;}
bool cmpc(Node a, Node b) {
    if (a.c != b.c)
        return a.c < b.c;
    return a.oo < b.oo;
}
struct Bit {
    int tr[N];
    int lowbit(int x) {return x & -x;}
    void init() {
        for (int i = 1; i <= n; i ++)
            tr[i] = -INF;
    }
    void update(int w, int x) {
        for (int i = w; i <= num; i += lowbit(i))
            tr[i] = max(tr[i], x);
    }
    int query(int w) {
        int res = -INF;
        for (int i = w; i; i-= lowbit(i))
            res = max(res, tr[i]);
        return res;
    }
    void Delete(int w) {
        for (int i = w; i <= num; i += lowbit(i))
            tr[i] = -INF;
    }
}tr;
void cdq2(int l, int r) {
    if (l == r)
        return;
    cdq2(l, mid);
    for (int i = l; i <= r; i ++)
        c[i] = b[i];
    for (int i = l; i <= mid; i ++)
        c[i].oo = 0;
    for (int i = mid + 1; i <= r; i ++)
        c[i].oo = 1;
    stable_sort(c + l, c + r + 1, cmpc);
    for (int i = l; i <= r; i ++) {
        if (!c[i].o && !c[i].oo)
            tr.update(c[i].d, f[c[i].id]);
        else if (c[i].o && c[i].oo)
            f[c[i].id] = max(f[c[i].id], tr.query(c[i].d) + c[i].v);
    }
    for (int i = l; i <= r; i ++)
        if (!c[i].o && !c[i].oo)
            tr.Delete(c[i].d);
    cdq2(mid + 1, r);
}
void cdq1(int l, int r) {
    if (l == r)
        return;
    cdq1(l, mid);
    for (int i = l; i <= r; i ++)
        b[i] = a[i];
    for (int i = l; i <= mid; i ++)
        b[i].o = 0;
    for (int i = mid + 1; i <= r; i ++)
        b[i].o = 1;
    stable_sort(b + l, b + r + 1, cmpb);
    cdq2(l, r);
    cdq1(mid + 1, r);
}
signed main() {
    cin >> n;
    tr.init();
    for (int i = 1; i <= n; i ++) {
        cin >> a[i].a >> a[i].b >> a[i].c >> a[i].d >> a[i].v;
        tmp[i] = a[i].d;
    }
    sort(tmp + 1, tmp + n + 1);
    num = unique(tmp + 1, tmp + n + 1) - tmp - 1;
    for (int i = 1; i <= n; i ++)
        a[i].d = lower_bound(tmp + 1, tmp + num + 1, a[i].d) - tmp;
    stable_sort(a + 1, a + n + 1, cmpa);
    // cerr << "QWQ";
    for (int i = 1, now = 0; i <= n; i ++) {
        if (a[i].v < 0)
            continue;
        if (a[i].a == a[now].a && a[i].b == a[now].b
        &&  a[i].c == a[now].c && a[i].d == a[now].d)
            a[m].v += a[i].v;
        else {
            a[++ m] = a[i];
            a[m].id = m, now = i;
        }
    }
    if (m == 0) {
        for (int i = 1; i <= n; i ++)
            ans = max(ans, a[i].v);
        cout << ans;
        return 0;
    }
    n = m;
    for (int i = 1; i <= n; i ++)
        f[i] = a[i].v;
    cdq1(1, n);
    for (int i = 1; i <= n; i ++)
        ans = max(ans, f[i]);
    cout << ans;
    return 0;
}
```
