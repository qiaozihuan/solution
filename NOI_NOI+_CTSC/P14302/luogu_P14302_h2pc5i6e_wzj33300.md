upd：现在的情况是被卡了，但是在改时限之前确实波动过去了一发（最大点小于 4s）[submission](https://www.luogu.com.cn/record/243614769)

怎么能少了 LCT/fn/fn/fn。

看到连边想到 LCT，维护信息是简单的，时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$，但是会被卡常。

这里教教怎么卡常，按照个人感觉的实用程度排序：

1. 用并查集来维护连通性，而不是使用巨慢的 `findroot`；

1. 把一个点的信息用结构体写在一起，而不是分多个数组；

1. 给函数写上 `inline`；
  
1. 信息合并不要分开两次来合并，用一次合并把左右儿子和自己合并在一起；

1. 让 `access` 操作返回根节点所在 Splay 的根， `makeroot` 时直接对这个点 reverse，查答案时也直接问这个点（注意 link 时还是要再 splay 一次的）。

:::info[code]
删掉了板子的部分，还是比较短的。

[submission](https://www.luogu.com.cn/record/243410960)

```cpp
uint64_t sd;
inline uint64_t rnd() {
  sd ^= sd << 13, sd ^= sd >> 7;
  return sd ^= sd << 17;
}
inline uint64_t splitmix64(uint64_t x) {
  x += 0x9e3779b97f4a7c15;
  x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
  x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
  return x ^ (x >> 31);
}

constexpr int N = 3e6 + 5;

int n, m;
struct Node {
  ll sum, ans, la, ra;
  Node() = default;
  inline Node(int x) : ans(x), la(x), ra(x) {}
  inline friend void unite(const Node& x, const int v, const Node& y, Node& res) {
    res.sum = x.sum + v + y.sum;
    res.ans = max({x.ans, x.ra + v + y.la, y.ans});
    res.la = max(x.la, x.sum + v + y.la);
    res.ra = max(x.ra + v + y.sum, y.ra);
  }
  inline void reverse() { swap(la, ra); }
};
struct node {
  Node v;
  int fa, ch[2], val;
  bool rev;
} t[N];
inline bool nroot(int u) {
  int f = t[u].fa;
  return t[f].ch[0] == u || t[f].ch[1] == u;
}
inline bool son(int u) { return t[t[u].fa].ch[1] == u; }
inline void reverse(int u) { swap(t[u].ch[0], t[u].ch[1]), t[u].v.reverse(), t[u].rev ^= 1; }
inline void push(int u) {
  if (t[u].rev) {
    if (t[u].ch[0]) reverse(t[u].ch[0]);
    if (t[u].ch[1]) reverse(t[u].ch[1]);
    t[u].rev = 0;
  }
}
inline void pull(int u) {
  unite(t[t[u].ch[0]].v, t[u].val, t[t[u].ch[1]].v, t[u].v);
}
inline void pushall(int u) {
  if (nroot(u)) pushall(t[u].fa);
  push(u);
}
inline void rotate(int x) {
  int y = t[x].fa, z = t[y].fa, d = son(x), w = t[x].ch[!d];
  if (nroot(y)) t[z].ch[son(y)] = x;
  t[y].ch[d] = w, t[x].ch[!d] = y;
  if (w) t[w].fa = y;
  t[y].fa = x, t[x].fa = z, pull(y);
}
inline void splay(int x) {
  pushall(x);
  for (int y; y = t[x].fa, nroot(x); rotate(x))
    if (nroot(y)) rotate(son(x) == son(y) ? y : x);
  pull(x);
}
inline int access(int x) {
  int y = 0;
  for (; x; x = t[y = x].fa) splay(x), t[x].ch[1] = y, pull(x);
  return y;
}
inline void makeroot(int x) { reverse(access(x)); }

namespace dsu {
int fa[N], siz[N];
int get(int x) {
  return fa[x] == x ? x : fa[x] = get(fa[x]);
}
inline bool unite(int x, int y) {
  x = get(x), y = get(y);
  if (x == y) return true;
  if (siz[x] > siz[y]) swap(x, y);
  fa[x] = y, siz[y] += siz[x];
  return false;
}
};  // namespace dsu

inline ll query(int x, int y) {
  return makeroot(x), t[access(y)].v.ans;
}
inline void unite(int x, int y) {
  makeroot(x), splay(x), t[x].fa = y;
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(0);

  cin >> n >> m >> sd, sd = splitmix64(sd), t[0].v.ans = -BIG;
  for (int i = 1; i <= n; ++i) t[i].v = t[i].val = (uint32_t)rnd(), dsu::fa[i] = i, dsu::siz[i] = 1;
  while (m--) {
    int u = rnd() % n + 1, v = rnd() % n + 1;
    if (dsu::unite(u, v))
      sd ^= query(u, v);
    else
      unite(u, v);
  }
  cout << sd << endl;

  return 0;
}
```
:::
