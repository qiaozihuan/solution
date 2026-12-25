# [【Vani 有约会】雨天的尾巴](https://www.luogu.com.cn/problem/P4556)
欠揍的我不用线段树合并。I use 树剖。

## 思路

发现我们需要维护 $10^5$ 种救济粮，直接在线搞需要开一个 $n\cdot m$ 的数组，空间爆炸。因此我们可以先用 `vector` 标记一下这里应有的操作，到时候把所有的点扫一遍慢慢把操作补上，此时我们发现，太多救济粮，普通的桶在求解时耗时 $O(m)$，过于复杂。考虑使用权值线段树。

传统差分把一次发放操作分成 $4$ 部分：

1. 在从根到 $x$ 的路径上放一袋 $z$；
2. 在从根到 $y$ 的路径上放一袋 $z$；
3. 在从根到 $\operatorname{LCA}(x,y)$的路径上拿掉一袋 $z$；
4. 在从根到 $\operatorname{parent}[\operatorname{LCA}(x,y)]$的路径上拿掉一袋 $z$。

但对于树剖来说，情况就变了：

![](https://cdn.luogu.com.cn/upload/image_hosting/nopx1sqe.png)

如图，我们要给 $5$ 到 $7$ 的节点添加一份救济粮。这实际上会被拆成从 $2$ 到 $5$、从 $6$ 到 $7$ 分别加一份救济粮。再细分，可以拆成如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/5hlnzsdi.png)

如果你担心会被污染，参考两幅图你会发现，只要你给每一段的结尾都封上，就不会导致后面的“污染”。具体操作工艺如下：

```cpp
void upd(int u, int v, int fr) {
  while(top[u] ^ top[v]) {
    if (d[top[u]] < d[top[v]]) swap(u,v);
    mk[I[top[u]]].push_back(make_pair(fr,+1));
    mk[I[u]+1]   .push_back(make_pair(fr,-1));
    // 从 top[u] 到 u 加上救济粮
    // 相当于在 I[top[u]] 打上增加标记，在 I[u]+1 打上减少标记
    u = vat[top[u]];
  }
  if (d[u] > d[v]) swap(u,v);
  mk[I[u]]  .push_back(make_pair(fr,+1));
  mk[I[v]+1].push_back(make_pair(fr,-1));
  // 此处同理。只要封尾勤快，就不会造成“污染”。
}
```
然后就是处理这堆差分了：

```cpp
// 以上省略 1904 字节
int main() {
  // 此处省略 292 字节
  for (int i = 1; i <= n; i++) {
    for (pair<int,int> j : mk[i]) {
      int fr = j.first;
      int w = j.second;
      change(1,fr,w);
      // 暴力地把每个点的差分标到权值线段树里。
      // 总时间复杂度为 O(n log n log n) ???
    }
    ans[i] = T[1].ans;
    // 可以发现 ans 是以 dfs 序存储的
  }
  for (int i = 1; i <= n; i++) {
    printf("%d\n",ans[I[i]]);
    // 因此输出答案时我们要输出其 dfs 序的 ans
  }
  return 0;
}
```
于是完结撒花。

## ACCode

```cpp
// P4556
#include <cstdio>
#include <vector>
#include <utility>
using namespace std;

const int maxn = 1e5+5;
vector<int> G[maxn];
vector<pair<int,int>/**/> mk[maxn];
int siz[maxn],son[maxn],I[maxn];
int vat[maxn],top[maxn],d[maxn];
void init1(int u, int fa) {
  d[u] = d[fa]+1;
  vat[u] = fa;
  siz[u] = 1;
  for (int v : G[u]) {
    if (v == fa) continue;
    init1(v,u);
    siz[u] += siz[v];
    if (siz[v] > siz[son[u]]) {
      son[u] = v;
    }
  }
}
int __cnt;
void init2(int u, int tp) {
  I[u] = ++__cnt;
  top[u] = tp;
  if (son[u]) init2(son[u],tp);
  for (int v : G[u]) {
    if (v == vat[u] || v == son[u]) continue;
    init2(v,v);
  }
}

struct node {
  int l,r,cnt,ans;
} T[maxn<<2];
inline int lch(int x) { return x << 1; }
inline int rch(int x) { return x << 1 | 1; }
void push_up(int u) {
  T[u].cnt = max(T[lch(u)].cnt,T[rch(u)].cnt);
  if (T[lch(u)].cnt || T[rch(u)].cnt) {
    if (T[lch(u)].cnt >= T[rch(u)].cnt) {
      T[u].ans = T[lch(u)].ans;
    } else {
      T[u].ans = T[rch(u)].ans;
    }
  } else T[u].ans = 0;
}
void build(int u, int l, int r) {
  T[u].l = l; T[u].r = r;
  if (l == r) {
    T[u].ans = l; return;
  }
  int mid = (l+r)>>1;
  build(lch(u),l,mid+0);
  build(rch(u),mid+1,r);
  push_up(u); 
}
void change(int u, int x, int w) {
  if (T[u].l == x && T[u].r == x) {
    T[u].cnt += w; return;
  }
  int mid = (T[u].l + T[u].r) >> 1;
  if (x <= mid) change(lch(u),x,w);
  else          change(rch(u),x,w);
  push_up(u);
}

void upd(int u, int v, int fr) {
  while(top[u] ^ top[v]) {
    if (d[top[u]] < d[top[v]]) swap(u,v);
    mk[I[top[u]]].push_back(make_pair(fr,+1));
    mk[I[u]+1]   .push_back(make_pair(fr,-1));
    u = vat[top[u]];
  }
  if (d[u] > d[v]) swap(u,v);
  mk[I[u]]  .push_back(make_pair(fr,+1));
  mk[I[v]+1].push_back(make_pair(fr,-1));
}

int ans[maxn];

int main() {
  int n,m,k = 1e5;
  scanf("%d%d",&n,&m);
  for (int i = 1; i < n; i++) {
    int u,v; scanf("%d%d",&u,&v);
    G[u].push_back(v);
    G[v].push_back(u);
  }
  init1(1,0); init2(1,1); build(1,1,k);
  while(m--) {
    int l,r,fr;
    scanf("%d%d%d",&l,&r,&fr);
    upd(l,r,fr);
  }
  for (int i = 1; i <= n; i++) {
    for (pair<int,int> j : mk[i]) {
      int fr = j.first;
      int w = j.second;
      change(1,fr,w);
    }
    ans[i] = T[1].ans;
  }
  for (int i = 1; i <= n; i++) {
    printf("%d\n",ans[I[i]]);
  }
  return 0;
}
```
