# 线性做法

引用一下出题人 $\color{red}\text{NATO}$ 的话：

> 出题人因为搞了些奇异搞笑的线性假算造了一万年本题。

## 引理

如何判定合法？显然：如果一个点没有祖先被选，那么它一定是子树内最后被选的。

考虑反证：假设该点为 $x$，找出子树内最后一个被选的点 $y$，那么 1. $y$ 一定不是 $x$；2. $y$ 存在被选择的祖先；3. 由于 $y$ 是最后一个，那么它一定没有祖先在它之后被选择。综上，矛盾。

这是本题的关键性质。

我们改变题目中关于点合法的定义改为上述条件。

## 正文

考虑显然从小到大枚举 $i$ 表示贪心地尝试将 $i$ 插入序列，分讨：

如果此时整个局面已经合法（对于每个点满足祖先关系的限制，并且每棵树满足 cnt 的限制），那么显然再选新的点一定不优，直接结束即可。

设 $rt_i$ 表示 $i$ 所属树的根，同时，我们把所有信息记在根上。如果 $i=rt_i$，即 $i$ 是树根，有两种情况：

1. $cnt_i+1<L_i$（其中 $cnt_i$ 表示 $i$ 为根的树已经有多少个点被选中），那么 $i$ 肯定不能选，因此应该跳过 $i$。那么什么时候应该回来选 $i$ 呢，发现其实如果当 $cnt_i=L_i-1$ 时，就可以回来选 $i$，然后这棵树就合法了。
2. $cnt_i+1\ge L_i$，此时肯定可以选 $i$，那么直接选。

否则，$i\neq rt_i$，看起来是很可以选择 $i$ 的，因为以后一定可以选到根让整棵树合法。不考虑 $R_{rt_i}=1$ 的情况，考虑如果选了 $i$ 以后，$cnt_{rt_i}=R_{rt_i}-1$，此时只能再选一个点让整棵树合法，而这个点应该如何选呢？找出这个树中所有不合法的点，如果有，那么需要选取一个编号最小的点使得它作为这些点的公共祖先。否则，需要选择一个自己和祖先都没有被选择的点，同样要求编号最小。直接 dfs 一边即可。

根据上述讨论，我们发现需要维护一个数据结构，支持动态选择一个点、问整个局面是否合法。

考虑记录 $hac_u$ 表示是否已经选取了 $u$ 或者 $u$ 的祖先，可以在选择一个点的时候搜索子树来解决。考虑现在新选择一个点 $u$，如果 $hac_u=0$，那么显然 $u$ 合法，并且子树内所有点都合法了，可以在 dfs 的时候维护；否则 $hac_u=1$，设此时 $u$ 的最老的被选择的祖先为 $f$，那么 $f$ 将变得不合法，而这个过程可以用树上并查集维护。最后在每个点合法状态改变时更新 $civld$ 表示不合法节点个数即可。

那么总复杂度可以做到 $\mathcal{O}(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 7;

int n, fa[N], L[N], R[N];
vector<int> son[N];
int rt[N];

int t_rt[N], t_vld[N], c_vld[N], cnt[N];
int dsu[N], h_ac[N], ivld[N], c_ivld, c_vcnt, c_tr;
int t_ed[N];

void set_root(int u, int r) {
  rt[u] = r;
  for (int v : son[u]) set_root(v, r);
}

bool can_end() {
  return c_ivld == 0 && c_vcnt == c_tr;
}

int find_dsu(int x) {
  return dsu[x] == x ? x : dsu[x] = find_dsu(dsu[x]);
}

void set_ac(int u) {
  if (ivld[u]) {
    --c_ivld;
    ivld[u] = 0;
  }
  if (h_ac[u]) return;
  h_ac[u] = 1;
  for (int v : son[u]) {
    dsu[v] = u;
    set_ac(v);
  }
}

int c_s_ivld[N];

void calc_csi(int u) {
  c_s_ivld[u] = ivld[u];
  for (int v : son[u]) {
    calc_csi(v);
    c_s_ivld[u] += c_s_ivld[v];
  }
}

int find_no_ac(int u) {
  if (h_ac[u]) return n + 1;
  int mn = u;
  for (int v : son[u])
    mn = min(mn, find_no_ac(v));
  return mn;
}
int find_csi_eqv(int u, int w) {
  if (c_s_ivld[u] != w || h_ac[u]) return n + 1;
  int mn = u;
  for (int v : son[u])
    mn = min(mn, find_csi_eqv(v, w));
  return mn;
}

int find_vld(int x) {
  calc_csi(x);
  if (!c_s_ivld[x]) return find_no_ac(x);
  return find_csi_eqv(x, c_s_ivld[x]);
}

void ds_choose(int x) {
  ++cnt[rt[x]];
  if (h_ac[x]) {
    int y = find_dsu(x);
    if (!ivld[y]) {
      ++c_ivld;
      ivld[y] = 1;
    }
  }
  else {
    set_ac(x);
  }
  if (cnt[rt[x]] == L[rt[x]]) ++c_vcnt;
}

int main() {
  ios::sync_with_stdio(false), cin.tie(nullptr);
  cin >> n;
  for (int i = 1; i <= n; ++i) {
    cin >> fa[i];
    if (fa[i] == 0) cin >> L[i] >> R[i];
    else son[fa[i]].emplace_back(i);
  }
  c_tr = 0;
  for (int i = 1; i <= n; ++i) if (!fa[i]) set_root(i, i), ++c_tr;
  iota(dsu + 1, dsu + n + 1, 1);
  vector<int> ans;
  for (int i = 1; i <= n && !can_end(); ++i) {
    if (t_ed[rt[i]]) continue;
    if (cnt[rt[i]] == R[rt[i]]) continue;
    if (i == rt[i]) {
      if (cnt[i] < L[i] - 1) {
        t_rt[i] = 1;
      }
      else {
        ds_choose(i), ans.emplace_back(i);
        t_ed[i] = 1;
      }
    }
    else {
      auto chs = [&] {
        ds_choose(i), ans.emplace_back(i);
        if (cnt[rt[i]] >= L[rt[i]] - 1 && t_rt[rt[i]]) {
          ds_choose(rt[i]), ans.emplace_back(rt[i]), t_ed[rt[i]] = 1;
        }
        if (t_vld[rt[i]])
          t_ed[rt[i]] = 1;
      };
      if (t_vld[rt[i]]) {
        if (i != c_vld[rt[i]]) continue;
        chs();
      }
      else {
        chs();
        if (cnt[rt[i]] == R[rt[i]] - 1) {
          t_vld[rt[i]] = 1;
          c_vld[rt[i]] = find_vld(rt[i]);
        }
      }
    }
  }
  cout << ans.size() << "\n";
  for (int x : ans) cout << x << " ";
  cout << "\n";
  cout.flush();
  return 0;
}
```
