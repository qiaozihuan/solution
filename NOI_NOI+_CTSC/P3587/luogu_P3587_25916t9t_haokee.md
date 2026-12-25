首先，原题面可以转换成选择区间 $[l,r]$ 使得对于任意一种颜色 $1\le i\le k$，$i$ 全部出现在 $[l,r]$ 中或全部不出现在 $[l,r]$ 中的方案数以及 $|n-2\cdot len|$ 的最小值（其中 $len=r-l+1$）。

考虑枚举 $r$ 统计满足条件的 $l$。由于颜色彼此之间是独立的，对于一个颜色 $i$，我们将所有满足条件的 $l$ 对应位置 $+1$，最终我们只需要统计 $[1,r]$ 中有多少个位置上的数等于 $k$。

由于每个颜色满足条件的位置至多构成两段区间，考虑使用线段树优化区间加减法。

对于任意一个 $i$，有以下几种情况：

- $r$ 在第一个 $i$ 颜色（假设为 $a_p$）的前面，则 $[1,p)$ 位置均满足要求（不包含任何 $i$）。
- $r$ 在相邻两个 $i$ 颜色中间（假设为 $a_p$ 和 $a_q$），则 $(p,q)$ 位置均满足要求（不包含任何 $i$）。
- $r$ 在最后一个 $i$ 颜色后面（假设为 $a_q$），设第一个 $i$ 颜色为 $a_p$，则 $[1,p]\cup (q,n]$ 均满足要求（包含所有 $i$ 和不包含任何 $i$）。

每个位置只需要处理一个颜色的更改，即 $\mathcal O(n)$ 次修改操作。

考虑如何快速查询区间当中有多少个等于 $k$ 的数。由于所有数的最大值一定不会超过 $k$，因此只需要维护区间 $\max$ 和 $\max$ 值的数量即可。

但是写完发现 WA 了，原因是链上截出 $[l,r]$ 并不完全等价于环上砍两截。

1. 错误统计了 $[1,n]$：
  - 答案直接 $-1$ 即可。
2. $[1,i]$ 和 $[i+1,n]$ 两等价方案被重复统计：
  - 统计有多少个 $[1,i]$ 满足条件并减去即可。

第一问就做完了，时间复杂度 $\mathcal O(n\log n)$。

考虑第二问。显然我们需要让 $len$ 尽可能接近 $\cfrac{n}{2}$，这样分开后两序列长度绝对差最小。由于我们枚举了 $r$，最优的 $l$ 可以算出来，因此只需要在线段树上找 $l$ 的前驱与后继取最优。时间复杂度也是 $\mathcal O(n\log n)$。

