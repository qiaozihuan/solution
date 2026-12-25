同[优秀的拆分](https://www.luogu.com.cn/problem/P1117)的做法。

容易发现题目中的消噪序列本质上就是在做字符串匹配，只不过你需要把后半部分正负号交换一下。于是题意转化成了对于形如 $AA$ 的子串个数统计，这是经典问题，考虑优秀的拆分一题中的分块技巧。

具体的，我们枚举 $AA$ 的一半（也就是 $A$）的长度，记为 $len$，我们考虑统计长度为 $len$ 的合法字串个数。随后我们对数组以 $len$ 为块长分块，容易发现 $A$ 至多只会跨越两个相邻的块，我们考虑在块的端点处统计答案。

统计答案的时候需要计算两个相邻块的 LCS 与 LCP，这个我们直接把原数组和取反数组拼起来，正反跑两次后缀排序即可。现在我们已知某一块与其后一块的 LCS 与 LCP，分别记为 $ls$ 与 $lp$（二者均小于等于 $len$）。为避免算重，强制 $ls > 0$。而我们拼成一个子串 $A$ 需要 $ls + lp = len$，统计出满足这个式子的二元组 $(ls, lp)$ 的数量，这部分可以通过解不等式进而得到合法的 $ls$ 的范围或 $lp$ 的范围，把这段合法取值区间的长度累加进答案即可。

由于要对两只串串跑后缀排序，实现的时候建议封装成结构体。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std; 
using ll = long long;
const int N = 2e5, V = 4e5 + 2;
int n, a[N + 5], b[N + 5];
struct SA {
  int a[V * 2 + 5], n;
  int rk[V * 2 + 5], sa[V * 2 + 5], tmp[V * 4 + 5], cnt[V * 2 + 5], id[V * 2 + 5];
  int ht[V * 2 + 5], mn[20][V * 2 + 5];
  int lcp(int x, int y) {
    if (x < 1 || y < 1 || x > n || y > n) return 0;
    if (x == y) return n - x + 1;
    x = rk[x], y = rk[y];
    if (x > y) swap(x, y);
    ++x;
    int le = __lg(y - x + 1);
    return min(mn[le][x], mn[le][y - (1 << le) + 1]);
  }
  void init() {
    int m = n + 1, p = 0;
    for (int i = 1; i <= n; i++) cnt[rk[i] = a[i]]++;
    for (int i = 1; i <= m; i++) cnt[i] += cnt[i - 1];
    for (int i = n; i >= 1; i--) sa[cnt[rk[i]]--] = i;
    for (int w = 1, cur; ; w <<= 1, m = p) {
      cur = 0;
      for (int i = n - w + 1; i <= n; i++)
        id[++cur] = i;
      for (int i = 1; i <= n; i++)
        if (sa[i] > w) id[++cur] = sa[i] - w;
      memset(cnt, 0, sizeof(int) * (m + 1));
      for (int i = 1; i <= n; i++) cnt[rk[i]]++;
      for (int i = 1; i <= m; i++) cnt[i] += cnt[i - 1];
      for (int i = n; i >= 1; i--) sa[cnt[rk[id[i]]]--] = id[i];
      memcpy(tmp + 1, rk + 1, sizeof(int) * n);
      p = 0;
      for (int i = 1; i <= n; i++) {
        if (tmp[sa[i]] == tmp[sa[i - 1]] && tmp[sa[i] + w] == tmp[sa[i - 1] + w])
          rk[sa[i]] = p;
        else rk[sa[i]] = ++p;
      }
      if (p == n) break ;
    }
    for (int i = 1, k = 0; i <= n; i++) {
      if (rk[i] == 1) continue ;
      if (k) --k;
      while (a[i + k] == a[sa[rk[i] - 1] + k]) ++k;
      ht[rk[i]] = k;
    }
    for (int i = 1; i <= n; i++) mn[0][i] = ht[i];
    for (int j = 1; (1 << j) <= n; j++)
      for (int i = 1; i + (1 << j) - 1 <= n; i++)
        mn[j][i] = min(mn[j - 1][i], mn[j - 1][i + (1 << (j - 1))]);
  }
} A, B;
int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; i++) cin >> a[i], b[i] = -a[i];
  for (int i = 1; i <= n; i++) a[i] += n + 1, b[i] += n + 1;
  A.n = 0;
  for (int i = 1; i <= n; i++) A.a[++A.n] = a[i];
  A.a[++A.n] = n + n + 2;
  for (int i = 1; i <= n; i++) A.a[++A.n] = b[i];
  B.n = 0;
  for (int i = 1; i <= n; i++) B.a[++B.n] = a[n - i + 1];
  B.a[++B.n] = n + n + 2;
  for (int i = 1; i <= n; i++) B.a[++B.n] = b[n - i + 1];
  A.init(), B.init();
  ll ans = 0;
  for (int len = 1; (len << 1) <= n; len++) {
    for (int i = 1; i + len - 1 <= n; i += len) {
      int lcp = A.lcp(i, i + len + n + 1);
      int lcs = B.lcp(n - (i - 1) + 1, n + n + 1 - (i + len - 1) + 1);
      int lp, rp, ls, rs;
      lp = 0, rp = min(lcp, len); if (rp < lp) continue ;
      ls = 1, rs = min(lcs, len); if (rs < ls) continue ;
      ans += max(0, min(len - ls, rp) - max(len - rs, lp) + 1);
    }
  }
  cout << ans << '\n';
  return 0;
} // g++ qwq.cpp -o qwq -std=c++14 -O2 -static -Wall -Wextra
```
