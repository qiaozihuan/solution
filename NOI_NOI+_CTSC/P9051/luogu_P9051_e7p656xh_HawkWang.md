所有题解都是直觉上直接开始二分，其实二分的思路应当是很顺其自然得出的。

考虑我们求最大子段和时要分别维护最大字段和以及最大后缀和，这两个值的值域都很大，不能放在 DP 的状态中，只能放在值上。

于是必须裁剪掉其中一个，于是使用二分，不再需要记录最大子段和，只需要保证最大后缀和合法即可。

开局先做贪心，如果 $a_i < b_i$ 的位置小于等于 $k$，先强制这些位置选 $A$，然后让 $k$ 减去这些位置个数，为了保证后续不会再把这些位置交换回来，直接让这些位置 $b_i=a_i,a_i=+\infty $。

如果这样的位置太多，就让 $a,b$ 序列交换一下，这样 $k$ 变成 $n-k$ 一定小于新的 $a_i<b_i$ 的位置个数，最后输出时颠倒一下即可。

$f_{i,j}$ 表示考虑前 $i$ 个位置，选了 $j$ 个位置交换，的最小的最大后缀和。

转移是 $f_{i,j} \gets f_{i-1,j}+b_i,f_{i,j} \gets f_{i-1,j-1}+a_i$。

注意到如果把 $f_{i,j}$ 当成关于 $j$ 的函数，那么转移实际上就是和一个一次函数做卷积下确界，归纳可得这函数是凸的。

于是做一个 slope trick 维护斜率即可解决本题。

要维护的函数有对 $0$ 取 $\max$ 和删去较大元素，这些都是容易维护的。

```cpp
const int N = 1e5 + 5, inf = 1e15;
int n, k, a[N], b[N], chose[N];
multiset <pii> st;
bool check(int t){
  st.clear();
  int base = 0, sum = 0;
  for (int i = 1; i <= n; i ++){
    base += b[i], sum += a[i] - b[i], st.insert({a[i] - b[i], i});
    while (base < 0){
      auto it = st.lower_bound({1, 0});
      if (it == st.end()){
        base = 0;
        break;
      }
      auto [v, p] = *it;
      st.erase(it);
      int use = min(-base, v);
      base += use, sum -= use, st.insert({v - use, p});
    }
    if (base > t) return false;
    while (st.size() > k || base + sum > t){
      auto [v, p] = *--st.end();
      sum -= v, st.erase(--st.end());
    }
  }
  return st.size() == k;
}
void solve(){
  cin >> n >> k;
  for (int i = 1; i <= n; i ++) cin >> a[i];
  for (int i = 1; i <= n; i ++) cin >> b[i];
  int cnt = 0, flag = 0;
  for (int i = 1; i <= n; i ++) cnt += a[i] < b[i], chose[i] = 1;
  if (cnt > k) flag = 1, swap(a, b), k = n - k;
  for (int i = 1; i <= n; i ++) if (a[i] < b[i]) k --, chose[i] = 0, b[i] = a[i], a[i] = inf;
  assert(k >= 0);
  int l = 0, r = 1e15, ans = -1;
  while (l <= r){
    int mid = (l + r) >> 1;
    if (check(mid)) ans = mid, r = mid - 1;
    else l = mid + 1;
  }
  assert(check(ans));
  cout << ans << endl;
  return;
  for (auto [v, pos] : st) chose[pos] = 0;
  for (int i = 1; i <= n; i ++) cout << ((chose[i] ^ flag) ? 'B' : 'A');
  cout << endl;
}
```
