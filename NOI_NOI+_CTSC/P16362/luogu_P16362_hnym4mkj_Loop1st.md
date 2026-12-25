下面数组当成 0-indexed，令 $b \gets n - b$，则两个操作分别为排序 $[0, a)$ 和 $[b, n)$。
不妨设前缀和后缀排序都是稳定的，那么先将 $x$ 稳定排序一遍就能将问题转化为排列排序，记 $i$ 最后应该到 $p_i$ 的位置。
若 $a - b \le 0$，容易用前缀和维护。若 $a - b > 0$，则两个区间有交集 $[b, a)$。我们记 $p_i < b$ 的 $i$ 为 L 类元素，$p_i \ge a$ 的 $i$ 为 R 类元素，显然我们需要把 $[b, n)$ 的 L 类元素搬到 $[0, b)$，把 $[0, a)$ 的 R 类元素搬到 $[a, n)$。排序 $[0, a)$ 一次，至多 $a - b$ 个 R 类元素搬到了 $[b, a)$ 中，然后排序一次 $[b, n)$ 即可把这 $b - a$ 个 R 类元素搬到 $[a, n)$。
显然我们一定是交替进行操作一和操作二，如果先进行操作一，就是把每两次操作把 $a - b$ 个 R 类元素归位，并且从第二次开始每两次把 $a - b$ 个 $i \ge a$ 的 L 类元素归位，并且 $i \in [b, a)$ 的 L 类元素第一次就已经归位。先进行操作二也是同理的。容易发现这就是一个二维数点问题，用主席树维护，时间复杂度 $\mathcal{O}(n \log n)$。
```cpp
namespace Loop1st {
int n, Q, rt[N], c[N], p[N], s[N];
pii ord[N];
struct SegTree {
    int tot;
    struct Node {
        int ls, rs, cnt;
    } tr[N * 20];
    int update(int u, int x, int l = 0, int r = n - 1) {
        tr[++tot] = tr[u];
        tr[tot].cnt++;
        u = tot;
        if (l == r) return u;
        int mid = (l + r) >> 1;
        if (x <= mid) tr[u].ls = update(tr[u].ls, x, l, mid);
        else tr[u].rs = update(tr[u].rs, x, mid + 1, r);
        return u;
    }
    int query(int u, int x, int y, int l = 0, int r = n - 1) {
        if (!u || x > y) return 0;
        if (x <= l && r <= y) return tr[u].cnt;
        int mid = (l + r) >> 1, res = 0;
        if (x <= mid) res += query(tr[u].ls, x, y, l, mid);
        if (mid < y) res += query(tr[u].rs, x, y, mid + 1, r);
        return res;
    }
} sgt;
int ask(int x, int y) {
    if (x <= 0 || y <= 0) return 0;
    return sgt.query(rt[x], 0, y - 1);
}
void Main(int tc) {
    cin >> n >> Q;
    for (int i = 0; i < n; i++) cin >> c[i], ord[i] = {c[i], i};
    sort(ord, ord + n);
    for (int i = 0; i < n; i++) p[ord[i].second] = i;
    for (int i = 1; i <= n; i++) s[i] = s[i - 1] + (p[i - 1] != i - 1);
    for (int i = 0; i < n; i++) rt[i + 1] = sgt.update(rt[i], ord[i].second);
    while (Q--) {
        int a, b; cin >> a >> b;
        b = n - b;
        if (!s[n]) { cout << "0\n"; continue; }
        if (!s[b] || s[n] == s[a]) { cout << "1\n"; continue; }
        int len = a - b;
        int A = a - ask(a, a), B = b - ask(b, a), C = b - ask(a, b), D = b - ask(b, b);
        if (len <= 0) { cout << (s[a] == s[b] && !A && !D ? "2\n" : "-1\n"); continue; }
        cout << max(2, min(max(((A + len - 1) / len) << 1, ((B + len - 1) / len) << 1 | 1), max(((C + len - 1) / len) << 1 | 1, ((D + len - 1) / len) << 1))) << '\n';
    }
}

}
```
