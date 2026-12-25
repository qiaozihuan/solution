可以发现我们一定是找一个 $[a, b]$ 内可以跳出 $[a, b]$ 的跳板跳，不然待在原地肯定更优。最后扩展到最大区间后再看看能不能覆盖询问区间。

首先我们观察一下这个跳跃，感觉十分复杂。

因此我们转换角度考虑下终局状态可能是什么样子的。

可以发现，当区间 $[l, r]$ 内没有任何跳板可以跳出去 $[l, r]$ 时，这个区间就没得走了。我们定义这种区间为终局区间。

令 $a_i$ 为 $i$ 的跳板到达的最小点，$b_i$ 为 $i$ 的跳板可以到达的最大点。为了方便，我们首先将 $i$ 连一个到自己的跳板，根据定义我们知道以下的式子：

$$
\min_{i = l} ^ {r - 1}a_i \ge l \\
\max_{i = l + 1} ^ r b_i \le r
$$

我们断言，询问区间 $[a, b]$ 被覆盖的极小终局区间 $[l, r]$ 就是 $[a, b]$ 可以到达的最大区间。这个可以稍微感性想下下，这里给出一个不怎么严谨的证明。

:::info[]{open}
我们设 $[a, b]$ 的极小终局区间为 $[l, r]$，最后到达的区间 $[L, R]$。

根据定义，若 $[L, R]$ 内有可以跳出去的跳板就会继续跳，所以 $[L, R]$ 内所有跳板都在自己范围内，也就是说 $[L, R]$ 是 $[a, b]$ 的一个终局区间。

因为 $[l, r]$ 是极小的，所以 $[L, R] \subseteq [l, r]$。

又因为 $[l, r]$ 是极小终局区间，我们没办法跳出去，所以所有可以到达的区间都是 $[l, r]$ 的子集，因此 $[L, R] \subseteq [l, r]$。所以 $[l, r] = [L, R]$
:::

因此我们只需要找到对于 $[a, b]$ 的极小终局区间我们就可以知道最后的状态了。

根据前面的式子，若 $[l, r]$ 是终局区间，对于 $i \in [l, r]$ 需满足：

$$
\begin{cases}
a_i \ge l \ (i \neq r) \\
b_i \le r \ (i \neq l) \\
l \le i \le r
\end{cases}
$$

所以我们知道 $[l, r]$ 不是终局区间的条件就是，存在 $i$ 满足：

$$
a_i < l \le i < r
$$

或者：

$$
l < i \le r < b_i
$$

我们对于 $l, r$ 扫描线，不是终局区间的 $l, r$ 就可以写成两个矩形 $[a_i + 1, i] \times [i + 1, n]$ 以及 $[1, i - 1] \times [i, b_i - 1]$。

然后我们将询问离线，按照右端点倒序扫，我们需要对于一个询问区间找到极小的终局区间。

根据终局区间的性质，我们知道可以到达的最大的 $l$ 是递增的。所以这个东西我们可以用一个类似历史最值线段树的东西维护一下就行。

具体来说，我们需要在线段树上维护目前状态下可以到达的最大的 $l$，历史可以到达的最大的 $l$，以及目前可以到达的最小的 $l$。然后我们需要一个 BIT 来维护可以到的最小的 $r$。

最后其他的可以参考下代码。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define mkp(x, y) make_pair(x, y)
using namespace std;
using LL = long long;
using Pii = pair<int, int>;

const int kMaxN = 2e5 + 5, kMaxM = 5e5 + 5;

struct Req {
  int lt, rt, val;
};

vector<Req> op[kMaxN], que[kMaxN];
int n, m, q, a[kMaxN], b[kMaxN], l[kMaxM], r[kMaxM];
Pii rang[kMaxM];

struct Seg {
  #define ls(cur) (cur << 1)
  #define rs(cur) (cur << 1 | 1)
  int tree[kMaxN << 2], mini[kMaxN << 2], tag[kMaxN << 2], pos[kMaxN << 2], vis[kMaxN << 2], lft[kMaxN << 2];
  
  void Addt(int cur, int val) {
    mini[cur] += val, tag[cur] += val;
  }
  
  void Addt2(int cur) {
    vis[cur] = 1;
    tree[cur] = max(tree[cur], pos[cur]); //更新历史信息，vis标记记录这个节点是否需要更新历史信息
  }
  
