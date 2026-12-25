给出向量 $A = (A_1, A_2, A_3, \cdots, A_n)$，求

$$
\sum_{1 \le l \le r \le n}\gcd\{A_l, A_{l + 1}, \cdots, A_{r - 1}, A_r\} \cdot \max\{A_l, A_{l + 1}, \cdots, A_{r - 1}, A_r\} \bmod 10^9 + 7。
$$

$1 \le n \le 2 \times 10^5, 1 \le A_i \le 10^9$。$1 \text{ s}, 512 \text{ MiB}$。

---

记 $\mathbb{A}[l, r] = \{A_l, A_{l + 1}, \cdots, A_{r - 1}, A_r\}$，考虑将答案转化为
$$
\sum_{r = 1}^n \sum_{l = 1}^r \gcd\mathbb{A}[l, r] \cdot \max\mathbb{A}[l, r]。
$$
考虑已知区间 $\mathbb{A}[1, k - 1], \mathbb{A}[2, k - 1], \cdots, \mathbb{A}[k - 1, k - 1]$ 的答案，要将答案扩展至 $\mathbb{A}[1, k], \mathbb{A}[2, k], \cdots, \mathbb{A}[k, k]$ 的情况。

维护最大值和，不难发现我们要修改的区间一定是 $\mathbb{A}[1, k]$ 的一个后缀（当然也有可能不需要修改任何值），容易用线段树二分、区间赋值、区间求和实现。

下面考虑最大公约数的修改。

设长度为 $k - 1$ 的向量 $B$，其中 $B_i = \gcd\mathbb{A}[i, k - 1]$。显然，$B$ 单调不减。

我们往 $B$ 的末尾加入一个新的值 $B_k = A_k$，会对前面的值产生影响。我们暴力地用链表维护颜色段即可。由于两个颜色段的值至少是倍数关系，这一操作的复杂度应当是 $\mathcal{O}(\log V)$ 的。

此时从 $\mathbb{A}[1, k - 1]$ 拓展至 $\mathbb A[1, k]$，我们对 $\mathcal O(\log V)$ 个有相同 $\gcd$（记为 $g$）的段分别求出该段对答案的贡献

$$
g \cdot \sum_{i = l}^r \max \mathbb{A}[i, k],
$$

显然能做到 $\mathcal{O}(n \log n \log V)$，可以通过此题。

:::success[Sample Code]
```cpp
using t64 = std::array<i64, 3>;
void solve(i32 _) {
#define mid ((l + r) >> 1)
#define ls (pos << 1)
#define rs (pos << 1 | 1)
  i32 n;
  std::cin >> n;
  std::vector<i64> a(n + 2, 0);
  for (i32 i = 1; i <= n; i++) std::cin >> a[i];
  struct SegmentTree {
    struct node {
      i64 mx, mn, val, tag;
      node operator+(const node& y) const {
        node ret = {0, 0, 0, -1};
        ret.mx = std::max(mx, y.mx);
        ret.mn = std::min(mn, y.mn);
        ret.val = mod(val + y.val);
        return ret;
      }
    };
    std::vector<node> t;
    SegmentTree(i32 n) {
      t.resize(n * 4 + 2), std::fill(t.begin(), t.end(), (node){0, 0, -1});
    }
    void pushup(i32 pos) { t[pos] = t[ls] + t[rs]; }
    void addtag(i32 l, i32 r, i64 x, i32 pos) {
      t[pos].mx = t[pos].mn = x, t[pos].val = mod(x * (r - l + 1)),
      t[pos].tag = x;
    }
    void pushdown(i32 l, i32 r, i32 pos) {
      if (~t[pos].tag)
        addtag(l, mid, t[pos].tag, ls), addtag(mid + 1, r, t[pos].tag, rs);
      t[pos].tag = -1;
    }
    void build(std::vector<i64>& a, i32 l, i32 r, i32 pos) {
      if (l == r) return t[pos] = {a[l], a[l], a[l], -1}, void();
      build(a, l, mid, ls), build(a, mid + 1, r, rs), pushup(pos);
    }
    i32 search(i32 st, i32 ed, i64 x, i32 l, i32 r, i32 pos) {
      if (l == r) return l;
      pushdown(l, r, pos);
      if (st <= mid and t[ls].mn < x) {
        i32 tmp = search(st, ed, x, l, mid, ls);
        if (~tmp) return tmp;
      }
      if (mid + 1 <= ed and t[rs].mn < x)
        return search(st, ed, x, mid + 1, r, rs);
      return -1;
    }
    void modify(i32 st, i32 ed, i32 x, i32 l, i32 r, i32 pos) {
      if (st <= l and r <= ed) return addtag(l, r, x, pos);
      pushdown(l, r, pos);
      if (st <= mid) modify(st, ed, x, l, mid, ls);
      if (mid + 1 <= ed) modify(st, ed, x, mid + 1, r, rs);
      pushup(pos);
    }
    i64 query(i32 st, i32 ed, i32 l, i32 r, i32 pos) {
      if (st <= l and r <= ed) return t[pos].val;
      i64 ret = 0;
      pushdown(l, r, pos);
      if (st <= mid) ret = mod(ret + query(st, ed, l, mid, ls));
      if (mid + 1 <= ed) ret = mod(ret + query(st, ed, mid + 1, r, rs));
      return ret;
    }
  } t(n);
  std::list<t64> lst;
  lst.push_front({1, 1, a[1]});
  i64 ans = mod(a[1] * a[1]);
  t.build(a, 1, n, 1);
  for (i32 i = 2; i <= n; i++) {
    lst.push_front({i, i, a[i]});
    auto it = lst.begin();
    while (it != lst.end()) {
      auto [l, r, x] = *it;
      if (std::gcd(x, a[i]) != x) (*it)[2] = x = std::gcd(x, a[i]);
      if (it != lst.begin() and (*std::prev(it))[2] == x) {
        (*it)[1] = (*std::prev(it))[1];
        lst.erase(std::prev(it));
      }
      ++it;
    }
    it = lst.begin();
    i32 p = t.search(1, i - 1, a[i], 1, n, 1);
    if (~p) t.modify(p, i - 1, a[i], 1, n, 1);
    for (; it != lst.end(); it++) {
      auto [l, r, x] = *it;
      ans = mod(ans + mod(t.query(l, r, 1, n, 1) * x));
    }
  }
  std::cout << ans << endl;
  return void();
}
```
:::


你们好呀我是超大常数选手。
