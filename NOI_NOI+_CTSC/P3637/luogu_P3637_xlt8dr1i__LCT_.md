哇是好好吃的 LCT。

首先，可以移项，得到：$x_b\equiv x_a-c\pmod K$，$x_a\equiv x_b+c\pmod K$。

这个时候，我们可以抽象为图上的一条边，从 $a\to b$ 的边权为 $-c$，从 $b\to a$ 的边权为 $c$。那么就有很好的性质：不出现多余和矛盾的条件，保证了这是一棵森林。

现在我们需要支持这个东西：动态加边删边，求两点之间边权和，显然是经典 LCT 问题，对于每一条边，建立一个虚点。不过呢，有一个问题，就是边走两个方向会有不同的边权，这咋搞。

其实并不困难，我们认为 LCT 上，当 $u$ 为根的时候，表示的边权都是父亲到儿子方向边的边权。每一次查询的时候，把 $a$ 点转到根，那么只需要查询 $a\to b$ 路径边权和就可以了。

具体的，如何修改这个东西？其实非常容易，换根的时候即翻转左右子树，也翻转全局正负性就可以了。自己画一棵树手摸一下可能便于理解一些。

于是就可以写代码了，空间 $O(n)$，时间 $O(n\log n)$。注意不存在边的时候不要直接走 cut，因为会断 $0$ 和一个点的边，然后你就会发现你在反复把 $0$ 往上转然后卡死。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for(int i = (l); i <= (r); i ++ )
#define per(i, l, r) for(int i = (l); i >= (r); i -- )
#define endl '\n'
using namespace std;

const int N = 3e5 + 5;
int n, m, k, q, tot;
map<pair<int, int>, int> mp;

struct LCT {
  #define lc(x) t[x].ch[0]
  #define rc(x) t[x].ch[1]
  struct Node { int ch[2], fa, lazy, sum, val; } t[N];
  
  bool type(int x) { return rc(t[x].fa) == x; }
  bool isroot(int x) { return t[t[x].fa].ch[type(x)] != x; }
  void pushup(int x) { t[x].sum = t[lc(x)].sum + t[rc(x)].sum + t[x].val; }

  void rotate(int x) {
    int f = t[x].fa, g = t[f].fa;
    bool ws = type(x);
    int b = t[x].ch[ws ^ 1];
    if(!isroot(f)) t[g].ch[type(f)] = x;
    t[x].ch[ws ^ 1] = f;
    t[f].ch[ws] = b;
    t[x].fa = g;
    t[f].fa = x;
    t[b].fa = f;
    pushup(f);
    pushup(x);
  }

  void push_down(int x) {
    if(t[x].lazy) {
      swap(lc(x), rc(x));
      t[lc(x)].sum = -t[lc(x)].sum;
      t[rc(x)].sum = -t[rc(x)].sum;
      t[lc(x)].val = -t[lc(x)].val;
      t[rc(x)].val = -t[rc(x)].val;
      if(lc(x)) t[lc(x)].lazy ^= 1;
      if(rc(x)) t[rc(x)].lazy ^= 1;
      t[x].lazy = 0;
    }
  }
  void pushall(int x) {
    stack<int> st;
    while(!isroot(x)) st.push(x), x = t[x].fa;
    push_down(x);
    while(!st.empty()) push_down(st.top()), st.pop();
  }

  void splay(int x) {
    pushall(x);
    while(!isroot(x)) {
      int f = t[x].fa;
      if(!isroot(f)) rotate(type(f) == type(x) ? f : x);
      rotate(x);
    }
  }

  void access(int x) {
    for(int c = 0; x; c = x, x = t[x].fa) {
      splay(x);
      t[x].ch[1] = c;
      pushup(x);
    }
  }

  void makeroot(int x) {
    access(x);
    splay(x);
    t[x].lazy ^= 1;
    t[x].sum = -t[x].sum;
    t[x].val = -t[x].val;
  }

  void split(int x, int y) {
    makeroot(x);
    access(y);
    splay(y);
  }

  void link(int x, int y) {
    makeroot(x);
    t[x].fa = y;
  }

  void cut(int x, int y) {
    split(x, y);
    if(t[y].ch[0] != x || t[x].ch[1]) return;
    t[x].fa = t[y].ch[0] = 0;
    pushup(y);
  }

  int qsum(int x, int y) {
    split(x, y);
    return t[y].sum;
  }

  int findroot(int x) {
    access(x);
    splay(x);
    while(t[x].ch[0]) {
      x = t[x].ch[0];
      push_down(x);
    }
    splay(x);
    return x;
  }
} T;

int main() {
  cin.tie(0) -> sync_with_stdio(0);
  cin >> n >> m >> k >> q;
  tot = n;
  rep(i, 1, m) {
    int a, b, c;
    cin >> a >> b >> c;
    tot ++ ;
    T.t[tot].val = T.t[tot].sum = k - c;
    T.link(a, tot);
    T.link(tot, b);
    mp[{a, b}] = mp[{b, a}] = tot;
  }
  rep(i, 1, q) {
    int op, a, b, c;
    cin >> op;
    if(op == 1) {
      cin >> a >> b >> c;
      tot ++ ;
      T.t[tot].val = T.t[tot].sum = k - c;
      T.link(a, tot);
      T.link(tot, b);
      mp[{a, b}] = mp[{b, a}] = tot;
    } else if(op == 2) {
      cin >> a >> b;
      if(!mp.count({a, b})) continue;
      T.cut(mp[{a, b}], a);
      T.cut(mp[{a, b}], b);
    } else {
      cin >> a >> b >> c;
      if(T.findroot(a) != T.findroot(b)) cout << -1 << endl;
      else cout << (c + T.qsum(a, b) % k + k) % k << endl;
    }
  }
  return 0;
}
```
