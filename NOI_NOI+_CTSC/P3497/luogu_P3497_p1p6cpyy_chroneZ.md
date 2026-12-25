很显然的一件事情是，两个栈在任意时刻都需要从底到顶单调递减。简单推广一下，如果一个顺序对的第一个元素在第二个元素准备入栈前未弹出，那么这两个元素不能进入同一个栈。第一个元素能出栈的必要条件是所有小于它的元素都已出栈，因此，对于一对 $i < j, a_i < a_j$，如果存在 $k$ 使得 $j < k \land a_k < a_i$，那么 $i, j$ 一定不会进入同一个栈。

因此对这样的 $i, j$ 连一条边，则可行的一个必要条件为，最后形成的图是二分图。

关于充分性，考虑构造证明。

> 首先根据二分图对所有的点进行染色，每个点的颜色决定其对应的元素应该进入哪个栈。
>
> 如果一个元素进栈时栈顶元素大于它，那么直接进栈。否则，不断弹出栈顶直至栈空或栈顶元素小于它。
>
> 在弹出一个元素之前，如果另一个栈的栈顶更小，那么先弹出另一个栈的栈顶。
>
> 最终如果有元素仍未弹出，按照递增的顺序弹出即可。接下来我们要证明这种方案下弹出的排列是递增的。
>
> 由于任意时刻栈都应从底向顶递减，因此只需证明弹出一个元素时所有小于它的元素都已入栈。
>
> 由于两个元素能入同一个栈且满足 $i < j, a_i < a_j$，因此未入栈元素一定都大于 $a_i$。如果有其它栈顶的元素因为 $a_i$ 出栈被弹出，显然未入栈元素也都大于它们。$\square$

因此，若最终形成的图是二分图，则这个序列可被双栈排序。

判定二分图可以用染色实现，对于字典序最小的入栈序列，只需在二分图染色时将每个连通块的最小下标染成 $1$ 即可。

但是直接做的话边数是 $\Theta(n ^ 2)$ 的，考虑优化。

考虑记 $S_i = \min \limits_{j > i} a_j, f_i = \max \limits_{S_j < a_i} (j)$，那么对于每个 $i$，能与之连边的 $j$ 在区间 $[i + 1, f_i]$ 中。也就是说，$(i, j)$ 连边当且仅当 $j \in [i + 1, f_i], a_i < a_j$。（直接做貌似有主席树建图的做法，但不是我的做法。）

考虑如果最终的图是二分图，那么它的染色方案是固定的。因此我们可以只取该图的一个生成森林，染完色后判定是否合法。

判定是否合法是容易的，可以按 $a_i$ 从小到大考虑，支持查询区间颜色是否相同，单点去掉一个颜色。

求生成森林反而有点麻烦。暴力是简单的，遍历区间，若 $a_i < a_j$ 且 $i$ 与 $j$ 非同一连通块则连边。考虑 $a_i < a_j$ 这个限制，可以通过从小到大考虑 $a_i$，并在处理完一个数后去掉这个数，那么就可以忽略 $a_i < a_j$ 的限制。这可以简单地用链表 / 并查集实现，作者用了并查集，称此为并查集一。

观察到这样做之后每个区间都会位于同一个连通块，因此我们再用一个并查集维护每个连续段的最右端点即可，称此为并查集二。细节大概就是从 $i + 1$ 开始，每次先跳到并查集一的最右端点，判断是否加边，然后跳到并查集二的最右端点，合并该点与下一个位置，具体可见代码。

