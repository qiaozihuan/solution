# [P14188 Barkley III](https://www.luogu.com.cn/problem/P14188)

推销我的[博客园。](https://www.cnblogs.com/wnsyou-blog/p/22385735/P14188_solution)
## 题意

给定一个长为 $n$ 的整数序列 $a$，现有 $q$ 次操作：

- 操作 $1$：将 $a_{l\sim r}$ 全部与 $x$ 执行按位与操作。
- 操作 $2$：将 $a_s$ 赋值为 $x$。
- 操作 $3$：查询区间 $[l,r]$ 在去掉**恰好一个数后**的按位与和的最大值，保证区间中至少有两个数。

### 数据范围

- $2\leqslant n\leqslant 10^6$。
- $1\leqslant q\leqslant 10^6$。
- $0\leqslant a_i,x<2^{63}$。

## 思路

先看这几种操作，区间修改，单点修改，区间查询，感觉能用线段树。

观察一下查询，发现这个可以变成找到最高位使得只有一个数在这个位置上为 $0$，然后把它去掉再求与和，然后就有一个很显然的 $O((n+q)\log n \log V)$ 做法，线段树维护每个位置上有几个 $0$，如果是一个就记录一下编号。

但在本题数据范围下难以通过，考虑用更快的方式来维护这个东西。

假如你先不考虑记录位置，只记录个数呢？因为若有两个及以上的 $0$，其效果都等同于两个，都不用考虑，也就是说个数只有 $0,1,\geqslant 2$ 三种情况，可以用**两个 long long 来记录每一位的信息。**

具体维护也简单，区间按位与相当于是某些位置直接变为 $\geqslant 2$（叶子节点特判），用按位或来更新，然后合并时也只需要注意两个 $1$ 合并成 $2$ 的情况。

接下来考虑怎么用这个东西求出答案，首先你可以找到整个区间的个数为 $1$ 的最高位，然后你会发现，由于这个位只会出现一个 $0$，那么可以使用线段树上二分来求解，具体实现可以看代码。

### 复杂度

- 时间：$O((n+q)\log n)$。
- 空间：$O(n)$。

## Code

```cpp
#include <iostream>
#define _1 (__int128)1

using namespace std;
using ll = long long;
using pii = pair<int, int>;
using ull = unsigned long long; // 用 ull 会比较方便
using puu = pair<ull, ull>;

void FileIO (const string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

const int N = 1e6 + 10;

int n, q;
ull a[N], lzy[N * 4], all[N * 4], t;
puu tr[N * 4], ans;

puu Merge (puu x, puu y) {
  puu ret;
  ret.second = x.second | y.second | (x.first & y.first);
  ret.first = (x.first ^ y.first) & (~ret.second);
  // 需要注意一个位置不要同时打上 1 和 >= 2 的标记，当然你最后再判断也可以。
  return ret;
}

void pushup (int id) {
  tr[id] = Merge(tr[id * 2], tr[id * 2 + 1]), all[id] = all[id * 2] & all[id * 2 + 1];
}

void Do (int id, int l, int r, ull z) { // 对一个区间做 & z
  all[id] &= z;
  if (l == r) tr[id].first |= (~z);
  else tr[id].second |= (~z), tr[id].first &= z, lzy[id] &= z;
}

void pushdown (int id, int l, int r) {
  if (l == r) return ;
  int mid = (l + r) >> 1;
  Do(id * 2, l, mid, lzy[id]), Do(id * 2 + 1, mid + 1, r, lzy[id]);
  lzy[id] = -1; // 懒标记用全 1 避免错误
}

void build (int id, int l, int r) {
  lzy[id] = -1;
  if (l == r) {
    all[id] = a[l];
    for (int i = 62; i >= 0; i--)
      tr[id].first += (!(a[l] >> i & 1)) * (1ll << i); // 记录为 0 的位置
    return ;
  }
  int mid = (l + r) >> 1;
  build(id * 2, l, mid), build(id * 2 + 1, mid + 1, r);
  pushup(id);
}

void modify (int id, int l, int r, int x, int y, ull z) { // 区间 & z
  if (l >= x && r <= y) {
    Do(id, l, r, z);
    return ;
  } else if (l > y || r < x) return ;
  int mid = (l + r) >> 1;
  pushdown(id, l, r);
  modify(id * 2, l, mid, x, y, z), modify(id * 2 + 1, mid + 1, r, x, y, z);
  pushup(id);
}

void modify_ (int id, int l, int r, int x, ull y) { // 单点修改
  if (l == r) {
    all[id] = y, tr[id].first = 0; // 记得先清空，后重算
    for (int i = 62; i >= 0; i--)
      tr[id].first += (!(y >> i & 1)) * (1ll << i);
    return ;
  }
  int mid = (l + r) >> 1;
  pushdown(id, l, r);
  if (mid >= x) modify_(id * 2, l, mid, x, y);
  else modify_(id * 2 + 1, mid + 1, r, x, y);
  pushup(id);
}

puu Query (int id, int l, int r, int x, int y) { // 区间查找最高位
  if (l >= x && r <= y) return tr[id];
  else if (l > y || r < x) return {0, 0};
  int mid = (l + r) >> 1;
  pushdown(id, l, r);
  return Merge(Query(id * 2, l, mid, x, y), Query(id * 2 + 1, mid + 1, r, x, y));
}

ull Get (int id, int l, int r, int x, int y, ull z) { // 线段树上二分
  if (l > y || r < x) return -1;
  int mid = (l + r) >> 1;
  pushdown(id, l, r);
  if (l >= x && r <= y) {
    if (!(tr[id].first & z)) return all[id]; // 一个不存在 z 的区间，不会删除任何数，直接调用
    else if (l == r) return -1; // 找到 z 的位置，删除
    else if (tr[id * 2].first & z) return (all[id * 2 + 1] & Get(id * 2, l, mid, x, y, z)); // 二分
    else return (all[id * 2] & Get(id * 2 + 1, mid + 1, r, x, y, z));
  } else return (Get(id * 2, l, mid, x, y, z) & Get(id * 2 + 1, mid + 1, r, x, y, z)); // 递归寻找区间
}

signed main () {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> q;
  for (int i = 1; i <= n; i++)
    cin >> a[i];
  build(1, 1, n);
  for (int i = 1, op, x; i <= q; i++) {
    ll y, z;
    cin >> op >> x >> y;
    if (op == 1) {
      cin >> z;
      modify(1, 1, n, x, y, z);
    } else if (op == 2) {
      modify_(1, 1, n, x, y);
    } else {
      ans = Query(1, 1, n, x, y), t = 0;
      for (int i = 62; i >= 0 && !t; i--)
        if (ans.first >> i & 1)
          t = (1ll << i); // 找到最高位
      cout << Get(1, 1, n, x, y, t) << '\n';
    }
  }
  return 0;
}
```
