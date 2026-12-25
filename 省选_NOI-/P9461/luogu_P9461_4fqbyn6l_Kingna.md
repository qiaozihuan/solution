容易注意到一个区间的最小众数只能是 $1$ 或者左端点。

然后你只需要算出答案为 $l$ 的和，答案为 $l$ 只能长成这样的形态，假设区间长度为 $x$：区间所有数大于等于 $l$，第一个数取 $l$ 到 $a_1$，中间的数自然全部取完，最后一个数取 $1$ 到 $[l,a_x]$。

意味着我们在 $a$ 中找到极长的大于等于 $l$ 的连续段 $[x,y]$，那么这一段的贡献即为：$\sum \limits _{i=x}^y \sum \limits _{j=i}^y (a_j-l+1)\times l$。

那么我们现在将 $l$ 从大到小枚举，用并查集不断合并连续段即可。

::::info[代码]
```
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 2e6 + 6, mod = 998244353, INF = 2e9;

int n, a[N], res, cnt, ss, tt, sum, p[N], L[N], R[N], ff[N];
int SS;
int pre[N], suf[N];
vector<int> pos[N];

int find(int x) {
  if (p[x] != x) p[x] = find(p[x]);
  return p[x];
}

int calc(int l, int r, int j) {
  int tmp = 0;
  tmp = (pre[r] - pre[l - 1]) - (suf[r] - suf[l - 1]) * (l - 1);
  tmp += (r - l + 1) * (r - l + 2) / 2;
  return tmp;
}

int calc2(int l, int r, int j) {
  int tmp = 0;
  tmp = (pre[r] - pre[l - 1]) - (suf[r] - suf[l - 1]) * (l - 1);
  tmp += (r - l + 1) * (r - l + 2) / 2;
  return tmp;
}

int calc3(int l, int r) {
  return (r - l + 1) * (r - l + 2) / 2;
}

signed main() {
  cin >> n;
  _for(i, 1, n) cin >> a[i], sum += a[i], sum %= mod;
  _for(i, 1, n) pre[i] = pre[i - 1] + a[i] * i, pre[i] %= mod, suf[i] = suf[i - 1] + a[i], suf[i] %= mod;
  _for(i, 1, n) pos[a[i]].push_back(i);
  _for(i, 1, n) p[i] = i, L[i] = INF, R[i] = -INF, ff[i] = -1;
  vector<int> V;
  _pfor(i, N - 5, 2) {
    for (auto v : pos[i]) {
      L[v] = v, R[v] = v;
      int t = find(v - 1), t2 = find(v);
      ss += calc(v, v, i); tt += calc2(v, v, i); SS += calc3(v, v);
      ff[t2] = i; 
      if (L[t] != INF && v >= 2) {
        ss -= calc(L[t2], R[t2], ff[t2]); ss -= calc(L[t], R[t], ff[t]); SS -= calc3(L[t], R[t]);
        tt -= calc2(L[t2], R[t2], ff[t2]); tt -= calc2(L[t], R[t], ff[t]); SS -= calc3(L[t2], R[t2]);
        L[t2] = min(L[t2], L[t]);
        R[t2] = max(R[t2], R[t]);
        ss += calc(L[t2], R[t2], i); tt += calc2(L[t2], R[t2], i); SS += calc3(L[t2], R[t2]);
        ff[t2] = i;
        p[t] = t2;
      }
      t = find(v + 1), t2 = find(v);
      if (R[t] != -INF && v + 1 <= n) {
        ss -= calc(L[t2], R[t2], ff[t2]); ss -= calc(L[t], R[t], ff[t]); SS -= calc3(L[t], R[t]);
        tt -= calc2(L[t2], R[t2], ff[t2]); tt -= calc2(L[t], R[t], ff[t]);SS -= calc3(L[t2], R[t2]);
        L[t2] = min(L[t2], L[t]);
        R[t2] = max(R[t2], R[t]);
        ss += calc(L[t2], R[t2], i); tt += calc2(L[t2], R[t2], i); SS += calc3(L[t2], R[t2]);
        ff[t2] = i; 
        p[t] = t2;
      }
      ss %= mod; tt %= mod; SS %= mod;
    }
    ss %= mod; tt %= mod; SS %= mod;
    res += ss * i % mod - i * i % mod * SS % mod; cnt += (tt - i * SS % mod + mod) % mod;
    res = (res % mod + mod) % mod; cnt %= mod;
  } 
  int tt = (sum * (sum + 1) / 2) % mod; 
  res += (tt - cnt);
  cout << (res % mod + mod) % mod << endl;
}
::::
