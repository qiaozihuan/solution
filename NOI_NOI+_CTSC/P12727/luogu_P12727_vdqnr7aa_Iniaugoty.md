SAM 的线性做法，肯定比线性后缀排序好写（确信

考虑只限制 $s_1$ 子串时怎么做，对反串建立 SAM，通过在 parent 树上 dfs 来按照字典序遍历所有子串。一个节点维护了所有固定 $l$，$r - l + 1 \in (len_{fa_u}, len_u]$ 的串，我们只需要求出这些串中有多少个合法。括号串合法的限制是「所有前缀和非负」和「总和为零」，前者限制了一个长度的上界，可以单调栈预处理，后者则只需要进行「区间数一个数出现次数」。

考虑 $s_2$ 怎么办，倒着在 SAM 上匹配，可以对于每个后缀，求出最长的前缀 $p$ 使其在 $s_1$ 中出现过，这会给一个节点及其所有祖先后代，带来一个「可以选择长度不超过 $p$ 的串」的限制，也是只限制了长度上界，不影响做法。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define dF(i, a, b) for (int i = (a); i >= (b); --i)

using namespace std;
using i64 = long long;
using u32 = unsigned int;
using u64 = unsigned long long;
using pii = pair<int, int>;
const int N = 1e6 + 5;

int n, m, a[N]; string s, t, ans; i64 k;

int cnt, las, c[N][2], len[N], fa[N], st[N], lim[N];
vector<int> e[N], p[N]; int stk[N], tp, rs[N];
void ins(int it) {
  int u = ++cnt, p = las;
  las = u, len[u] = len[p] + 1;
  while (p && !c[p][it]) c[p][it] = u, p = fa[p];
  if (!p) return fa[u] = 1, void();
  int q = c[p][it];
  if (len[p] + 1 == len[q]) return fa[u] = q, void();
  int v = ++cnt; st[v] = st[q]; F(i, 0, 1) c[v][i] = c[q][i];
  len[v] = len[p] + 1, fa[v] = fa[q], fa[q] = fa[u] = v;
  while (c[p][it] == q) c[p][it] = v, p = fa[p];
}
void dfs1(int u) {
  for (int v : e[u]) dfs1(v), lim[u] = max(lim[u], lim[v]);
  lim[u] = min(lim[u], len[u]);
}
void dfs(int u, int y) {
  y = max(y, lim[u]);
  if (u > 1) {
    int ql = len[fa[u]] + 1, qr = min({y, len[u], rs[st[u] - 1] - st[u]});
    if (ql <= qr) {
      int x = a[st[u] - 1] + n;
      int l = lower_bound(p[x].begin(), p[x].end(), st[u] + ql - 1) - p[x].begin();
      int r = upper_bound(p[x].begin(), p[x].end(), st[u] + qr - 1) - p[x].begin() - 1;
      if (l <= r) {
        if (k <= r - l + 1) {
          int ed = p[x][l + k - 1];
          F(i, st[u], ed) cout << s[i];
          cout << "\n", k = 0;
        }
        else k -= r - l + 1;
      }
    }
    // F(i, ql, qr) {
    //   if (a[st[u] + i - 1] == a[st[u] - 1]) {
    //     if (k >= 1) --k;
    //     if (k == 0) {
    //       F(j, st[u], st[u] + i - 1) cout << s[j];
    //       cout << "\n"; break;
    //     }
    //   }
    // }
  }
  if (!k) return ;
  sort(e[u].begin(), e[u].end(), [&](int x, int y) { return s[st[x] + len[u]] < s[st[y] + len[u]]; });
  for (int v : e[u]) { dfs(v, y); if (!k) return ; }
}

void mian() {
  cin >> s >> t >> k;
  n = s.size(), s = "@" + s + "!";
  m = t.size(), t = "@" + t + "!";
  cnt = las = 1;
  dF(i, n, 1) ins(s[i] - '('), st[las] = i;
  F(i, 2, cnt) e[fa[i]].push_back(i);
  int u = 1, now = 0;
  dF(i, m, 1) {
    int it = t[i] - '(';
    while (u) {
      if (c[u][it]) { ++now, u = c[u][it]; break; }
      if (u == 1) break; if ((--now) == len[fa[u]]) u = fa[u];
    }
    lim[u] = max(lim[u], now);
  }
  F(i, 1, n) a[i] = a[i - 1] + (s[i] == '(' ? 1 : -1);
  F(i, 1, n) p[a[i] + n].push_back(i);
  F(i, 0, n) {
    while (tp && a[i] < a[stk[tp]]) rs[stk[tp--]] = i;
    stk[++tp] = i;
  }
  while (tp) rs[stk[tp--]] = n + 1;
  dfs1(1), dfs(1, 0); if (k > 0) cout << "-1\n";
  F(i, 1, cnt) c[i][0] = c[i][1] = len[i] = fa[i] = st[i] = lim[i] = 0, e[i].clear();
  F(i, 0, n * 2) p[i].clear();
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int _; cin >> _; while (_--) mian();
  return 0;
}
```
:::

现在是 $O(n \log n)$ 的，瓶颈是数个数有一个二分，不过显然可以离线扫描线，这样就做到了 $O(n)$，不过我懒得改了。
