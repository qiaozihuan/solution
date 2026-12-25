想着再不写题解社贡就要掉光光了，突然看见有道 ODT 的题目，那必须写了。

`update 2025/11/15`：`常数` 打成了 `常熟`，啥博弈输入法。

---

## 题目大意

现在有一棵树，每个点都有点权，每次连一条边 $(x_i,y_i)$，需要求：从 $1$ 到 $x_i$ 简单路径上所有严格大于的顺序对的数量，并把 $1$ 到 $x_i$ 简单路径上所有点权赋为 $y_i$。

## 前置知识：树链剖分、珂朵莉树、逆序对

### 树链剖分

树链剖分是一种高效处理树上问题的算法，通过将一棵树分成若干条不同的链，来将树上的问题转换为区间上的问题，从而使用数据结构进行高效维护。树链剖分分为重链剖分和长链剖分（通过子树大小或子树深度进行剖分），一般情况下都使用重链剖分，这样可以便于解决路径、子树等区间的问题。

**[模板题](https://www.luogu.com.cn/problem/P3384)**

**本题因为需要处理每个简单路径上的信息，因此需要使用树链剖分。**

### 珂朵莉树

又称 ODT，为维护相同的数字段（区间推平操作）而产生的一种基于分块的暴力数据结构，通过 `std::set` 中的一系列操作使得珂朵莉树具有常数小、易实现的特点，具体可以参考[珂朵莉树模板题的文章](https://www.luogu.com.cn/article/v75h91bh)。

**本题显然需要进行区间推平操作，因此需要珂朵莉树**

### 逆序对

逆序对的定义为： $a_i>a_j$ 且 $i<j$ 的有序对（这个想必各位已经烂熟于心了）。

## 问题解决

### Step1：倒序离散化-将顺序对转换为顺序对

注意到每个城市的活力值（以下简称 $a_i$）很大，首先进行离散化。因为要求逆序对，而我们会的是树状数组求逆序对的方法，就像刚才说的，这里的**离散化倒序进行**（即最小的数对应最大的键值）这样就把逆序对问题转化为了顺序对问题。

:::info[倒序离散化代码]
```cpp line-numbers
//b数组已经存储了a数组中的所有元素
inline void lis() {
  sort(b + 1, b + n + 1);
  ll p = unique(b + 1, b + n + 1) - b - 1;
  for (int i = 1; i <= n; i++) {
    ll pos = lower_bound(b + 1, b + p + 1, a[i]) - b;
    a[i] = p - pos + 1;
  }
  m = p;
}
```
:::

### Step2：重链剖分

进行重链剖分，将树转换为数组，这个过程就是板子，不过多赘述。

:::info[封装树链剖分]
```cpp line-numbers
struct Tree {
  ll top, d, wson, size, fa, id;
} tr[N];
ll cnt;
#define tx tr[x].top
#define ty tr[y].top
void DFS(ll u, ll fa) {
  tr[u].size = 1;
  for (int i = head[u]; ~i; i = edge[i].next) {
    ll v = edge[i].to;
    if (v == fa) continue;
    tr[u].fa = fa;
    tr[v].d = tr[u].d + 1;
    DFS(v, u);
    tr[u].size += tr[v].size;
    if (tr[v].size > tr[tr[u].wson].size) tr[u].wson = v;
  }
}
void src(ll u, ll tp) {
  tr[u].top = tp;
  tr[u].id = ++cnt;
  if (tr[u].wson) {
    src(tr[u].wson, tp);
    for (int i = head[u]; ~i; i = edge[i].next) {
      ll v = edge[i].to;
      if (v == tr[u].fa) continue;
      if (v == tr[u].wson) continue;
      src(v, v);
    }
  }
}
```
:::

### Step3：离线问题

因为他的问题和建图是一致的，所以可以先把建图离线下来，进行树链剖分以后进行挨个求解：

:::info[代码]

离线结构体

```cpp line-numbers
struct qwq {
  ll x, y;
} q[N];
```
输入（建图、存问题）
```cpp line-numbers
for (int i = 1; i < n; i++) {
    cin >> x >> y;
    q[i].x = x;
    q[i].y = y;
    add_(x, y);
  }
```
查询
```cpp line-numbers
for (int i = 1; i < n; i++) {
    cout << query(q[i].x, q[i].y) << '\n';
  }
```
:::

### Step4：区间推平+查询解决

这就是珂朵莉树了，初始化的时候可以每个节点开一个块，然后对于每次查询：将这条链上链顶到当前节点的数全部进行区间推平 `assign` 操作。

我们可以直接使用树状数组，**对于每次询问**求一遍逆序对。注意到我们的树链是多个连续的区间，因此我们可以先给它割下来，压到一个 `vector` 里，然后对这个 `vector` 求逆序对。

现在的难点就在于：如何正确的处理珂朵莉树上的逆序对。其实很简单，只需要对每一块的逆序对个数乘这个区间上的长度就行了。

:::warning[注意点1]{open}

对于求逆序对的过程，若我们的树状数组进行清空时用 `memset` 或者每次开一个新的树状数组会超时，因此开一个数组记录存起来的数。
:::

:::warning[注意点2]{open}

树链剖分是从下往上剖的，也就是说会先经过深度较大的点在经过深度小的点，比如路径 $1 \to 2 \to 3$，分解顺序是：

- 先得到链 [3]（假设3是链尾）

- 然后得到链 [1, 2]（链顶是1）

那么这样我们求的逆序对就是错误的：

- 先处理节点3：此时树状数组为空，无法统计逆序对


- 然后处理节点2：只能与节点3比较（但节点3在路径上实际在节点2之后）

- 最后处理节点1：只能与节点2、3比较

因此就给原数列 `reserve` 一下就好了。
:::

:::warning[注意点3]{open}
题目要求求严格大于的顺序对数量，也就是说在求逆序对时需要求 `sum(x-1)`。
:::

这一部分的代码直接看下面吧，还是蛮复杂的，注释写满了。

## 参考代码

```cpp line-numbers
// Problem: P14365 [JOISC 2018] 高速公路建设 / Construction of Highway
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P14365
// Memory Limit: 256 MB
// Time Limit: 1000 ms
// Author: HoLuc1078
//
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
#define ll long long
#define inf 0x3f3f3f3f
#define mem(a, b) memset(a, b, sizeof a)
#define M (N * 2)
using namespace std;
const int N = 1e5 + 10;
ll n, m;
ll a[N], b[N];
ll ans;
struct qwq {
  ll x, y;
} q[N];
// 问题离线

struct Node {
  ll to, next, w;
} edge[N << 1];
ll head[N], tot, col[N];
void add(ll x, ll y) {
  edge[tot].to = y;
  edge[tot].next = head[x];
  head[x] = tot++;
}
void add_(ll x, ll y) {
  add(x, y);
  add(y, x);
}
void init() {
  tot = 0;
  mem(head, -1);
}
// 建图

struct BIT {
  ll tree[N];
  ll lowbit(ll x) { return (x & -x); }
  void add(ll x, ll k) {
    while (x <= m) {
      tree[x] += k;
      x += lowbit(x);
    }
  }
  ll sum(ll x) {
    ll ans = 0;
    while (x) {
      ans += tree[x];
      x -= lowbit(x);
    }
    return ans;
  }
} sm;
// 树状数组：求逆序对用

struct ODT {
  struct Node {
    ll l, r;
    mutable ll v;
    Node(ll l, ll r = 0, ll v = 0) : l(l), r(r), v(v) {}
    bool operator<(const Node &a) const { return l < a.l; }
  };
  set<Node> s;
  auto split(ll pos) {
    auto it = s.lower_bound(Node(pos));
    if (it != s.end() && it->l == pos) {
      return it;
    }
    it--;
    if (it->r < pos) return s.end();
    ll l = it->l;
    ll r = it->r;
    ll v = it->v;
    s.erase(it);
    s.insert(Node(l, pos - 1, v));
    return s.insert(Node(pos, r, v)).first;
  }
  void assign(ll l, ll r, ll x) {
    auto itr = split(r + 1), itl = split(l);
    s.erase(itl, itr);
    s.insert(Node(l, r, x));
  }
} c;
// 珂朵莉树：维护区间推平

struct Tree {
  ll top, d, wson, size, fa, id;
} tr[N];
ll cnt;
#define tx tr[x].top
#define ty tr[y].top
void DFS(ll u, ll fa) {
  tr[u].size = 1;
  for (int i = head[u]; ~i; i = edge[i].next) {
    ll v = edge[i].to;
    if (v == fa) continue;
    tr[u].fa = fa;
    tr[v].d = tr[u].d + 1;
    DFS(v, u);
    tr[u].size += tr[v].size;
    if (tr[v].size > tr[tr[u].wson].size) tr[u].wson = v;
  }
}
void src(ll u, ll tp) {
  tr[u].top = tp;
  tr[u].id = ++cnt;
  if (tr[u].wson) {
    src(tr[u].wson, tp);
    for (int i = head[u]; ~i; i = edge[i].next) {
      ll v = edge[i].to;
      if (v == tr[u].fa) continue;
      if (v == tr[u].wson) continue;
      src(v, v);
    }
  }
}
// 树链剖分

inline void lis() {
  sort(b + 1, b + n + 1);
  ll p = unique(b + 1, b + n + 1) - b - 1;
  for (int i = 1; i <= n; i++) {
    ll pos = lower_bound(b + 1, b + p + 1, a[i]) - b;
    a[i] = p - pos + 1;
  }
  m = p;
}
// 离散化

//--------------------问题核心--------------------
ll query(
    ll x,
    ll y) {  // 查询从根节点到x路径上的逆序对数量，并将路径上所有节点的值更新为y节点的值
  ll ans = 0;
  // 存储路径分解后的链区间
  vector<pair<ll, ll>> t;
  vector<pair<ll, ll>> g;

  // 树链剖分：将x到根节点的路径分解为多条链
  while (x) {
    g.push_back({tr[tx].id, tr[x].id});
    x = tr[tx].fa;
  }
  // 关键：反转链的顺序，确保从根节点到x的顺序处理
  // 因为上面的循环是从x向上到根，得到的是逆序
  reverse(g.begin(), g.end());

  for (int i = 0; i < g.size(); i++) {
    ll l = g[i].first, r = g[i].second;  // 当前链的DFS序区间
    auto itr = c.split(r + 1), itl = c.split(l);
    // ODT的遍历
    for (auto it = itl; it != itr; it++) {
      ll len = (it->r - it->l + 1);  // 当前区间的长度
      // 计算逆序对：当前区间值之前有多少比它小的值
      // sm.sum(it->v - 1) 返回严格小于当前值的数量
      ans += sm.sum(it->v - 1) * len;
      // 将当前区间的值加入树状数组，用于后续逆序对处理
      // 这边因为整个区间一共有 len 个数，所以要加 len 次
      sm.add(it->v, len);
      // 记录当前操作，用于后续清空树状数组
      t.push_back({it->v, len});
    }
  }

  // 清空树状数组：撤销之前的所有add操作
  // 因为树状数组是全局的，需要为下一次查询做准备
  for (int i = 0; i < t.size(); i++) {
    sm.add(t[i].first, -t[i].second);
  }

  // 更新路径上所有节点的值为y节点的值
  for (int i = 0; i < g.size(); i++) {
    // 使用珂朵莉树的assign操作将整条链推平为y节点的值
    c.assign(g[i].first, g[i].second, a[y]);
  }

  return ans;
}
//------------------------------------------------

ll x, y;
int main() {
  ios::sync_with_stdio(false);
  cin.tie(NULL), cout.tie(NULL);
  init();
  cin >> n;
  for (int i = 1; i <= n; i++) {
    cin >> a[i];
    b[i] = a[i];
  }
  lis();
  for (int i = 1; i < n; i++) {
    cin >> x >> y;
    q[i].x = x;
    q[i].y = y;
    add_(x, y);
  }
  DFS(1, 0);
  src(1, 1);

  for (int i = 1; i <= n; i++) {
    c.s.insert(ODT::Node(tr[i].id, tr[i].id,
                         a[i]));  // 初始化ODT，每个节点赋值为自己的点权
    // 注意这里一定要用剖分后的id，而不是原本的下标
  }

  for (int i = 1; i < n; i++) {
    cout << query(q[i].x, q[i].y) << '\n';
  }
  return 0;
}
```

## 特别感谢

感谢 @[wsdyz2010](https://www.luogu.com.cn/user/575302) 被我诈骗半天以后终于发现我逆序对顺序对写反了（尴尬）,在这里予以感谢 & 致歉。