  void Pshd(int cur) {
    if(tag[cur]) {
      Addt(ls(cur), tag[cur]), Addt(rs(cur), tag[cur]);
    }
    tag[cur] = 0;
    if(vis[cur]) {
      if(mini[ls(cur)] == mini[cur]) {
        Addt2(ls(cur));
      }
      if(mini[rs(cur)] == mini[cur]) {
        Addt2(rs(cur));
      }
    }
    vis[cur] = 0;
  }
  
  void Pshp(int cur) {
    mini[cur] = min(mini[ls(cur)], mini[rs(cur)]);
    pos[cur] = max((mini[cur] == mini[ls(cur)]) * pos[ls(cur)], (mini[cur] == mini[rs(cur)]) * pos[rs(cur)]);
    lft[cur] = min(!(mini[cur] == mini[ls(cur)]) * 1e9 + lft[ls(cur)], !(mini[cur] == mini[rs(cur)]) * 1e9 + lft[rs(cur)]);
    tree[cur] = max(tree[ls(cur)], tree[rs(cur)]);
  }
  
  void Bld(int cur, int lt, int rt) {
    if(lt == rt) {
      pos[cur] = lft[cur] = lt;
      return ;
    }
    int mid = lt + rt >> 1;
    Bld(ls(cur), lt, mid), Bld(rs(cur), mid + 1, rt);
    Pshp(cur);
  }
  
  void Upd(int cur, int lt, int rt, int qx, int qy, int val) {
    if(lt > qy || rt < qx) {
      return ;
    } else if(lt >= qx && rt <= qy) {
      Addt(cur, val);
      return ;
    }
    Pshd(cur);
    int mid = lt + rt >> 1;
    Upd(ls(cur), lt, mid, qx, qy, val), Upd(rs(cur), mid + 1, rt, qx, qy, val);
    Pshp(cur);
  }
  
  int Que(int cur, int lt, int rt, int qx, int qy) {
    if(lt > qy || rt < qx) {
      return 0;
    } else if(lt >= qx && rt <= qy) {
      return tree[cur];
    }
    Pshd(cur);
    int mid = lt + rt >> 1; 
    return max(Que(ls(cur), lt, mid, qx, qy), Que(rs(cur), mid + 1, rt, qx, qy)); 
  }
} t;

struct BIT {
  #define lowbit(x) (x & (-x))
  int tree[kMaxN];
  
  void Init() {
    memset(tree, 0x3f, sizeof(tree));
  } 
  
  void Upd(int x, int val) {
    for(; x <= n; x += lowbit(x)) {
      tree[x] = min(tree[x], val);
    }
  }
  
  int Que(int x, int sum = 1e9) {
    for(; x; x -= lowbit(x)) {
      sum = min(sum, tree[x]);
    }
    return sum;
  }
} t1;

int main() {
//  freopen("query.in", "r", stdin);
//  freopen("query.out", "w", stdout);
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  iota(a + 1, a + n + 1, 1), iota(b + 1, b + n + 1, 1);
  int maxi = 0;
  for(int i = 1, x, y; i <= m; i++) {
    cin >> x >> y, a[x] = min(a[x], y), b[x] = max(b[x], y);
  }
  cin >> q;
  for(int i = 1, x, y; i <= q; i++) {
    cin >> x >> y >> l[i] >> r[i];
    que[y].emplace_back((Req){x, y, i}); 
  }
  for(int i = 1; i <= n; i++) {
    if(a[i] < i) {
      op[n].emplace_back((Req){a[i] + 1, i, 1});
      op[i].emplace_back((Req){a[i] + 1, i, -1});
    }
    if(b[i] > i) {
      op[b[i] - 1].emplace_back((Req){1, i - 1, 1});
      op[i - 1].emplace_back((Req){1, i - 1, -1});
    }
  }
  t.Bld(1, 1, n), t1.Init(); 
  for(int i = n; i >= 1; i--) {
    for(auto j : op[i]) {
      t.Upd(1, 1, n, j.lt, j.rt, j.val);
    }
    if(!t.mini[1] && t.lft[1] != 1e9) {
      t.Addt2(1);
      t1.Upd(t.lft[1], i); //为了找到最近的 r，我们还需要一个最小的 0 的信息
    }
    for(auto j : que[i]) {
      auto res = mkp(t.Que(1, 1, n, 1, j.lt), t1.Que(j.lt));
      rang[j.val] = res;
    }
  }
  for(int i = 1; i <= q; i++) {
    if(rang[i].se == 1e9) {
      rang[i].fi = 1e9;
    }
    cout << (rang[i].fi <= l[i] && rang[i].se >= r[i] ? "YES\n" : "NO\n");
  }
  return 0;
}

```
