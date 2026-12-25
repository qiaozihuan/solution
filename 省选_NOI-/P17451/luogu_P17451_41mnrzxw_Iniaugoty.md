选手可以使用喜欢的算法（SA，SAM，二分哈希）通过求出两个后缀的 LCP 来比较两个子串的字典序。

设 $f_i$ 表示 $i$ 为回文中心的最大回文半径，考虑在 manacher 的过程中维护 $g_{i,j}$ 表示以 $i$ 为中心，不超过 $j$ 的字典序最小的半径，其中 $j \le f_i$。

需要进行两种操作：

- $g_i$ 直接继承前面某个 $g_j$，并清空一段后缀。

- 在 $g_i$ 末尾添加一个数。

直接用持久化线段树维护这个东西，卡卡空间常数就能过，这部分需要 $O(n \log n)$ 次字典序比较。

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

int n, p[N]; string s;

int sa[N], rk[N], orz[N], buc[N], id[N], pid[N], ht[N], st[23][N];
void init() {
  auto cmp = [&](int x, int y, int w) -> bool
    { return orz[x] == orz[y] && orz[x + w] == orz[y + w]; } ;
  int m = 1 << 7, cur = 0;
  F(i, 0, m) buc[i] = 0;
  F(i, 1, n) ++buc[rk[i] = s[i]];
  F(i, 1, m) buc[i] += buc[i - 1];
  dF(i, n, 1) sa[buc[rk[i]]--] = i;
  for (int w = 1; ; w <<= 1, m = cur, cur = 0) {
    F(i, n - w + 1, n) id[++cur] = i;
    F(i, 1, n) if (sa[i] > w) id[++cur] = sa[i] - w;
    F(i, 0, m) buc[i] = 0;
    F(i, 1, n) ++buc[pid[i] = rk[id[i]]];
    F(i, 1, m) buc[i] += buc[i - 1];
    dF(i, n, 1) sa[buc[pid[i]]--] = id[i];
    cur = 0; F(i, 1, n) orz[i] = rk[i];
    F(i, 1, n) rk[sa[i]] = cmp(sa[i - 1], sa[i], w) ? cur : ++cur;
    F(i, 1, n) orz[i] = 0;
    if (cur == n) break;
  }
  for (int i = 1, k = 0; i <= n; ++i) {
    if (k > 0) --k;
    while (s[i + k] == s[sa[rk[i] - 1] + k]) ++k;
    ht[rk[i]] = k;
  }
  F(i, 1, n) st[0][i] = ht[i];
  F(i, 1, 20) for (int j = 1; j + (1 << i) - 1 <= n; ++j)
    st[i][j] = min(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
}
int lcp(int x, int y) {
  if (x == y) return n - x + 1; if ((x = rk[x]) > (y = rk[y])) swap(x, y);
  int k = __lg(y - x); return min(st[k][x + 1], st[k][y - (1 << k) + 1]);
}
bool cmp(int ct, int x, int y) {
  int l1 = ct - x + 1, r1 = ct + x - 1;
  int l2 = ct - y + 1, r2 = ct + y - 1;
  int k1 = r1 - l1 + 1, k2 = r2 - l2 + 1;
  int k = min({k1, k2, lcp(l1, l2)});
  if (k == k2) return 0; if (k == k1) return 1;
  return s[l1 + k] < s[l2 + k];
}
int gmn(int ct, int x, int y) { return cmp(ct, x, y) ? x : y; } 

int tot, rt[N]; struct node { int ls, rs, ans; } t[N * 32];
void push(int ct, int u) {
  if (!t[u].rs) t[u].ans = t[t[u].ls].ans;
  else t[u].ans = gmn(ct, t[t[u].ls].ans, t[t[u].rs].ans);
}
void upd(int ct, int ql, int qr, int l, int r, int &u) {
  if (!u) u = ++tot;
  if (l == r) return t[u].ans = l, void();
  int mid = l + r >> 1;
  if (ql <= mid) upd(ct, ql, qr, l, mid, t[u].ls);
  if (qr > mid) upd(ct, ql, qr, mid + 1, r, t[u].rs);
  push(ct, u);
}
void clr(int ct, int x, int l, int r, int &u, int v) {
  t[u = ++tot] = t[v]; if (l == r) return ;
  int mid = l + r >> 1;
  if (x <= mid) clr(ct, x, l, mid, t[u].ls, t[v].ls), t[u].rs = 0;
  else clr(ct, x, mid + 1, r, t[u].rs, t[v].rs);
  push(ct, u);
}

void mian() {
  cin >> s, n = s.size(), s = "@" + s + "!", init();

  for (int i = 1, r = 0, d = 0; i <= n; ++i) {
    int lst = 0;
    if (i > r) p[i] = 1;
    else {
      p[i] = min(p[2 * d - i], r - i + 1), lst = p[i];
      // cout << i << " " << 2 * d - i << " | " << p[i] << "\n";
      clr(i, p[i], 1, n, rt[i], rt[2 * d - i]);
      // cout << t[rt[i]].ans << " " << t[rt[2 * d - i]].ans << "\n";
    }
		while (s[i - p[i]] == s[i + p[i]]) ++p[i];
    upd(i, lst, p[i], 1, n, rt[i]);
		if (i + p[i] - 1 > r) d = i, r = i + p[i] - 1;
	}

  F(i, 1, n) cout << t[rt[i]].ans - 1 << " ";
  cout << "\n";

  F(i, 1, tot) t[i] = {0, 0, 0};
  F(i, 1, n) rt[i] = 0; tot = 0;
}

int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int _; cin >> _; while (_--) mian();
  return 0;
}
```
:::

当然完全没必要这样，因为这是离线的，可以在版本树上 dfs 维护一个栈，只需要 $O(n)$ 次字典序比较。

可以使用一些 SA-IS 和四毛子之类的大炮来做到严格 $O(n)$。
