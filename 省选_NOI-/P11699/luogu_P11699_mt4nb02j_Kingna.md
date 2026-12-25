NOIP 前发一篇题解攒人品。

我们需要对每一段求出 $\sum \min(l_p,r_p)-h_p$，将其写成 $\sum l_p+r_p-\max(l_p,r_p)-h_p=\sum l_p+\sum r_p-\sum mx-\sum h_p$。

写成这样的原因是因为 $\max(l_p,r_p)$ 一定等于这一段的最大值，式子中的 $mx$ 是这一段的最大值。

故我们现在重点维护 $l_p,r_p$。我们维护一个从左到右递增的单调栈来维护 $l_p$，这个单调栈是所有前缀最大值（不同于常规单调栈）。合并两个单调栈 $x,y$ 的时候，我们不断弹出单调栈 $y$ 的最左边的数，直到最左边的数大于等于单调栈 $x$ 中的最大值。弹出的过程中不断更新 $l_p$。

维护 $r_p$ 同理，维护一个从右到左递增的单调栈即可。

更新单调栈 $y$ 的复杂度是 $O(n)$ 级别的，因为每个数最多被弹出一次。这里使用 `set` 维护，故复杂度是 $O(n\log n)$ 的。更新完 $y$ 单调栈后需要将两个单调栈合并，使用启发式合并即可。

总复杂度 $O(n\log ^2n)$。代码其实很难写。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 1e5 + 5; 

int n, a[N], p[N], sum[N], suml[N], sumr[N], L[N], R[N], mx[N];

int find(int x) {
  if (p[x] != x) p[x] = find(p[x]);
  return p[x];
}

struct tt {
  struct edge {
    int l, r, sum;
  }tree[N * 4];
  
  void push_up(int p) {
    tree[p].sum = tree[p << 1].sum + tree[p << 1 | 1].sum;
  }
  
  void build(int p, int l, int r) {
    tree[p].l = l, tree[p].r = r;
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
  } 
  
  void modify(int p, int x, int v) {
    if (tree[p].l == tree[p].r) {
      tree[p].sum += v;
      return; 
    }
    int mid = (tree[p].l + tree[p].r) >> 1;
    if (x <= mid) modify(p << 1, x, v);
    else modify(p << 1 | 1, x, v);
    push_up(p);
  }
  
  int query_kth(int p, int k) {
    if (tree[p].l == tree[p].r) return tree[p].l;
    if (tree[p << 1].sum >= k) return query_kth(p << 1, k);
    return query_kth(p << 1 | 1, k - tree[p << 1].sum); 
  }
}tr;

vector<set<PII>> vec, vec2;

signed main() {
  cin >> n;
  tr.build(1, 1, n); vec.resize(n + 1); vec2.resize(n + 1);
  _for(i, 1, n) {
    cin >> a[i];
    sum[i] = suml[i] = sumr[i] = mx[i] = a[i];
    p[i] = L[i] = R[i] = i; tr.modify(1, i, 1);
    vec[i].insert({i, a[i]}); vec2[i].insert({i, a[i]});
  }
  _for(cas, 1, n - 1) {
    int x; cin >> x;
    int t1 = tr.query_kth(1, x), t2 = tr.query_kth(1, x + 1);
    int b1 = find(t1), b2 = find(t2); 
    auto it = vec[b2].begin();
    if (((*it).second < mx[b1])) {
      int lst = L[b2], lt = (*it).second; 
      for (; it != vec[b2].end(); it++) {
        suml[b2] -= ((*it).first - lst) * lt;
        lst = (*it).first; lt = (*it).second;
        if (((*it)).second >= mx[b1]) break;
      } 
      if (it != vec[b2].end()) suml[b2] += ((*it).first - L[b2]) * mx[b1];
      else suml[b2] = (R[b2] - L[b2] + 1) * mx[b1];
      vec[b2].erase(vec[b2].begin(), it);
    }
    
    it = (--vec2[b1].end()); int lst = R[b1];
    if ((*it).second < mx[b2]) {
      int lt = (*it).second; 
      int f = 0; 
      for (; it != vec2[b1].begin(); it--) { 
        sumr[b1] -= (lst - (*it).first) * lt;
        lst = (*it).first; lt = (*it).second;
        if ((*it).second >= mx[b2]) {
          f = 1;
          break;
        }
      }
      if (f == 1) {
        sumr[b1] += (R[b1] - (*it).first) * mx[b2], vec2[b1].erase((++it), vec2[b1].end());
      }
      else {
        sumr[b1] -= (lst - (*it).first) * lt;
        if ((*it).second >= mx[b2]) sumr[b1] += (R[b1] - (*it).first) * mx[b2], vec2[b1].erase((++it), vec2[b1].end());
        else sumr[b1] = (R[b1] - L[b1] + 1) * mx[b2], vec2[b1].clear();
      }
    } 
    
    
    tr.modify(1, L[b2], -1); 
    p[b1] = b2; L[b2] = min(L[b2], L[b1]); R[b2] = max(R[b2], R[b1]); mx[b2] = max(mx[b2], mx[b1]);
    sum[b2] += sum[b1]; suml[b2] += suml[b1]; sumr[b2] += sumr[b1];
    if (vec[b1].size() > vec[b2].size()) swap(vec[b1], vec[b2]); for (auto v : vec[b1]) vec[b2].insert(v);
    if (vec2[b1].size() > vec2[b2].size()) swap(vec2[b1], vec2[b2]);for (auto v : vec2[b1]) vec2[b2].insert(v);
    vec[b1].clear(); vec2[b1].clear();
    cout << suml[b2] + sumr[b2] - sum[b2] - mx[b2] * (R[b2] - L[b2] + 1) << endl;
  }
}
/*
8
9 1 8 1 5 2 3 6
3
3
1
3
3
2
1
*/
```
