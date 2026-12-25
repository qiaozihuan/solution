首先，对于选择的任意一个点，可以将其右移到最近的其中一区间右端点上，使得覆盖它的区间集合不变，因此只需要选择右端点。

为了方便可以把左右端点都进行离散化，于是就有了 $2n$ 个点。注意到 $nK\le 5\times 10^5$，而选点时右侧增加新点的决策，对包含至少一个点的区间数的增量，只取决于之前的最后一个点和新加的那一个点。具体地，若上一个点是 $i$，新增的点是 $j$，答案的增量等于包含 $j$ 但不包含 $i$ 的区间数。

于是设计状态 $f_{i,k}$ 表示当前最后一个点是 $i$，已经选了 $k$ 个点的包含区间最大数量。显然不能枚举上一个点，需要优化转移。

思考对于每一个区间 $[l,r]$ 在什么 $(i,j)$ 下对答案贡献 $1$：当且仅当 $i\in [0,l-1],j\in [l,r]$。（为了方便设置零点的初始状态）

这是一个二维的限制，用扫描线维护即可。开 $K$ 颗区间 $\max$ 线段树维护每个 $k$ 的 $f_i$，对于任意一个区间 $[l,r]$ 在 $l$ 处为所有 $i\in[1,l-1]$ 的 DP 状态值 $+1$，在 $r+1$ 处减掉。$f_{i,k}$ 的转移直接查询 $k-1$ 层 $[0,i-1]$ 的最大值即可。

不会扫描线或不理解二维限制的，也有这种理解方式：从左往右扫，当即将加入的新点进入新的区间时，该区间会对所有从区间左侧外部转移过来的状态贡献 $1$；但当新点脱离该区间时，不论怎样都不会产生贡献，因此要减回去。

时间复杂度 $\mathcal O(nK\log n)$。

```cpp
#include <iostream>
#include <algorithm>
#include <vector>

using namespace std;

const int kMaxN = 2e4 + 5; 

int l[kMaxN], r[kMaxN], val[kMaxN], n, m, k, ans;
vector<int> v[kMaxN];

struct Seg {
  vector<int> tr, tag;
  
  Seg(int n): tr(4 * n + 1), tag(4 * n + 1) {
  } 
  
  void addTag(int p, int d) {
    tr[p] += d;
    tag[p] += d;
  }
  
  void pushDown(int p) {
    if (tag[p]) {
      addTag(2 * p, tag[p]);
      addTag(2 * p + 1, tag[p]);
      tag[p] = 0;
    }
  }
  
  void modify(int p, int l, int r, int s, int t, int d) {
    if (s <= l && r <= t) {
      return addTag(p, d);
    } 
    pushDown(p);
    int m = (l + r) / 2;
    if (s <= m) {
      modify(2 * p, l, m, s, t, d);
    }
    if (m < t) {
      modify(2 * p + 1, m + 1, r, s, t, d);
    }
    tr[p] = max(tr[2 * p], tr[2 * p + 1]);
  }
  
  int query(int p, int l, int r, int s, int t) {
    if (s <= l && r <= t) {
      return tr[p];
    }
    pushDown(p);
    int m = (l + r) / 2, res = 0;
    if (s <= m) {
      res = max(res, query(2 * p, l, m, s, t));
    }
    if (m < t) {
      res = max(res, query(2 * p + 1, m + 1, r, s, t)); 
    }
    return res;
  }
}; 

vector<Seg> tr;

int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> n >> k;
  for (int i = 1; i <= n; i++) {
    cin >> l[i] >> r[i];
    val[++m] = l[i];
    val[++m] = r[i];
  }
  sort(val + 1, val + m + 1);
  m = unique(val + 1, val + m + 1) - val - 1;
  tr.assign(k + 1, Seg(m + 1));
  for (int i = 1; i <= n; i++) {
    l[i] = lower_bound(val + 1, val + m + 1, l[i]) - val;
    r[i] = lower_bound(val + 1, val + m + 1, r[i]) - val;
    v[l[i]].push_back(l[i]);
    v[r[i] + 1].push_back(-l[i]);
  } 
  for (int i = 1; i <= m; i++) {
    for (int j : v[i]) {
      for (int p = 0; p < k; p++) {
        if (j > 0) {
          tr[p].modify(1, 0, m, 0, j - 1, 1);
        } else {
          tr[p].modify(1, 0, m, 0, -j - 1, -1);
        }
      }
    }
    for (int j = 1; j <= k; j++) {
      int val = tr[j - 1].query(1, 0, m, 0, i - 1);
      ans = max(ans, val);
      tr[j].modify(1, 0, m, i, i, val);
    }
  }
  cout << ans << '\n';
  return 0;
} 
```
