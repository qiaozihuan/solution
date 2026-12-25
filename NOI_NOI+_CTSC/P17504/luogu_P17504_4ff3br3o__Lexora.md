这里提供我的做法，可能较为复杂，但清晰易懂。

该题解中记 $\operatorname{pre}_s^{(i)}=s[1...i]$，$\operatorname{suf}_s^{(i)}=s[|s|-i+1...i]$。

注意到两个字符串 $s,t$（$|s|<|t|$）拼接后，形成的 border 长度 $L$ 有三种情况：
* $0<L\le|s|$
* $|s|<L\le|t|$
* $|t|<L<|s|+|t|$

特别地，对于 $L=|s|+|t|$，对答案的贡献是 $\binom{n}{2}$，此处只讨论 $L<|s|+|t|$ 的情况。

我们分别称它们为 A、B、C 情况，开始分类讨论。
* 对于 A 情况：$\operatorname{pre}_s^{(L)}=\operatorname{suf}_t^{(L)}$
  
  将之前的串都插入 ACAM，存储 $\operatorname{sum}_u$ 表示 ACAM 上根到 $u$ 的串**作为前缀出现**的次数。

  将当前串在 ACAM 上跑完至节点 $u$，答案相当于 fail 树上根到 $u$ 的 $\operatorname{sum}$ 之和。

* 对于 B 情况：$s+\operatorname{pre}_t^{(L-|s|)}=\operatorname{suf}_t^{(L)}$

  易知 $\operatorname{pre}_t^{(L-|s|)}$ 必定为 $t$ 的 border，且 $s$ 为 $\operatorname{pre}_t^{(|t|-L)}$ 的后缀。

  枚举 $L$，用 Z 函数判断是否为 border。

  ACAM 存储 $\operatorname{cnt}_u$ 表示 ACAM 上根到 $u$ 的串**作为完整串出现**的次数。

  将当前串在 ACAM 上跑完至节点 $u$，答案相当于 fail 树上根到 $u$ 的 $\operatorname{cnt}$ 之和。

* 对于 C 情况：$s+\operatorname{pre}_t^{(L-|s|)}=\operatorname{suf}_s^{(L-|t|)}+t$

  容易发现 $p=|s|+|t|-L$ 为 $s,t$ 的周期，且 $\operatorname{suf}_s^{(p)}=\operatorname{pre}_t^{(p)}$。

  枚举 $p$，用 Z 函数判断是否为周期，用哈希表判断是否存在 $(\operatorname{hash},p)$。

  最后将当前字符串的每个以周期为长度的后缀的 $(\operatorname{hash},p)$ 插入哈希表即可。

最后，由于要求 $i<j$，所以需要动态插入并维护 fail 树上从根出发路径之和的动态维护。

具体地，将 fail 树建出来后用 dfs / Euler 序拍到序列上，用树状数组维护差分，单点查询时求前缀和。

::::success[Code]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;
using u64 = unsigned long long;
const int N = 1e6 + 10, M = 26, BB = 13331;

int g, n, rt, psz, q[N], t, d[N];
string s[N];

struct ACAM {
  int fail, to[M], son[M];
} ac[N];
int newnode() { return ++psz; }
void build() { ... }
vector<int> G[N];

int dfn[N], clk, siz[N];
void dfs(int u, int p) {
  dfn[u] = ++clk, siz[u] = 1;
  for (int v : G[u])
    if (v ^ p) dfs(v, u), siz[u] += siz[v];
}

template<typename T>
struct Fenwick { ... };

int z[N];
void zfunc(string S, int m) { ... }

u64 h[N], pw[N];
struct Key {
  u64 hsh; int p;
  
  bool operator == (const Key &o) const {
    return hsh == o.hsh && p == o.p;
  }
};
struct Hash {
  u64 operator () (const Key &x) const {
    return x.hsh ^ x.p << 1;
  }
};
unordered_map<Key, int, Hash> mp;

int main() {
  // freopen("match.in", "r", stdin), freopen("match.out", "w", stdout);
  ios_base::sync_with_stdio(false), cin.tie(nullptr);

  cin >> n;

  rt = newnode();
  for (int i = 1; i <= n; i++) {
    cin >> s[i];

    int p = rt;
    for (char ch : s[i]) {
      int j = ch - 'a';
      if (!ac[p].son[j]) ac[p].son[j] = newnode();
      p = ac[p].son[j];
    }
    d[i] = p;
  }
  build();

  pw[0] = 1;
  for (int i = 1; i <= s[n].size(); i++) pw[i] = pw[i - 1] * BB;

  for (int u = 2; u <= psz; u++) G[ac[u].fail].emplace_back(u);
  dfs(rt, 0);

  Fenwick<int> A(psz), B(psz);
  i64 ans = 0;
  for (int i = 1; i <= n; i++) {
    int p = rt, m = s[i].size();
    s[i] = '$' + s[i], zfunc(s[i], m);

    for (int j = 1; j <= m; j++) {
      p = ac[p].son[s[i][j] - 'a'];
      h[j] = h[j - 1] * BB + s[i][j] - 'a';
      if (j < m && z[j + 1] == m - j) {
        ans += B.sum(dfn[p]);

        Key val = {h[j], j};
        auto it = mp.find(val);
        if (it != mp.end()) ans += it->second;
      }
    }
    ans += A.sum(dfn[p]) + i - 1;

    p = rt;
    for (int j = 1; j <= m; j++) {
      p = ac[p].son[s[i][j] - 'a'];
      A.rangeAdd(dfn[p], dfn[p] + siz[p] - 1, 1);

      if (j < m && z[j + 1] == m - j)
        mp[{h[m] - h[m - j] * pw[j], j}]++;
    }
    B.rangeAdd(dfn[p], dfn[p] + siz[p] - 1, 1);
  }

  cout << ans << "\n";
  
  return 0;
}
```
::::