总时间复杂度 $\Theta(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;

constexpr int N = 1e5 + 10;
int n, a[N], s[N], f[N];

struct DSU {
  int f[N];
  inline void init(int n) {
    for(int i = 1; i <= n; i++) {
      f[i] = i;
    }
  }
  inline int find(int x) {
    while(x != f[x]) {
      x = f[x] = f[f[x]]; 
    }
    return x;
  }
  inline void merge(int x, int y) {
    int fx = find(x), fy = find(y);
    if(fx == fy) {
      return;
    }
    f[fy] = fx;
  }
  inline bool same(int x, int y) {
    return find(x) == find(y);
  }
} d1, d2, d3;

vector<int> T[N];
int col[N]; 

inline void dfs(int u, int father) {
  for(auto v : T[u]) {
    if(v == father) {
      continue;
    }
    col[v] = col[u] ^ 1;
    dfs(v, u);
  }
}

struct Info {
  int C; bool S; bool Sp;
  inline friend Info operator + (Info x, Info y) {
    if(x.Sp && y.Sp) {
      return {-1, 1, 1};
    }
    if(x.Sp) {
      return y;
    }
    if(y.Sp) {
      return x;
    }
    if(x.C == y.C && x.S && y.S) {
      return {x.C, 1};
    } else {
      return {-1, 0};
    }
  }
};
struct SegmentTree {
  Info t[N << 2];
  inline void modify(int k, int l, int r, int x, int v) {
    if(l == r) {
      t[k] = {v, 1, 0};
      return;
    }
    int mid = l + r >> 1;
    if(x <= mid) {
      modify(k << 1, l, mid, x, v);
    } else {
      modify(k << 1 | 1, mid + 1, r, x, v);
    }
    t[k] = t[k << 1] + t[k << 1 | 1];
  }
  inline void block(int k, int l, int r, int x) {
    if(l == r) {
      t[k] = {-1, 1, 1};
      return;
    }
    int mid = l + r >> 1;
    if(x <= mid) {
      block(k << 1, l, mid, x);
    } else {
      block(k << 1 | 1, mid + 1, r, x);
    }
    t[k] = t[k << 1] + t[k << 1 | 1];
  }
  inline Info query(int k, int l, int r, int x, int y) {
    if(x <= l && r <= y) {
      return t[k];
    }
    int mid = l + r >> 1;
    if(y <= mid) {
      return query(k << 1, l, mid, x, y);
    } else if(mid < x) {
      return query(k << 1 | 1, mid + 1, r, x, y);
    } else {
      return query(k << 1, l, mid, x, y) + query(k << 1 | 1, mid + 1, r, x, y);
    }
  }
} tr;

int p[N];

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr), cout.tie(nullptr);
  
  cin >> n;
  for(int i = 1; i <= n; i++) {
    cin >> a[i];
  }
  s[n] = 1e9;
  for(int i = n - 1; i >= 1; i--) {
    s[i] = min(s[i + 1], a[i + 1]);
  }
  iota(p + 1, p + n + 1, 1);
  sort(p + 1, p + n + 1, [&](int x, int y) {
    return a[x] < a[y];
  });
  for(int i = 1; i <= n - 2; i++) {
    int it = lower_bound(s + 1, s + n + 1, a[i]) - s; 
    f[i] = it - 1;
  }
  d1.init(n), d2.init(n + 1), d3.init(n + 1);
  for(int i = 1; i <= n; i++) {
    int it = p[i];
    for(int j = d2.find(it + 1); j <= f[it]; j = d2.find(j)) {
      if(!d1.same(it, j)) {
        d1.merge(it, j);
        T[it].push_back(j), T[j].push_back(it);
        // cout << it << " " << j << "\n";
      }
      if(j == f[it]) {
        break;
      }
      j = d3.find(j);
      if(j >= f[it]) {
        continue;
      }
      d3.merge(j + 1, j);
    }
    d2.merge(it + 1, it);
  }
  for(int i = 1; i <= n; i++) {
    col[i] = -1;
  }
  for(int i = 1; i <= n; i++) {
    if(col[i] == -1) {
      col[i] = 0;
      dfs(i, -1);
    }
    tr.modify(1, 1, n, i, col[i]);
  }
  bool fl = 1;
  for(int i = 1; i <= n; i++) {
    int it = p[i];
    if(it + 1 <= f[it]) {
      Info t = tr.query(1, 1, n, it + 1, f[it]);
      fl &= t.Sp || (t.S && t.C == (col[it] ^ 1));
    }
    tr.block(1, 1, n, it);
  }
  if(!fl) {
    cout << "NIE\n";
    return 0;
  }
  cout << "TAK\n";
  for(int i = 1; i <= n; i++) {
    cout << col[i] + 1 << " \n"[i == n];
  }
}
```
