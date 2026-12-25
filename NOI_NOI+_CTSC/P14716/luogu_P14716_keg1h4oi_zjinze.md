将点权排序，每次会选择一个极长段，使得这个极长段内的点两两点权差值不大于 $D$。

把这个极长段的补集的虚树建出来，题目转化为用最小路径数覆盖这棵虚树。

由经典结论可知，最小路径数等于虚树的叶子节点的数量除以二，向上取整（把两个 dfn 序相邻的叶子节点用路径覆盖）。

所以题目转化为求这棵虚树的叶子数量。

考虑每次区间移动时的加点和删点操作对叶子数量的影响。

细说一下加点操作，删点操作类似。

考虑在虚树上加入点 $x$。

对于根节点肯定是要特殊处理的。

设 $rt$ 为加入 $x$ 之后的根节点（虚树中）。

$rt$ 可以通过虚树上所有点的 LCA（原树中）求解。

$rt$ 有贡献当且仅当 $rt$ 在虚树上，且 $rt$ 不存在两个儿子的子树内（原树中）都有点（虚树中）。

这怎么求？

考虑虚树中删去 $rt$ 后，剩余点的 LCA 是否依旧为 $rt$。 

如何动态维护虚树中所有点的 LCA？

有经典结论，将虚树中的点按 dfn 序排序后，dfn 序最小的和 dfn 序最大的两点的 LCA 为虚树中所有点的 LCA。              

这可以 set 维护。

若 $x\ne rt$，则 $x$ 成为叶子当且仅当加入 $x$ 之前，$x$ 的子树内没有节点；离 $x$ 最近的祖先 $y$ 从叶子变为非叶子当且仅当加入 $x$ 之前，$y$ 的子树内没有节点（不算 $y$ 节点本身）。

这可以用树剖维护。

