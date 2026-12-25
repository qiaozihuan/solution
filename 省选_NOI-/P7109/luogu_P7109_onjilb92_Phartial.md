# P7109 滴水不漏 题解

考虑原题的一个弱化版：如果额外给定一个无限容量的桶该怎么做（即，允许清空一个桶）？

那么我们可以有这样的做法：对桶 $i$，我们使桶 $1\sim i-1$ 为空，然后使用二分的方式得出桶 $i$ 中的水量（每次校验桶 $i$ 的水量是否 $\ge m$，校验方式为将桶 $i$ 中的水倒进桶 $m$，然后询问桶 $m$ 有没有满，注意还需要倒回来），最后清空桶 $i$ 以处理之后的桶即可。总询问量 $\le 2n\log_2 n$。

考虑怎么在原题中清空一个桶。显然我们只能将桶 $i$ 的水倒进后面的桶，于是不妨维护一个指针 $j$ 表示最大的未满的桶 $j$，处理完 $i$ 后将水倒进 $j$。如果桶 $j$ 还没满，那这很好，我们可以继续处理桶 $i+1$。如果桶 $j$ 满了，这就说明桶 $i$ 中可能还有剩余的部分。

我们额外维护一个数组 $b_j$ 表示桶 $j$ 在用于清空其他桶时倒入了多少水，则如果桶 $j$ 没满，我们可以直接将桶 $i$ 的水量贡献到 $b_j$ 中；如果桶 $j$ 满了，我们再二分一次求出桶 $i$ 的剩余水量，将倒入桶 $j$ 的部分贡献到 $b_j$ 中，不难发现此时有 $a_j=j-b_j$，令 $j\gets j-1$ 继续处理桶 $i$ 中剩余的部分即可。

由于一次二分必定会求出某个桶（$i$ 或 $j$）的剩余水量，所以总询问量仍然为 $\mathcal{O}(n\log n)$ 量级。

```cpp
#include <iostream>

using namespace std;

const int kN = 1001;

int n, a[kN], b[kN];
bool v[kN];

int G(int i) {
  int v, l = 0, r = i;
  while (l < r) {
    int m = l + r + 1 >> 1;
    cout << "? " << i << ' ' << m << endl;
    cin >> v;
    if (v) {
      l = m;
    } else {
      r = m - 1;
    }
    cout << "? " << m << ' ' << i << endl;
    cin >> v;
  }
  return l;
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  cin >> n;
  for (int i = 1, j = n; i <= n; ++i) {
    if (!v[i]) {
      int x = G(i);
      a[i] = x - b[i], v[i] = 1;
      for (; x && !v[j];) {
        cout << "? " << i << ' ' << j << endl;
        int f;
        cin >> f;
        if (f) {
          int y = G(i);
          b[j] += x - y, x = y;
          a[j] = j - b[j], v[j] = 1;
          --j;
        } else {
          b[j] += x, x = 0;
        }
      }
    }
  }
  cout << "! ";
  for (int i = 1; i <= n; ++i) {
    cout << a[i] << ' ';
  }
  cout << endl;
  return 0;
}
```