```cpp
#include <iostream>

using namespace std;

const int kMaxN = 1e6 + 5;

// sum_app：每个颜色的总出现次数
// cur_app：每个颜色的当前出现次数
// prv：同颜色的上一个出现位置
// nxt：同颜色的下一个出现位置
int a[kMaxN], mx[4 * kMaxN], cnt[4 * kMaxN], tag[4 * kMaxN], lst[kMaxN], sum_app[kMaxN], cur_app[kMaxN], prv[kMaxN], nxt[kMaxN], fir[kMaxN], n, k, ans = 1e9;
long long sum;

void build(int p, int l, int r) {
  cnt[p] = r - l + 1;
  if (l == r) {
    return;
  }
  int m = (l + r) / 2;
  build(2 * p, l, m);
  build(2 * p + 1, m + 1, r);
}

void pushUp(int p) {
  mx[p] = max(mx[2 * p], mx[2 * p + 1]);
  cnt[p] = (mx[2 * p] == mx[p]) * cnt[2 * p] +
           (mx[2 * p + 1] == mx[p]) * cnt[2 * p + 1];
}

void addTag(int p, int d) {
  mx[p] += d;
  tag[p] += d;
}

void pushDown(int p) {
  if (!tag[p]) {
    return;
  }
  addTag(2 * p, tag[p]);
  addTag(2 * p + 1, tag[p]);
  tag[p] = 0;
}

// 区间加
void modify(int p, int l, int r, int s, int t, int d) {
  if (s > t) {
    return;
  }
  if (s <= l && r <= t) {
    addTag(p, d);
    return;
  }
  pushDown(p);
  int m = (l + r) / 2;
  if (s <= m) {
    modify(2 * p, l, m, s, t, d);
  }
  if (m < t) {
    modify(2 * p + 1, m + 1, r, s, t, d);
  }
  pushUp(p);
}

// 查询 [s, t] 中有多少个数等于 k
int query(int p, int l, int r, int s, int t) {
  if (s <= l && r <= t) {
    return (mx[p] == k) * cnt[p];
  }
  pushDown(p);
  int m = (l + r) / 2, res = 0;
  if (s <= m) {
    res += query(2 * p, l, m, s, t);
  }
  if (m < t) {
    res += query(2 * p + 1, m + 1, r, s, t);
  }
  return res;
}

// 查询 tar 位置的前驱，需满足等于 k
int findPre(int p, int l, int r, int s, int t, int tar) {
  if (s > r || t < l || l > tar || mx[p] != k) {
    return -1;
  }
  if (l == r) {
    return l;
  }
  int m = (l + r) / 2;
  pushDown(p);
  if (tar > m) {
    int res = findPre(2 * p + 1, m + 1, r, s, t, tar);
    if (res != -1) {
      return res;
    }
  }
  return findPre(2 * p, l, m, s, t, tar);
}

// 查询 tar 位置的后继，需满足等于 k
int findSuf(int p, int l, int r, int s, int t, int tar) {
  if (s > r || t < l || r < tar || mx[p] != k) {
    return -1;
  }
  if (l == r) {
    return l;
  }
  int m = (l + r) / 2;
  pushDown(p);
  if (tar <= m) {
    int res = findSuf(2 * p, l, m, s, t, tar);
    if (res != -1) {
      return res;
    }
  }
  return findSuf(2 * p + 1, m + 1, r, s, t, tar);
}

int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n >> k;
  build(1, 1, n);
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    if (++sum_app[a[i]] == 1) {
      modify(1, 1, n, 1, i - 1, 1);  // 不包含当前任何颜色
      fir[a[i]] = i;
    }
    prv[i] = lst[a[i]];
    nxt[lst[a[i]]] = i;
    lst[a[i]] = i;
  }
  for (int i = 1; i <= k; i++) {
    nxt[lst[i]] = n + 1;
  }
  for (int i = 1; i <= n; i++) {
    modify(1, 1, n, prv[i] + 1, i - 1, -1);  // 删掉上一节的贡献
    modify(1, 1, n, i + 1, nxt[i] - 1, 1);  // 不包含任何当前颜色
    if (++cur_app[a[i]] == sum_app[a[i]]) {  // 包含所有当前颜色
      modify(1, 1, n, 1, fir[a[i]], 1);
    }
    int tar = max(1, i - (n / 2) + 1);  // 最优位置
    sum += query(1, 1, n, 1, i);
    auto update = [&](int x) {  // 统计进答案
      if (x < 1 || x > i) {
        return;
      }
      ans = min(ans, abs(n - 2 * (i - x + 1)));
    };
    // 分别找最优位置的前驱后继
    update(findPre(1, 1, n, 1, i, tar));
    update(findSuf(1, 1, n, 1, i, tar));
  }
  // 减掉被重复统计的 [1, i] 与 [i+1, n]
  fill(cur_app + 1, cur_app + k + 1, 0);
  int include = 0;
  for (int i = 1; i < n; i++) {
    include += ++cur_app[a[i]] == 1;
    include -= cur_app[a[i]] == sum_app[a[i]];
    sum -= !include;
  }
  cout << sum - 1 << ' ' << ans << '\n';  // 注意 [1, n] 方案要减掉
  return 0;
}
```