时间复杂度 $\Theta(n\log^2 n)$，瓶颈在树剖。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int kN = 2e5 + 7;
int n, d, c[kN];
vector<int> ve[kN];
int dfn[kN], idx, id[kN], fa[kN], top[kN], siz[kN], son[kN], st[kN][21], Log2[kN];
int leafcnt, isroot, ans;
struct info{
  int x, id;
}a[kN];
int Min(int x, int y){
  return dfn[x] < dfn[y] ? x : y;
}
void dfs(int x, int fa){
  ::fa[x] = fa, siz[x] = 1;
  for(int j : ve[x]){
    if(j == fa) continue;
    dfs(j, x);
    siz[x] += siz[j];
    if(siz[j] > siz[son[x]]) son[x] = j;
  }
  return ;
}
void dfs2(int x, int topx){
  top[x] = topx;
  id[dfn[x] = ++idx] = x;
  st[dfn[x]][0] = fa[x];
  if(son[x]) dfs2(son[x], topx);
  for(int j : ve[x]){
    if(j == son[x] || j == fa[x]) continue;
    dfs2(j, j);
  }
  return ;
}
int lca(int x, int y){
  if(x == y) return x;
  x = dfn[x], y = dfn[y];
  if(x > y) swap(x, y);
  ++x;
  int k = Log2[y - x + 1];
  return Min(st[x][k], st[y - (1 << k) + 1][k]);
}
struct SGT{
  int tree[kN << 2];
  void update(int x, int l, int r, int pos, int v){
    if(l == r){
      tree[x] += v;
      return ;
    }
    int mid = l + r >> 1;
    if(pos <= mid) update(x << 1, l, mid, pos, v);
    else update(x << 1 | 1, mid + 1, r, pos, v);
    tree[x] = tree[x << 1] + tree[x << 1 | 1];
    return ;
  }
  int query(int x, int l, int r, int L, int R){
    if(L <= l && r <= R) return tree[x];
    int mid = l + r >> 1, ans = 0;
    if(L <= mid) ans += query(x << 1, l, mid, L, R);
    if(mid < R) ans += query(x << 1 | 1, mid + 1, r, L, R);
    return ans;
  }
  int find(int x, int l, int r, int L, int R){
    if(tree[x] == 0) return 0;
    if(l == r) return l;
    int mid = l + r >> 1, ans = 0;
    if(mid < R) ans = find(x << 1 | 1, mid + 1, r, L, R);
    if(!ans && L <= mid) ans = find(x << 1, l, mid, L, R);
    return ans;
  }
}sgt;
set<int> s;
int find_rt(){
  if(s.size() == 0) return 0;
  int rt;
  if(s.size() == 1) rt = id[*s.begin()];
  else rt = lca(id[*s.begin()], id[*s.rbegin()]);
  return rt;
}
int find_y(int x){
  while(x){
    if(sgt.query(1, 1, n, dfn[top[x]], dfn[x]) != 0){
      int y = id[sgt.find(1, 1, n, dfn[top[x]], dfn[x])];
      return y;
    }
    x = fa[top[x]];
  }
  return 0;
}
void Add(int x){
  if(s.size() == 1) ++leafcnt;
  s.insert(dfn[x]);
  int rt = find_rt();
  isroot = 0;
  if(s.find(dfn[rt]) != s.end()){
    s.erase(dfn[rt]);
    int rt2 = find_rt();
    if(rt != rt2) isroot = 1;
    s.insert(dfn[rt]);
  }
  if(x != rt){
    if(sgt.query(1, 1, n, dfn[x], dfn[x] + siz[x] - 1) == 0) ++leafcnt;
    int y = find_y(x);
    if(y && sgt.query(1, 1, n, dfn[y], dfn[y] + siz[y] - 1) == 1) --leafcnt;
  }
  sgt.update(1, 1, n, dfn[x], 1);
  return ;
}
void Del(int x){
  int rt = find_rt();
  sgt.update(1, 1, n, dfn[x], -1);
  if(x != rt){
    if(sgt.query(1, 1, n, dfn[x], dfn[x] + siz[x] - 1) == 0) --leafcnt;
    int y = find_y(x);
    if(y && sgt.query(1, 1, n, dfn[y], dfn[y] + siz[y] - 1) == 1) ++leafcnt;
  }
  isroot = 0;
  s.erase(dfn[x]);
  rt = find_rt();
  if(rt){
    if(s.find(dfn[rt]) != s.end()){
      s.erase(dfn[rt]);
      int rt2 = find_rt();
      if(rt != rt2) isroot = 1;
      s.insert(dfn[rt]);
    }
  }
  if(s.size() == 1){
    isroot = 1; leafcnt = 0;
  }
  return ;
}
int solve(int N, int D, std::vector<int> C, std::vector<int> P, std::vector<int> Q){
  n = N, d = D;
  for(int i = 1; i <= n; i++) c[i] = C[i - 1];
  for(int i = 1; i < n; i++){
    P[i - 1]++, Q[i - 1]++;
    ve[P[i - 1]].push_back(Q[i - 1]);
    ve[Q[i - 1]].push_back(P[i - 1]);
  }
  dfs(1, 0);
  dfs2(1, 1);
  for(int i = 2; i <= n; i++) Log2[i] = Log2[i >> 1] + 1;
  for(int j = 1; j <= 20; j++){
    for(int i = 1; i + (1 << j) - 1 <= n; i++){
      st[i][j] = Min(st[i][j - 1], st[i + (1 << (j - 1))][j - 1]);
    }
  }
  for(int i = 1; i <= n; i++) a[i] = {c[i], i};
  sort(a + 1, a + n + 1, [&](info x, info y){
    return x.x < y.x;
  });
  for(int i = 1; i <= n; i++) Add(i);
  ans = n;
  int i = 1, j = 0;
  for(; j <= n;){
    while(j + 1 <= n && a[j + 1].x - a[i].x <= d) Del(a[++j].id);
    ans = min(ans, (leafcnt + isroot + 1) / 2);
    Add(a[i++].id);
    if(j == n) break;
  }
  return ans;
}
signed main(){
  ios::sync_with_stdio(0), cin.tie(0);
  int N, D; cin >> N >> D;
  vector<int> C(N);
  for(int i = 0; i < N; i++) cin >> C[i];
  vector<int> P(N - 1), Q(N - 1);
  for(int i = 0; i < N - 1; i++) cin >> P[i] >> Q[i];
  cout << solve(N, D, C, P, Q) << '\n';
  return 0;
}
```
::::
