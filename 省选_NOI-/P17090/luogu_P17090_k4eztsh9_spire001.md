## P17090 掐头去尾 题解

### 题目思路

首先题目中对序列的操作，并没有什么特殊含义，我开始以为是最长下降子序列，再一想发现并不是。

所以放弃转化题目，直接考虑题目中的操作如何影响序列长度。

如果 $a_i$ 是作为 $f$ 被删除掉的，那么显然 $a_i$ 是 $a_l, a_{l+1}, a_{l+2}, \dots, a_{i}$ 的严格最大值并且右边有数字比它大，这个好处理。

记录 $l_i$ 为 $a_i$ 左边第一个满足 $a_{x}\ge a_i$ 的 $x$，$r_i$ 为 $a_i$ 右边第一个满足 $a_x > a_i$ 的 $x$，那么只需要比较 $l_i$ 与询问的 $l$ 并且比较 $r_i$ 与询问的 $r$ 就可以判断是否会被作为 $f$ 删掉。这可以用树状数组轻松维护。

比较复杂的是作为 $b$ 被删掉的情况，首先，假设 $a_j$ 删掉了作为 $b$ 的 $a_i$，那么需要满足 $a_{j+1},a_{j+2},a_{j+3},\dots,a_{i-1}$ 是从 $l$ 起前缀严格最大值，并且需要 $a_i,a_j$ 不是前缀严格最大值，并且 $a_j>a_i$。

这些都可以用 $r_i,l_i$ 与 $l,r$ 的比较来刻画。将询问离线下来，按照 $l$ 从大到小排序。由于一个数最多只能删掉一个数，所以可能的 $a_j$ 是 $\mathcal O(n)$ 的，每次加入可能的 $a_i$，删掉不可能的 $a_i$。这里不可能指的是 $a_j$ 删掉了介于 $i,j$ 之间的其他数字，相当于被截断了。找到 $j$ 以后，所有 $r\ge j$ 的 $(l, r)$ 就会收到 $1$ 的贡献，然后也可以用树状数组维护。

视 $n,q$ 同阶，总复杂度 $\mathcal{O}(n\log_2 n)$。

### 代码

```cpp
#include <algorithm>
#include <cassert>
#include <cstring>
#include <iostream>
#include <numeric>
#include <vector>
#include <stack>
#include <set>
#include <map>
#define lowbit(x) (x & (-x))
#ifdef debug_mode
#include "EXTRA/debug"
#else
#define debug(...)
#define debug_numbers(...)
#endif
#define re_pr(val) return cout << #val"\n", void()

using namespace std;

typedef long long LL;
constexpr int mod = 998244353;
template <typename Tp1, typename Tp2> inline void cmax(Tp1 &A, const Tp2 &B)
{
  if (A < B)
    A = B;
  return;
}
template <typename Tp1, typename Tp2> inline void cmin(Tp1 &A, const Tp2 &B)
{
  if (A > B)
    A = B;
  return;
}
template <typename Tp1, typename Tp2, int mod = ::mod>
inline void ad(Tp1 &A, const Tp2 &B)
{
  A = (A + B) % mod;
  return;
}
template <typename Tp1, typename Tp2, int mod = ::mod>
inline void sb(Tp1 &A, const Tp2 &B)
{
  A = (A + mod - B) % mod;
  return;
}

constexpr int N = 500010;

int n, T, a[N];
const int &k = n;
int limr[N], liml1[N], ans[N];
vector<int> g[N];
set<int> st;
vector<pair<int, int>> pa;
struct q_t {
  int l, r, id;
} q[N];
template<typename T = int> struct BIT { // 树状数组 
  T c[N];
  inline void add(int pos, T x) { for (int i = pos; i <= k; i += lowbit(i)) c[i] += x; }
  inline T ask(int pos) { T res = 0; for (int i = pos; i; i &= i - 1) res += c[i]; return res; }
};
BIT<int> bit;

struct tp {
  int lli, lri, id;
} z[N];

map<pair<int, int>, int> mp;

int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cout.tie(nullptr);

  cin >> n >> T;

  for (int i = 1; i <= n; i++) cin >> a[i];

  stack<int> s;

  for (int i = 1; i <= n; i++) // 单调栈求 li, ri
  {
    while (s.size() && a[i] > a[s.top()])
      limr[s.top()] = i, s.pop();
    s.push(i);
  }

  while (s.size())
    limr[s.top()] = n + 1, s.pop();

  while (s.size()) s.pop();
  for (int i = n; i >= 1; i--)
  {
    while (s.size() && a[i] >= a[s.top()])
      liml1[s.top()] = i, s.pop();
    s.push(i);
  }

  for (int i = 1; i <= n; i++)
    if (liml1[i])
      g[liml1[i]].push_back(i);

  // while (T--) // 这是暴力 
  // {
  //   int l, r;
  //   cin >> l >> r;
  //   int res = r - l + 1, b = 2e9;
  //   for (int i = l; i < r; i++)
  //   {
  //     if (liml1[i] < l && limr[i] <= r) res--; // 作为 f 被删掉
  //     if (liml1[i] >= l) b = a[i];
  //     if (liml1[i + 1] >= l && a[i + 1] > b) res--;
  //   }
  //   cout << res << '\n';
  // }

  for (int i = 1; i <= T; i++)
  {
    cin >> q[i].l >> q[i].r;
    q[i].id = i;
    ans[i] = q[i].r - q[i].l + 1; // 初始是 r - l + 1
  }

  sort(q + 1, q + T + 1, [](const q_t A, const q_t B) {
    return A.l > B.l;
  });

  int cur = n;
  for (int i = 1; i <= T; i++) 
  {
    while (cur >= q[i].l)
    {
      for (int th : g[cur])
      {
        auto it = st.insert(th).first;
        auto it1 = next(it);
        if (it != st.begin()) 
        {
          if (a[th] > a[*prev(it)])
            bit.add(th, 1);
        } 
        if (it1 != st.end())
        {
          if (a[*it1] > a[th])
            bit.add(*it1, 1);
          if (it != st.begin() && a[*it1] > a[*prev(it)])
            bit.add(*it1, -1); // 删掉被截断的
        }
      }
      cur--;
    }
    ans[q[i].id] -= bit.ask(q[i].r);
  }

  int cur1 = 1, cur2 = 0;

  memset(bit.c, 0, sizeof bit.c);
  for (int i = 1; i <= n; i++) 
    z[i].lli = liml1[i], z[i].lri = limr[i], z[i].id = i;

  sort(z + 1, z + n + 1, [](const tp A, const tp B) {
    return A.lri < B.lri;
  });
  sort(q + 1, q + T + 1, [](const q_t A, const q_t B) {
    return A.r < B.r;
  });

  cur1 = 1, cur2 = 1;
  
  while (cur1 <= T) // 作为 f 被删除的
  {
    while (cur2 <= n && z[cur2].lri <= q[cur1].r) 
      bit.add(z[cur2].lli + 1, 1), bit.add(z[cur2].id + 1, -1), cur2++;
    int tmp = bit.ask(q[cur1].l);
    ans[q[cur1].id] -= tmp;
    cur1++;
  }

  for (int i = 1; i <= T; i++)
    cout << ans[i] << '\n';

  return 0;
}
```
