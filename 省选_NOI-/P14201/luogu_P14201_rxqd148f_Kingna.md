首先求出 $f_i$ 表示答案为 $i$ 时至少加多少个数。那么答案为 $i$ 肯定要保证 $i$ 在所有序列中全部不出现。那么 $0\sim i - 1$ 中的数，如果没有在所有序列中全部出现则需要加入。那么我们维护 $cnt_i$ 表示数字 $i$ 在多少个序列中出现，即可算出 $f_i$。

如何维护 $cnt_i$？维护 $cnt_i$ 在多少个序列中不出现即可，再用扫描线。

求出 $f_i$ 就可以反推答案了。取前缀 max 即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
#define int long long
const int N = 2e6 + 5;

int n, m, a[N], cnt[N], idx, res[N], sum, g[N], ans[N]; 
vector<int> vec[N], op[N];
vector<PII> Q[N];

struct edge {
  int l, r;
}ed[N];

struct tree {
  int c[N];
  void modify(int x, int v) {
    for (int i = x; i <= N - 5; i += i & -i) c[i] += v;
  }  
  int query(int x) {
    int res = 0;
    for (int i = x; i; i -= i & -i) res += c[i];
    return res;
  }
}tr;

int read() {
  char c = ' ';
  int f = 1, x = 0;
  while (c < '0' || c > '9') {
    if (c == '-') f = -1;
    c = getchar();
  }
  while (c >= '0' && c <= '9') {
    x = x * 10 + c - '0';
    c = getchar();
  }
  return x * f;
}

signed main() {
  cin >> n >> m;
  _for(i, 1, n) a[i] = read();
  _for(i, 1, m) ed[i].l = read(), ed[i].r = read(), op[ed[i].r].push_back(ed[i].l);
  _for(i, 1, n) vec[a[i]].push_back(i);
  _for(i, 0, 2 * n) {
    if (vec[i].size() == 0) continue;
    int sz = vec[i].size(); // 1 - vec[0] - 1
    idx++; Q[vec[i][0] - 1].push_back({1, idx});
    _for(j, 1, sz - 1) idx++, Q[vec[i][j] - 1].push_back({vec[i][j - 1] + 1, idx});
    idx++; Q[n].push_back({vec[i][sz - 1] + 1, idx});
  }
  _for(i, 1, n) {
    for (auto v : op[i]) tr.modify(v, 1);
    for (auto v : Q[i]) res[v.second] = tr.query(i) - tr.query(v.first - 1);
  }
  idx = 0;
  _for(i, 0, 2 * n) {
    if (vec[i].size() == 0) {
      cnt[i] = m;
      continue; 
    }
    int sz = vec[i].size(); // 1 - vec[0] - 1
    idx++; cnt[i] += res[idx];
    _for(j, 1, sz - 1) idx++, cnt[i] += res[idx];
    idx++; cnt[i] += res[idx];
  }
//  _for(i, 0, n) cout << cnt[i] << ' ';
//  puts("");
  _for(i, 0, n) ans[i] = -1;
  _for(i, 0, 2 * n) {
    g[i] = sum;
    if (cnt[i] == m) {
      if (ans[sum] == -1) ans[sum] = i;
      else ans[sum] = max(ans[sum], i); 
    }
    sum += (cnt[i] != 0);
  }
//  _for(i, 0, n) cout << ans[i] << ' ';
//  puts(""); 
  _for(i, 1, n) ans[i] = max(ans[i], ans[i - 1]);
  _for(i, 0, n) cout << ans[i] << '\n';
  puts("");
}
```

复杂度 $O(n\log n)$。
