> [full version](https://www.luogu.com.cn/blog/Moeebius/noip-2023-sol)
>
> [原](https://qoj.ac/problem/3300)，[jls sol](https://www.luogu.com.cn/blog/jiangly/xxi-open-cup-gp-of-korea)

发现题意等价于：在一个 $n$ 行 $m$ 列的网格图上，$(i,j)$ 的权值是 $a_i-b_j$，每次只能向下/向右/向右下方走一格，求出能否从 $(1,1)$ 走到 $(n,m)$，并且路径上每个点正负性都相同，且不能为 $0$。

进一步地：
- 可以发现正负性的要求其实和 $a_1,b_1$ 的大小关系有关，特判掉 $a_1=b_1$ 的情况（无解），若 $a_1<b_1$ 则交换两个序列。然后转化成要求每个点权值大于 $0$。

- 向右下方走一格是没有意义的，一定可以被替换成向右和向下的组合。

---

考虑什么时候会走不到：

- 1. 一整行都不合法，即 $\min\{a\} \le \min\{b\}$
- 2. 一整列都不合法，即 $\max\{b\} \ge \max\{a\}$
- 3. 起点被围住了：$\exists (x,y)$ 使得 $(x,1),(x,2),\dots,(x,y)$ 和 $(1,y),(2,y),\dots,(x,y)$ 均不合法。
- 4. 终点被围住了：$\exists (x,y)$ 使得 $(x,y),(x,y+1),\dots,(x,m)$ 和 $(x,y),(x+1,y),\dots,(n,y)$ 均不合法。

如果以上 $4$ 种情况都不存在，则 **一定有解**。

**Proof:**

- 起点和终点一定合法；
- 一定存在某一整列合法、某一整行合法，设该行、该列交点为 $(p,q)$；
- 由于起点没有被围住，一定存在 $(p',q)\ (p'<p)$ 或 $(p,q')\ (q'<q)$ 满足其为起点或其所在的一行/一列均合法。直接从该点走过来即可。终点同理。
- 容易发现，这样一定可以找到一组解。

---

由此，有一个简单的 $O(n\log m)$ 做法：

- 第一种和第二种不合法的情况可以直接判掉。
- 对于第三种，枚举 $x$，二分出最大的 $y$ 满足 $\min_{i=1}^{y}\{b_i\}\ge a_x$，若 $\max_{i=1}^{y}\{b_i\}\ge \max_{i=1}^{x}\{a_i\}$ 则不合法。
- 对于第四种，我们可以把序列 `reverse` 之后再做一遍。

可以获得 [$\mathtt{75pts}$](https://www.luogu.com.cn/record/137186564) 的高分！

---

考虑优化到线性。

容易发现有可能对答案造成影响的 $a_i$ 是一个严格递减序列；于是我们需要找的 $y$ 也有了单调性。可以把二分扬了！

时间复杂度 $O(\sum n+m)$。

```cpp
constexpr ll MAXN = 5e5 + 5;
int c, n, m, q, a[MAXN], b[MAXN], maxa[MAXN], maxb[MAXN], mina[MAXN],
    minb[MAXN];
il int cmp(int x, int y) { return x == y ? 0 : (x < y ? -1 : 1); }
il void init_val() {
  maxa[0] = maxb[0] = -1;
  mina[0] = minb[0] = 1e9 + 5;
  For(i, 1, n) maxa[i] = max(maxa[i - 1], a[i]),
               mina[i] = min(mina[i - 1], a[i]);
  For(i, 1, m) maxb[i] = max(maxb[i - 1], b[i]),
               minb[i] = min(minb[i - 1], b[i]);
}
il void solve() {
  if (!cmp(a[1], b[1]))
    return putchar('0'), void();
  int tp = cmp(a[1], b[1]);
  if (tp == 1) {
    init_val();
    if (mina[n] <= minb[m] || maxa[n] <= maxb[m])
      return putchar('0'), void();
    int p = 1;
    For(i, 1, n) {
      if (a[i] >= mina[i - 1])
        continue;
      while (p <= m && minb[p] >= a[i])
        p++;
      if (maxb[p - 1] >= maxa[i])
        return putchar('0'), void();
    }
    reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
    init_val();
    p = 1;
    For(i, 1, n) {
      if (a[i] >= mina[i - 1])
        continue;
      while (p <= m && minb[p] >= a[i])
        p++;
      if (maxb[p - 1] >= maxa[i]) {
        reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
        return putchar('0'), void();
      }
    }
    reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
    return putchar('1'), void();
  } else {
    init_val();
    if (mina[n] >= minb[m] || maxa[n] >= maxb[m])
      return putchar('0'), void();
    int p = 1;
    For(i, 1, n) {
      if (a[i] <= maxa[i - 1])
        continue;
      while (p <= m && maxb[p] <= a[i])
        p++;
      if (minb[p - 1] <= mina[i])
        return putchar('0'), void();
    }
    reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
    init_val();
    p = 1;
    For(i, 1, n) {
      if (a[i] <= maxa[i - 1])
        continue;
      while (p <= m && maxb[p] <= a[i])
        p++;
      if (minb[p - 1] <= mina[i]) {
        reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
        return putchar('0'), void();
      }
    }
    reverse(a + 1, a + 1 + n), reverse(b + 1, b + 1 + m);
    return putchar('1'), void();
  }
}
il void solver_main() {
  freopen("expand.in", "r", stdin);
  freopen("expand.out", "w", stdout);
  read(c, n, m, q);
  For(i, 1, n) read(a[i]);
  For(i, 1, m) read(b[i]);
  solve();
  while (q--) {
    vector<pii> oa, ob;
    int k1, k2;
    read(k1, k2);
    For(i, 1, k1) {
      int p, v;
      read(p, v);
      oa.eb(p, v), swap(a[p], oa.back().se);
    }
    For(i, 1, k2) {
      int p, v;
      read(p, v);
      ob.eb(p, v), swap(b[p], ob.back().se);
    }
    solve();
    for (auto [p, v] : oa)
      a[p] = v;
    for (auto [p, v] : ob)
      b[p] = v;
  }
}
```
