[清零警报器](https://www.luogu.com.cn/article/12j8cfca)。

模拟赛搬了这个题，赛时胡了一个分块优化建图做法，根号空间怒砍 68pts。

考虑使用线段树维护。对于一个警报器，将其挂在线段树的 $O(\log n)$ 个节点上，询问是单点修改。直接对线段树节点上挂的警报器暴力修改不可行，可以记录子树和，只对子树和 $\le 1$ 的警报器进行修改。

由于每个警报器至多会被 $\log$ 段区间暴力修改 $2$ 次，从而均摊复杂度 $O(m \log n)$。注意不要实现成 2log。

```cpp line-numbers
const int N = 5e5 + 5;
int n, m, l[N], r[N], w[N]; i64 ans;
#define ls (rt << 1)
#define rs (rt << 1 | 1)
vector<int> val[N << 2];
int cnt[N << 2];
void pushup(int rt) {cnt[rt] = cnt[ls] + cnt[rs];}
void build(int l = 1, int r = n, int rt = 1) {
    val[rt].clear();
    if (l == r) return cnt[rt] = 1, void();
    int mid = (l + r) >> 1;
    build(l, mid, ls), build(mid + 1, r, rs), pushup(rt);
}
void modify(int tl, int tr, int c, int l = 1, int r = n, int rt = 1) {
    if (tl <= l && r <= tr) return val[rt].emplace_back(c), void();
    int mid = (l + r) >> 1;
    if (tl <= mid) modify(tl, tr, c, l, mid, ls);
    if (tr > mid) modify(tl, tr, c, mid + 1, r, rs);
}
void push(i64 x, int c) {
    w[x] -= c;
    if (w[x] == 1) ans += x * x;
    if (w[x] == 0) ans -= x * x;
}
void update(int x, int l = 1, int r = n, int rt = 1) {
    cnt[rt]--;
    if (cnt[rt] == 1) for (int i : val[rt]) push(i, r-l);
    if (cnt[rt] == 0) for (int i : val[rt]) push(i, 1);
    if (l == r) return;
    int mid = (l + r) >> 1;
    if (x <= mid) update(x, l, mid, ls);
    else update(x, mid + 1, r, rs);
}

void _main() {
    cin >> n >> m; ans = 0;
    build();
    for (i64 i = 1; i <= m; i++) {
        cin >> l[i] >> r[i]; l[i]++, r[i]++;
        w[i] = r[i] - l[i] + 1;
        modify(l[i], r[i], i);
        if (w[i] == 1) ans += i * i;
    }
    cout << ans << ' ';
    for (i64 i = 1, x; i <= n; i++) {
        cin >> x, x = (x + ans) % n + 1;
        vec.clear(), update(x);
        cout << ans << ' ';
    }
    cout << '\n';
} 
```
