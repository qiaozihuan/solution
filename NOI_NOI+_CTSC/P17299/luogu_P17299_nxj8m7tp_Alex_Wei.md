### [P17299 [ICPC 2026 Xi'an I] Split Sticks](https://www.luogu.com.cn/problem/P17299)

因为题目要求所有木棍长度相等，这个限制很强。解题一般从最强的限制入手，枚举最终相等的长度 $d$。

注意到操作不会改变整体的相对顺序，所以最终的第 $i$ 根木棍一定由到（所有木棍）最左边距离为 $[(i - 1)d, id]$ 的部分构成。这样就能知道最终的第 $i$ 根木棍由原来的哪些木棍的哪些部分拼起来。

如何判定合法呢？切开的两部分必须分别向左和向右拼。最终的第 $i$ 根木棍由一根木棍和左侧或右侧切出来的木棍拼接得到（或者恰好对应原来的一根木棍）。不断展开被拼的木棍，最开始被拼的木棍没有被切开。即该木棍在左右两侧不断和切出来的木棍拼接，形成了第 $i$ 根木棍。

因此，最终的第 $i$ 根木棍必须包含一根完整的原来的木棍。反之，所有木棍都满足条件，则容易根据上述过程构造方案。

当然，一个特例是最两侧的木棍可能由原来的第一个或最后一个木棍切出来，需要特判一下。

枚举所有因数会被卡常。首先注意到段数 $c$ 不超过 $n$，且至少需要 $n - c$ 次操作。可以从大到小枚举 $c$，跳过不是总和因数的 $c$，且当 $n - c$ 已经不小于目前答案时退出。加上这些剪枝后可以通过。

时间复杂度 $\mathcal{O}(nd(nV))$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr int N = 1e6 + 5;
int n, a[N];
ll s[N];
void solve() {
  cin >> n;
  int mx = 0, ans = N;
  for(int i = 1; i <= n; i++) {
    cin >> a[i];
    mx = max(mx, a[i]);
    s[i] = s[i - 1] + a[i];
  }
  if(n == 1) return cout << "0\n", void();
  auto check = [&](ll x) {
    if(x < mx / 2) return;
    int cnt = 0, pre = 1, _cut = 0, pos = 0;
    for(ll sum = x; sum <= s[n]; sum += x) {
      while(s[pos] < sum) pos++;
      int cut = s[pos] == sum;
      cnt += pos - pre;
      if(sum == x) {
        if(pos == 1 && !cut) cnt++;
      }
      else if(sum == s[n]) {
        if(pre == n && !_cut) cnt++;
      }
      else {
        if(pre == pos && (!_cut || !cut)) return;
        if(pre + 1 == pos && !_cut && !cut) return;
      }
      if(!cut) cnt--;
      pre = pos + cut, _cut = cut;
    }
    ans = min(ans, cnt);
  };
  for(int i = n; i; i--) {
    if(ans <= n - i) break;
    if(s[n] % i == 0) check(s[n] / i);
  }
  cout << ans << endl;
}
int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  int T;
  cin >> T;
  while(T--) solve();
  return 0;
}
```
