我草拟的这啥比 edge 怎么关掉没提示啊，白写 30min。

## Solution

前面的已经不想讲了，就是一个在 $[1,h]$ 区间选择前 $k$ 小的 $c_i$ 来加一，$h$ 从小到大枚举，然后答案就是 $\displaystyle\min\sum_{i}^{\max h}\binom{c_i}{2}$。

我们来详细讲讲如何将其优化到 $\Theta(n\log_2 n)$。

首先我们维护 $c_i$ 满足 $c_i\le c_{i-1}$，然后修改就是将 $[h-k+1,h]$ 全部加一，我们来考虑如何维持这个单调性。

我们设 $x=c_{h-k+1}$，然后找到最左边，最右边 $c$ 值等于 $x$ 的位置 $l$ 和 $r$，然后我们来画个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/328qn60y.webp)

图中，红色部分为 $[h-k+1,h]$，我们容易发现，修改 $[l,l+(k-(h-r))-1]\cup(r,h]$ 这个范围，也就是途中的蓝色和绿色区域，其修改的蓝色部分 $[l,l+(k-(h-r))-1]$ 这一段是和 $[h-k+1,r]$ 这一段的 $c_i$ 完全相等的。并且由于 $c_{r+1}<c_r$，$c_{l-1}>c_l$，所以说单调不减的单调性仍然不变。

而这个的维护就是比较简单的了，使用线段树维护 $c_i$，仅需单点查询，区间加，还有线段树上二分查询等于某个值的最右/最左节点即可，具体的由实现方式而异，如果还是不太明白的可以参考一下我的。

这个算法的时间复杂度为 $\Theta(n\log n)$，空间复杂度为 $O(n)$。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;

const LL kMaxN = 1e5 + 1;

LL n, m, t[kMaxN << 2], tag[kMaxN << 2];
struct N {
  LL h, k;
} a[kMaxN];

void add(LL x, LL d) {
  t[x] += d, tag[x] += d;
} 

void down(LL x) {
  if (tag[x]) {
    add(x << 1, tag[x]);
    add(x << 1 | 1, tag[x]);
    tag[x] = 0;
  }
}

void modify(LL x, LL l, LL r, LL a, LL b, LL d) {
  if (l > b || r < a) {
    return;
  }
  if (a <= l && r <= b) {
    add(x, d);
    return;
  }
  down(x);
  LL m = l + r >> 1;
  modify(x << 1, l, m, a, b, d), modify(x << 1 | 1, m + 1, r, a, b, d);
  t[x] = max(t[x << 1], t[x << 1 | 1]);
} 

LL query1(LL x, LL l, LL r, LL a, LL b) {
  if (l > b || r < a) {
    return 0;
  }
  if (a <= l && r <= b) {
    return t[x];
  }
  down(x);
  LL m = l + r >> 1;
  return max(query1(x << 1, l, m, a, b), query1(x << 1 | 1, m + 1, r, a, b)); 
}

LL query2(LL x, LL l, LL r, LL a) {
  if (l == r) {
    return l;
  }
  down(x);
  LL m = l + r >> 1;
  if (t[x << 1 | 1] >= a) {
    return query2(x << 1 | 1, m + 1, r, a);
  } else {
    return query2(x << 1, l, m, a);
  }
}

LL query(LL x, LL l, LL r) {
  if (l == r) {
    return t[x] * (t[x] - 1) / 2;
  }
  down(x);
  LL m = l + r >> 1;
  return query(x << 1, l, m) + query(x << 1 | 1, m + 1, r);
}

int main() {
  cin >> n;
  for (LL i = 1; i <= n; i++) {
    cin >> a[i].h >> a[i].k;
    m = max(m, a[i].h);
  }
  sort(a + 1, a + n + 1, [](N a, N b) {
    return a.h == b.h ? a.k < b.k : a.h < b.h;
  });
  for (LL i = 1; i <= n; i++) {
    LL h = a[i].h, k = a[i].k;
//    cout << k << ' ' << h << ' ';
    LL x = query1(1, 1, m, h - k + 1, h);
    LL l = query2(1, 1, m, x + 1) + 1, r = query2(1, 1, m, x);
    if (query1(1, 1, m, 1, 1) == x) {
      l = 1;
    }
    r = min(r, h);
//    cout << l << ' ' << r << '\n';
//    cout << r + 1 << ' ' << h << ' ' << l << ' ' << l + k + r - h - 1 << '\n';
    modify(1, 1, m, r + 1, h, 1), modify(1, 1, m, l, l + k + r - h - 1, 1);
  }
  cout << query(1, 1, m) << '\n';
  return 0;
}
```
