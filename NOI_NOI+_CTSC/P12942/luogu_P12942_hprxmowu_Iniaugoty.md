尝试将前 $n$ 大划分成两个集合 $A$ 和 $B$，对于 $x, y \in A$ 或 $x, y \in B$，我们知道 $x$ 与 $y$ 之间的大小关系；而对于 $x \in A$，$y \in B$，我们不知道 $x$ 与 $y$ 之间的大小关系。容易验证满足题意。

考虑增量构造。对于 $k \ge n$，在已经求出 $a _ 1 \dots a _ k$ 的前 $n$ 大并划分好的基础上，加入 $a _ {k + 1}$。

当 $k = n$ 时，将 $a _ 1 \dots a _ n$ 随便分成 $A$ 和 $B$ 就好了。

当 $k > n$ 时，设 $A$ 中的 $\min$ 为 $\alpha$，$B$ 中的 $\min$ 的 $\beta$。

不妨设 $\alpha < \beta$，那么分为两种情况：

- $a _ {k + 1} < \alpha$，这样 $a _ {k + 1}$ 显然不可能作为前 $n$ 大，因为至少有 $n$ 个数比它更大，那么不用管它。

- $a _ {k + 1} > \alpha$，这样 $\alpha$ 就不是前 $n$ 大了，我们把 $\alpha$ 从 $A$ 中删掉，并加入 $a _ {k + 1}$。

至于如何求出 $\alpha$ 和 $\beta$？我们在最初划分的时候就将 $A$ 和 $B$ 分别排序好，并时刻维持他们有序的状态。排序选择冒泡排序、选择排序这种即可，加入新元素时，只需要暴力地把所有比它小的数都往移动一位。这样最多有 $2 n ^ 2$ 左右的操作次数，距离上界 $4 n ^ 2$ 还差不少。

但这样依然存在一个问题。在最后，如果 $|A| = 1$，$\alpha < \beta$，这意味着我们已经知道了全部前 $n$ 大的大小关系（构造过程中我们维持了 $B$ 是有序的）。

看上去最初令 $|A| > 1$ 就好了。

但是当 $n = 3$ 时我们显然无法让 $|A|$ 和 $|B|$ 同时 $> 1$。

于是将维护 $n$ 大改成维护前 $n + 1$ 大就好了。最后再把 $\min (\alpha, \beta)$ 删掉。

实现中我取了 $|A| = n - 1$，$|B| = 2$。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for(int i = (a); i <= (b); ++i)
#define dF(i, a, b) for(int i = (a); i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef pair<int, LL> pii;
const int N = 105;

int n, a[N], p, q;
bool cmp(int x, int y) {
  cout << "? " << x << " " << y << endl;
  char c; cin >> c; return c == '<';
}
void mian() {
  cin >> n;
  F(i, 1, n - 1) a[i] = i;
  F(i, 1, n - 1) F(j, 1, n - 2)
    if (cmp(a[j + 1], a[j]))
      swap(a[j], a[j + 1]);
  p = n, q = n + 1;
  if (cmp(q, p)) swap(p, q);
  F(i, n + 2, n << 1) {
    if (cmp(a[1], p)) {
      if (cmp(i, a[1])) continue;
      a[1] = i;
      F(j, 1, n - 2)
        if (cmp(a[j + 1], a[j]))
          swap(a[j], a[j + 1]);
    }
    else if (cmp(q, i)) p = q, q = i;
    else if (cmp(p, i)) p = i;
  }
  cmp(a[1], p);
  cout << "!" << endl;
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int _; cin >> _; while (_--) mian();
  return 0;
}
```
