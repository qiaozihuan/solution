太困难了！

题意相当于给定 $n,k$，求长度为 $n$，$|\Sigma|=k$ 的字符串，其后缀数组满足 $rk_1=1$ 的方案数。

条件相当于在字符串 $s$ 的所有循环位移中，$s$ 是字典序严格最小的一个。由此可以得到：

* 合法串 $s$ 没有非平凡整周期。
* 对于没有非平凡整周期的任意串 $s$，其所有循环位移中恰有一个字符串满足条件。

所以计数没有非平凡整周期的串的个数，再除以 $n$ 即可。

设 $f_i$ 为最小整周期为 $i$ 的串的个数。考虑容斥，先钦定有长度为 $i$ 的整周期，再减去最小整周期为 $i$ 的因数的串个数，有：

$$
f_i=k^i-\sum_{j|i}f_j
$$

找到所有 $n$ 的因数暴力转移即可，复杂度 $\mathcal{O}(\max d(n)^2)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define db double
#define ull unsigned long long
#define pb push_back
#define mp make_pair
#define pii pair<int, int>
#define FR first
#define SE second
using namespace std;
inline int read() {
  int x = 0; bool op = false;
  char c = getchar();
  while(!isdigit(c))op |= (c == '-'), c = getchar();
  while(isdigit(c))x = (x << 1) + (x << 3) + (c ^ 48), c = getchar();
  return op ? -x : x;
}
const int P = 1e9 + 7;
void add(int &a, int b) {a += b; a >= P ? a -= P : 0;}
void sub(int &a, int b) {a -= b; a < 0 ? a += P : 0;}
int ksm(int x, int k) {
  int res = 1;
  for(int pw = x; k; (k & 1) ? res = 1ll * res * pw % P : 0, pw = 1ll * pw * pw % P, k >>= 1);
  return res;
}
const int N = 1e5 + 10;
int n, k;
int f[N];
int main() {
  n = read(); k = read();
  vector<int> d;
  for(int i = 1; i * i <= n; i++)if(n % i == 0) {
    d.pb(i); if(i * i < n)d.pb(n / i);
  }
  sort(d.begin(), d.end());
  for(int i = 0; i < d.size(); i++)f[i] = ksm(k, d[i]);
  for(int i = 0; i < d.size(); i++) {
    for(int j = 0; j < i; j++) {
      if(d[i] % d[j] == 0) {
        sub(f[i], f[j]);
      }
    }
  }
  printf("%lld\n", 1ll * f[d.size() - 1] * ksm(n, P - 2) % P);
  return 0;
}
```
