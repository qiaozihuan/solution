挺是题的题。

感受一下这个排序操作。不难发现它只可能是四种情况：

- 不使用任何一次操作（答案是 $0$ 或 $-1$）。
- 使用一次 $a$ 操作。
- 使用一次 $b$ 操作。
- $a$ 和 $b$ 交替使用。

证明显然。

前三种考虑特判。具体地，我们维护前缀/后缀的最长有序数列与前后缀最值，然后 $O(1)$ 判断即可。

考虑最后一种情况。

首先，$a$ 和 $b$ 两个操作可能独立，这个需要特判掉。具体地，我们维护一些极长的有序段，然后判断 $[a + 1, n - b]$ 是否包含于一个有序段，再加上前后缀最值的判断即可判定。

然后考虑两个操作区间有交的情况。仔细思考，我们会发现交替一次大概是充当一个形如**搬运**的作用，把一些原来在前半段的数移到了后半段，又把一些原来在后半段的数移到了前半段。

然后我们贪心的思考，只要这种数全部移完了，那数组一定是有序的了。所以不难发现，最小次数就是**原来在前半段，但应该在后半段**和**原来在后半段，但应该在前半段**这两种数的数量的较大值除以一次搬运操作可搬运的最大数目再乘二。

显然一次搬运最多可搬运 $len = a - (n - b)$ 个数。

公式化地，我们设四类数。（其中 $A$，$B$，$C$，$D$ 代表这种数的数量）

- $A$：原来在 $[1, n - b]$，但应该在 $[a + 1, n]$。
- $B$：原来在 $[n - b + 1, a - 1]$，但应该在 $[a + 1, n]$。
- $C$：原来在 $[n - b + 1, a - 1]$，但应该在 $[1, a]$。
- $D$：原来在 $[a + 1, n]$，但应该在 $[1, a]$。

考虑在先 $a$ 和先 $b$ 中取较优的，则答案是：

$$
\max(2, \min(\max(1 + 2\left\lceil\dfrac{A}{len}\right\rceil, 2\left\lceil\dfrac{C + D}{len}\right\rceil),\max(1 + 2\left\lceil\dfrac{D}{len}\right\rceil, 2\left\lceil\dfrac{A + B}{len}\right\rceil)))
$$

::::info[小清新代码~]
```cpp
const int N = 2e5 + 7, K = 30;
int n, qq, a[N];
int pre[N], suf[N], pmx[N], smn[N];
int nxt[N];
int c[5][N];
int ans[N];
pii b[N];
pii q[N];

int ansl[N << 2];
struct node {
    int id, l, r, type, qid;
};
vector<node> r[N], l[N];

int tr[N];
inline void add(int x, int v) {
    for (int i = x; i <= n; i += i & -i) {
        tr[i] += v;
    }
}
inline int ask(int x) {
    int ret = 0;
    for (int i = x; i; i -= i & -i) {
        ret += tr[i];
    }
    return ret;
}

signed main() {
    std::ios::sync_with_stdio(false);   
    std::cin.tie(0);
    std::cout.tie(0);

    cin >> n >> qq;
    rep(i, 1, n) cin >> a[i], b[i].fi = a[i], b[i].se = i;
    sort(b + 1, b + 1 + n);
    rep(i, 1, n) a[i] = lower_bound(b + 1, b + 1 + n, mkp(a[i], i)) - b;
    pre[0] = 1;
    rep(i, 1, n) if (a[i] >= a[i - 1] && pre[i - 1]) pre[i] = 1;
    rep(i, 1, n) pmx[i] = max(pmx[i - 1], a[i]);
    suf[n + 1] = 1, a[n + 1] = oo;
    per(i, n, 1) if (a[i] <= a[i + 1] && suf[i + 1]) suf[i] = 1;
    nxt[n] = n;
    per(i, n - 1, 1) {
        if (a[i] <= a[i + 1]) nxt[i] = nxt[i + 1];
        else nxt[i] = i;
    }
    memset(smn, 0x3f, sizeof smn);
    per(i, n, 1) smn[i] = min(smn[i + 1], a[i]);
    int tot = 0;
    rep(i, 1, qq) {
        ans[i] = -2;
        int x, y;
        cin >> x >> y;
        if (pre[n]) { ans[i] = 0; continue; }
        if (pre[n - y] && a[n - y] <= smn[n - y + 1]) { ans[i] = 1; continue; }
        if (suf[x + 1] && a[x + 1] >= pmx[x]) {ans[i] = 1; continue; }
        if (x + y <= n) {
            if (x + y < n && nxt[x + 1] >= n - y && pmx[x] <= a[x + 1] && a[n - y] <= smn[n - y + 1]) {
                ans[i] = 2; 
            } else if (x + y == n && pmx[x] <= smn[x + 1]) {
                ans[i] = 2;
            } else {
                ans[i] = -1;
            }
            continue;
        }
        q[i].fi = x, q[i].se = y;
        r[n - y].pb({++tot, x + 1, n, 1, i});
        r[x].pb({++tot, x + 1, n, 2, i}), l[n - y].pb({tot, x + 1, n, 2, i});
        r[x].pb({++tot, 1, n - y, 3, i}), l[n - y].pb({tot, 1, n - y, 3, i});
        r[n].pb({++tot, 1, n - y, 4, i}), l[x].pb({tot, 1, n - y, 4, i});
    }
    rep(i, 1, n) {
        add(a[i], 1);
        for (auto it : l[i]) {
            ansl[it.id] = ask(it.r) - ask(it.l - 1);
        }
        for (auto it : r[i]) {
            c[it.type][it.qid] = ask(it.r) - ask(it.l - 1) - ansl[it.id];
        }
    }
    rep(i, 1, qq) if (ans[i] == -2) {
        int len = q[i].fi - n + q[i].se;
        int A = c[1][i], B = c[2][i], C = c[3][i], D = c[4][i];
        int ll = max(1ll + (A + len - 1) / len * 2, (C + D + len - 1) / len * 2);
        int rr = max(1ll + (D + len - 1) / len * 2, (A + B + len - 1) / len * 2);
        ans[i] = max(2ll, min(ll, rr));
    }
    rep(i, 1, qq) cout << ans[i] << '\n';

    return 0;
}
```
::::
