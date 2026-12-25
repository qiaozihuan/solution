## Pre-story

哎呀我为什么想到分段之后就不会了。

代码只有 1.6KB，写起来不难。

缝合了两个小数据结构。

## Solution

首先看到区间 $\gcd$，我们便可以轻松的想到一个超级经典的引理：

> 前缀/后缀 GCD 最多只有 $\log_2 V$ 个（其中 $V$ 是值域）。

那么考虑固定左端点 $L \in [1, n]$，计算每一个左端点的答案（经典 trick 不用解释了），最后加起来即可。

现在固定了左端点，我们根据上面的引理，按照 $\gcd(a_L, a_{L + 1}, \cdots, a_i)$ 的值分段。

讲一下分段怎么实现：倒序遍历左端点 $L = n, n - 1, \cdots, 1$。对于一个左端点 $L$，遍历左端点是 $L + 1$ 的 GCD 分段。将这个分段的 GCD 的值与 $a_L$ 再做一次 GCD 得到新的 GCD。如果遇到 GCD 相同的段就合并，不相同就新开一个段。

把 GCD 的部分处理好了，那么怎么处理 $\max$ 的贡献？

维护 $\text{sum}_i$ 表示：

$$\sum_{j = i}^n \max(a_i, a_{i + 1}, \cdots, a_j)$$

那么怎么快速维护？看到区间 $\max$ 就要想到：单调栈。

考虑倒着扫一遍下标，维护 $\text{nxt}_i$ 表示 $a_i$ 右边第一个比 $a_i$ 大的数的下标。

那么显然，区间 $[i, \text{nxt}_i)$ 内 $a_i$ 占据着最大值，有：

$$\text{sum}_i = (\text{nxt}_i - i) \times a_i + \text{sum}_{\text{nxt}_i}$$

接下来考虑计算 $C(l, r)$ 表示区间 $[l, r]$ 内最大值的贡献。

但此时的右端点是 $r$ 而不是 $n$，怎么办？

考虑找到区间 $[l, r]$ 的最大值的位置 $x$，那么显然，在区间 $[x, r]$ 内都是 $x$ 来贡献最大值，剩下的区间 $[l, x)$，最大值和正好是 $\text{sum}_l - \text{sum}_x$（读者自证），得到：

$$C(l, r) = (r - x + 1) \times a_x + (\text{sum}_l - \text{sum}_x)$$ 

解法就出来了。

最后，遍历一遍左端点 $i \in [1, n]$，再遍历每一个 GCD 分段，把段内 GCD 的贡献和段内的最大值的贡献的乘积全部相加即可。

细节看代码。

## Code

展示 1.6KB 代码量。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 1e6 + 10;
const ll kMod = 1e9 + 7;

ll n, a[kMaxN], st[kMaxN][20], nxt[kMaxN], sum[kMaxN], lg[kMaxN], ans;
stack<ll> stk;

struct Node {
  ll val, l, len;
};
vector<Node> v, nv, p[kMaxN];

ll Query(ll l, ll r) {
  ll k = lg[r - l + 1], x = st[l][k], y = st[r - (1 << k) + 1][k];
  return (a[x] >= a[y]? x : y);
}

ll Calc(ll l, ll r) {
  if (l > r) {
    return 0;
  }
  ll pos = Query(l, r);
  return ((r - pos + 1) * a[pos] % kMod + (sum[l] - sum[pos] + kMod) % kMod) % kMod;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; ++ i) {
    cin >> a[i], st[i][0] = i;
    if (i != 1) {
      lg[i] = lg[i >> 1] + 1;
    }
  }
  for (int j = 1; j <= 18; ++ j) {
    for (int i = 1, x, y; i + (1 << j) - 1 <= n; ++ i) {
      x = st[i][j - 1], y = st[i + (1 << (j - 1))][j - 1];
      st[i][j] = (a[x] >= a[y]? x : y);
    }
  }
  for (int i = n; i; -- i) {
    for (; !stk.empty() && a[i] > a[stk.top()]; stk.pop());
    nxt[i] = (!stk.empty()? stk.top() : n + 1);
    sum[i] = ((nxt[i] - i) * a[i] % kMod + sum[nxt[i]]) % kMod;
    stk.push(i);
  }
  for (ll i = n, gcd; i; -- i) {
    nv.clear(), nv.push_back({a[i], i, 1});
    for (auto x : v) {
      gcd = __gcd(a[i], x.val);
      if (nv.back().val == gcd){
        nv.back().len += x.len;
      } else {
        nv.push_back({gcd, x.l, x.len});
      }
    }
    v.swap(nv), p[i] = v;
  }
  for (int i = 1; i <= n; ++ i) {
    for (auto x : p[i]) {
      ans = (ans + (Calc(i, x.l + x.len - 1) - Calc(i, x.l - 1) + kMod) % kMod * x.val % kMod) % kMod;
    }
  }
  cout << ans << '\n';
  return 0;
}
```
