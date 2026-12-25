在正确的树状数组（为与题目中给出的树状数组区分，操作名中将加上 $'$ 号）中，$\operatorname{Add}'(i)$ 操作能够贡献到 $\operatorname{Find}'(j)$ 操作当且仅当 $i\le j$，所以 $\operatorname{Find}'(j)$ 计算的是前缀和。记 $S_i$ 为 $A_i$ 的前缀和，则有 $\operatorname{Query}'(l,r)=(S_r-S_{l-1})\bmod 2$。

而在本题中这个贡献顺序反了过来，所以 $\operatorname{Find}(j)$ 计算的东西变成了后缀和。有 $\operatorname{Query}(l,r)=(S_{r-1}-S_{l-2})\bmod 2$。要使 $\operatorname{Query}$ 操作正确，就得有 $S_{r-1}-S_{l-2}\equiv S_r-S_{l-1}\pmod 2$，即 $A_r=A_{l-1}$。

因为 $A_i=p$ 和 $A_j=q$ 这两个事件不一定独立，所以我们不能分别计算 $A_{i}/A_j$ 等于 $0/1$ 的概率并简单的结合，而只能直接维护 $A_i=A_j$ 的概率。

记变量 $X_{i,j}=[A_i=A_j]$，$P_{i,j}=P(X_{i,j}=1)$。

考虑一次操作 $[l,r]$ 对 $X_{i,j},P_{i,j}$ 的影响（不妨令 $i\le j$）：

- $l\le i\le j\le r$：此时 $i,j$ 各有 $\dfrac{1}{r-l+1}$ 的概率被取反，总共有 $\dfrac{2}{r-l+1}$ 的概率使 $X_{i,j}$ 被取反；
- $i<l\le j\le r$ 或 $l\le i\le r<j$：此时 $i$ 或 $j$ 有 $\dfrac{1}{r-l+1}$ 的概率被取反，总共有 $\dfrac{1}{r-l+1}$ 的概率使 $X_{i,j}$ 被取反；
- $i<l\le r<j$ 或 $i\le j<l\le r$ 或 $l\le r<i\le j$：此时 $i,j$ 不被影响。

以上三种情况所涉及到的操作均可以转化成二维平面上的 $\mathcal{O}(1)$ 次矩阵操作。

假设一次操作有 $p$ 的概率使 $X_{i,j}$ 被取反，则有 $P_{i,j}\gets (1-p)P_{i,j}+p(1-P_{i,j})$，不妨记做 $P_{i,j}\gets P_{i,j}\otimes p$。容易验证 $\otimes$ 有交换律，因此我们可以平凡的使用标记永久化的树套树进行维护。

特别的，如果 $l=1$，则 $\operatorname{Query}'(l,r)=S_r$，$\operatorname{Query}(l,r)=(S_n-S_{r-1})\bmod 2$，判定条件变为 $A_r\equiv S_n\pmod 2$，额外维护 $F_i=[A_i=S_n],G_i=P(F_i=1)$ 即可。考虑一次操作对其的影响：

- $l\le i\le r$：此时 $S_n$ 必然被取反，$A_i$ 有 $\dfrac{1}{r-l+1}$ 的概率被取反，$F_i$ 有 $\dfrac{r-l}{r-l+1}$ 的概率被取反；
- $i<l$ 或 $r<i$：此时 $S_n$ 必然被取反，$A_i$ 必然不被取反，因此 $F_i$ 必然被取反。

若一次操作有 $p$ 的概率使 $F_i$ 被取反，则有 $G_i\gets G_i\otimes p$。同样可以使用标记永久化的树套树进行维护。

```cpp
#include <iostream>
#include <vector>

using namespace std;
using LL = long long;

const int kN = 1e5 + 2;
const int kM = 998244353;

struct Ie {
  int v, l, r;
};
vector<Ie> ie;
int n, q, oe[kN * 4];

LL P(LL b, int e) {
  LL s = 1;
  for (; e; e >>= 1, b = b * b % kM) {
    (e & 1) && (s = s * b % kM);
  }
  return s;
}
int O(int x, int y) { return (x * (1LL - y + kM) + y * (1LL - x + kM)) % kM; }
int N() {
  ie.push_back(Ie());
  return ie.size() - 1;
}
void Ia(int &x, int l, int r, int tl, int tr, int v) {
  if (!x) {
    x = N();
  }
  if (l == tl && r == tr) {
    ie[x].v = O(ie[x].v, v);
    return;
  }
  int m = l + r >> 1;
  if (tl <= m) {
    Ia(ie[x].l, l, m, tl, min(m, tr), v);
  }
  if (m < tr) {
    Ia(ie[x].r, m + 1, r, max(m + 1, tl), tr, v);
  }
}
void Oa(int x, int l, int r, int tl, int tr, int il, int ir, int v) {
  if (l == tl && r == tr) {
    Ia(oe[x], 1, n, il, ir, v);
    return;
  }
  int m = l + r >> 1;
  if (tl <= m) {
    Oa(x * 2, l, m, tl, min(m, tr), il, ir, v);
  }
  if (m < tr) {
    Oa(x * 2 + 1, m + 1, r, max(m + 1, tl), tr, il, ir, v);
  }
}
int Iq(int x, int l, int r, int t) {
  if (!x) {
    return 0;
  }
  if (l == r) {
    return ie[x].v;
  }
  int m = l + r >> 1;
  return O(ie[x].v, t <= m ? Iq(ie[x].l, l, m, t) : Iq(ie[x].r, m + 1, r, t));
}
int Oq(int x, int l, int r, int p, int q) {
  if (l == r) {
    return Iq(oe[x], 1, n, q);
  }
  int m = l + r >> 1;
  return O(Iq(oe[x], 1, n, q), p <= m ? Oq(x * 2, l, m, p, q) : Oq(x * 2 + 1, m + 1, r, p, q));
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  ie.reserve(kN * 400);
  ie.push_back(Ie());
  cin >> n >> q;
  for (int o, l, r; q--; ) {
    cin >> o >> l >> r;
    if (o == 1) {
      LL i = P(r - l + 1, kM - 2);
      Oa(1, 0, n, l, r, l, r, 2 * i % kM);
      if (l > 1) {
        Oa(1, 0, n, 1, l - 1, l, r, i);
      }
      if (r < n) {
        Oa(1, 0, n, l, r, r + 1, n, i);
      }
      Oa(1, 0, n, 0, 0, l, r, (r - l) * i % kM);
      if (l > 1) {
        Oa(1, 0, n, 0, 0, 1, l - 1, 1);
      }
      if (r < n) {
        Oa(1, 0, n, 0, 0, r + 1, n, 1);
      }
    } else {
      cout << O(1, Oq(1, 0, n, l - 1, r)) << '\n';
    }
  }
  return 0;
}
```
