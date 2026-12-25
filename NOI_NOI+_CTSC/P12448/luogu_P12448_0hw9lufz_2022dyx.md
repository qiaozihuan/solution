先想单次询问，既然求出所有长度为 $k$ 的区间最大值之和，我们不妨先假设所有这样的区间最大值均为全局最大值 $m$，然后考虑先删掉 $m$，剩余的区间最大值均不为 $m$，因此把答案减去剩余的区间数，然后再删 $m-1$，直到删掉 $1$，就能求出答案。与纯粹暴力不同的是，单点 $+1$ 对这个过程的影响非常小，设原来的值为 $x$，只有在删 $x+1$ 的时候会导致答案的改变，因此至少看起来就很有前途。

我们考虑多次询问怎么办，可以在过程中把所有的**极长**区间记录下来，所有长度 $\ge k$ 的区间才会对答案有影响。具体地，长度为 $x$ 的区间会使得答案减少 $x-k+1$，查询所有长度 $\ge k$ 的区间这件事可以直接用数据结构维护，记录区间个数 $cnt$ 和区间总长度 $sum$，就可以用 $sum-(k-1)cnt$ 来求出，也就是说我们只需要单点修改区间求和，两个树状数组即可。

但还有一个问题，怎么 $O(n \log n)$ 找出初始序列中的这些极长区间，但其实也是容易的，从大往小扫数，用 `set` 维护目前仍有数字的区间，设当前的扫到的值是 $x$，加入区间的时候直接加入 $x$ 个，删除也删除 $x$ 个，这样一个区间算入的次数正好就是存在的时间，也就是我们需要的个数。

这样修改也可以做了，我们发现修改的本质是删掉一个包含 $x$ 且 $a_x$ 恰好作为最大值的区间，从这个区间里扣掉 $x$，将两侧的区间加回去，因此我们需要用一个数据结构来维护：单点修改，求出一个数左侧/右侧最接近它且比它大的数的位置，这可以线段树来做。以左侧为例，找出区间 $[1,x]$ 在线段树上分解出的 $O(\log n)$ 个区间，从右到左判断是否存在 $\ge a_x$ 的点，若存在则进入子树来线段树二分，不难发现这样的复杂度是 $O(n \log n)$。

下面是代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define file(x) freopen(#x ".in", "r", stdin); freopen(#x ".out", "w", stdout);
#define ls (x << 1)
#define rs (ls ^ 1)
#define mid ((l + r) >> 1)
constexpr int N = 5e5 + 5;
int n, m, q, a[N], L[N << 2], R[N << 2], tree[N << 2], BIT[2][N];
char op;
vector <int> vec;
set <pair <int, int> > s;
vector <pair <int, int> > v;
inline int lowbit(int x) { return x & (-x); }
void modify(int k, int x, int y) { for (; x <= n; x += lowbit(x)) BIT[k][x] += y; }
void modify(int x, int y) { modify(0, x, y), modify(1, x, x * y); }
int query(int k, int x) { int ret = 0; for (; x; x -= lowbit(x)) ret += BIT[k][x]; return ret; }
void pushup(int x) { tree[x] = max(tree[ls], tree[rs]); }
void build(int l, int r, int x) {
    L[x] = l, R[x] = r;
    if (l == r) return (tree[x] = a[l]), void();
    build(l, mid, ls), build(mid + 1, r, rs);
    pushup(x);
}
void modify(int l, int r, int x, int y) {
    if (l == r) return (++tree[x]), void();
    if (y <= mid) modify(l, mid, ls, y);
    if (y > mid) modify(mid + 1, r, rs, y);
    pushup(x);
}
void getvec(int l, int r, int x, int y, int z) {
    if (y <= l && r <= z) return vec.push_back(x);
    if (y <= mid) getvec(l, mid, ls, y, z);
    if (z > mid) getvec(mid + 1, r, rs, y, z);
}
int getl(int l, int r, int x, int y) {
    if (l == r) return l;
    if (tree[rs] > y) return getl(mid + 1, r, rs, y);
    return getl(l, mid, ls, y);
}
int getr(int l, int r, int x, int y) {
    if (l == r) return l;
    if (tree[ls] > y) return getr(l, mid, ls, y);
    return getr(mid + 1, r, rs, y);
}
signed main() {
    cin.tie(0) -> sync_with_stdio(false);
    cin >> n >> q;
    for (int i = 1; i <= n; ++i) {
        cin >> a[i], m = max(m, a[i]);
        v.emplace_back(-a[i], i);
    }
    sort(v.begin(), v.end());
    s.insert({1, n}), modify(n, m);
    for (auto i : v) {
        int x = i.second;
        auto it = prev(s.lower_bound({x + 1, 0}));
        int l = it -> first, r = it -> second;
        modify(r - l + 1, -a[x]), s.erase(it);
        if (l != x) modify(x - l, a[x]), s.insert({l, x - 1});
        if (r != x) modify(r - x, a[x]), s.insert({x + 1, r});
    }
    // for (int i = 1; i <= n; ++i) cout << (query(i) - query(i - 1)) << ' ';
    build(1, n, 1);
    for (int i = 1, x; i <= q; ++i) {
        cin >> op >> x;
        if (op == '+') {
            vec.clear();
            getvec(1, n, 1, 1, x);
            reverse(vec.begin(), vec.end());
            int l = 0;
            for (int i : vec) {
                if (tree[i] <= a[x]) continue;
                l = getl(L[i], R[i], i, a[x]);
                break;
            }
            vec.clear();
            getvec(1, n, 1, x, n);
            int r = n + 1;
            for (int i : vec) {
                if (tree[i] <= a[x]) continue;
                r = getr(L[i], R[i], i, a[x]);
                break;
            }
            ++l, --r;
            // cout << l << ' ' << r << endl;
            modify(1, n, 1, x), ++a[x];
            modify(r - l + 1, -1);
            if (l != x) modify(x - l, 1);
            if (r != x) modify(r - x, 1);
        }
        if (op == '?') cout << (n - x + 1) * m - (query(1, n) - query(1, x - 1) - (query(0, n) - query(0, x - 1)) * (x - 1)) << '\n';
    }
}
```
