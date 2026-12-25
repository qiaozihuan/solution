题意很简单，自己看即可。

# 解法

以下所示解法为我在【数据删除】的某一节课上口胡的算法。

考虑把修改离线，然后对于每一种救济粮单独统计（清空时撤销即可，不会影响答案）。容易注意到这里这个题就变成了树剖加区间历史最值。所以直接搞就可以了。

具体方法如下：

把普通矩阵乘法的 $+$ 变成 $\max$，$\times$ 变成 $+$，这样我们得到了一个新型的矩阵乘法。

在叶子节点上存储 $\begin{bmatrix}s & h\end{bmatrix}$ 表示当前值是 $s$，历史最大值是 $h$，然后区间加 $v$ 我们这样处理：

$$
\begin{bmatrix}s & h\end{bmatrix} \begin{bmatrix}v & v \\ -\infty & 0\end{bmatrix} = \begin{bmatrix}s + v & \max(h, s + v)\end{bmatrix}
$$

实现即可。

# 实现

比鸭棋长，但是并不难调。

::::success[code]
```cpp
#include <bits/stdc++.h>
#define int ll
#define popc __builtin_popcountll
#define ctz __builtin_ctzll
#define ldouble long double
//#define DEBUG
using namespace std;
using ll = long long;

// BEGIN CORE PART

struct mint {
  int x, v;
  
  bool operator>(const mint &b) const {return x == b.x? v < b.v : x > b.x;}
  bool operator<(const mint &b) const {return x == b.x? v > b.v : x < b.x;}
  
  mint operator +(mint b) {return {x + b.x, max(v, b.v)};}
};

struct node {
  mint s, h;
};

struct nodee {
  mint x[2][2];
  
  nodee() : x() {memset(x, 0, sizeof(x));}
  
  mint* operator [](int a) {return x[a];}
  
  nodee operator *(nodee b) {
    nodee res;
    res[0][0] = res[0][1] = res[1][0] = res[1][1] = {-100000000, 0};
    for(int i = 0; i < 2; i++) {
      for(int j = 0; j < 2; j++) {
        for(int k = 0; k < 2; k++) {
          res[i][j] = max(res[i][j], x[i][k] + b[k][j]);
        }
      }
    }
    return res;
  }
};

node meld(node a, nodee b) {
  return {max(a.s + b[0][0], a.h + b[1][0]), max(a.s + b[0][1], a.h + b[1][1])};
}

nodee addv(int v, int x) {
  nodee res;
  res[0][0] = res[0][1] = {v, x};
  res[1][0] = {-1000000000, 0};
  return res;
}

// END CORE PART

int n, m;
int tmp[400040], ans[400040];
int dfn[400040], dep[400040], top[400040], sb[400040], fa[400040], dcnt;
vector<int> to[400040];
node d[400040];
nodee t[400040];

// BEGIN SEGTREE PART

void pushdn(int id) {
  t[id * 2] = t[id * 2] * t[id];
  t[id * 2 + 1] = t[id * 2 + 1] * t[id];
  t[id][0][0] = t[id][1][1] = {0, 0};
  t[id][0][1] = t[id][1][0] = {-100000000, 0};
}

void build(int id = 1, int l = 1, int r = n) {
  t[id][0][0] = t[id][1][1] = {0, 0};
  t[id][0][1] = t[id][1][0] = {-100000000, 0};
  if(l == r) {
    return ;
  }
  int mid = (l + r) >> 1;
  build(id * 2, l, mid);
  build(id * 2 + 1, mid + 1, r);
}

void _add(int ml, int mr, nodee v, int id = 1, int l = 1, int r = n) {
  //cout << ml << ' ' << mr << ' ' << id << ' ' << l << ' ' << r << '\n';
  if(r < ml || mr < l) return ;
  if(ml <= l && r <= mr) {
    /*
    cout << id << '\n';
    for(int i = 0; i < 2; i++) {
      for(int j = 0; j < 2; j++) cout << t[id][i][j].x << ',' << t[id][i][j].v << ' ';
      cout << '\n';
    }
    //*/
    t[id] = t[id] * v;
    /*
    cout << "-------\n";
    for(int i = 0; i < 2; i++) {
      for(int j = 0; j < 2; j++) cout << t[id][i][j].x << ',' << t[id][i][j].v << ' ';
      cout << '\n';
    }
    cout << "-------\n";
    for(int i = 0; i < 2; i++) {
      for(int j = 0; j < 2; j++) cout << v[i][j].x << ',' << v[i][j].v << ' ';
      cout << '\n';
    }
    //*/
    return ;
  }
  pushdn(id);
  int mid = (l + r) >> 1;
  _add(ml, mr, v, id * 2, l, mid);
  _add(ml, mr, v, id * 2 + 1, mid + 1, r);
}
void modify(int l, int r, int v, int x) {_add(l, r, addv(v, x));}

void push(int id = 1, int l = 1, int r = n) {
  if(l == r) {
    d[id] = meld(d[id], t[id]);
    tmp[l] = d[id].h.v;
    /*
    if(l == 1) {
      cout << d[id].s.x << ' ' << d[id].s.v << ' ' << d[id].h.x << ' ' << d[id].h.v << '\n';
      for(int i = 0; i < 2; i++) {
        for(int j = 0; j < 2; j++) cout << t[id][i][j].x << ',' << t[id][i][j].v << ' ';
        cout << '\n';
      }
    }
    //*/
    return ;
  }
  pushdn(id);
  int mid = (l + r) >> 1;
  push(id * 2, l, mid);
  push(id * 2 + 1, mid + 1, r);
}

// END SEGTREE PART

// BEGIN DIVISION PART

void DFS1(int x, int pa) {
  dep[x] = dep[pa] + 1, sb[x] = 1, fa[x] = pa;
  for(auto i : to[x]) {
    if(i != pa) {
      DFS1(i, x);
      sb[x] += sb[i];
    }
  }
}

void DFS2(int x, int pa) {
  dfn[x] = ++dcnt;
  if(!pa) top[x] = x;
  int hs = 0;
  for(auto i : to[x]) {
    if(i != pa && sb[i] > sb[hs]) hs = i;
  }
  if(hs) {
    top[hs] = top[x];
    DFS2(hs, x);
  }
  for(auto i : to[x]) {
    if(i != pa && i != hs) {
      top[i] = i;
      DFS2(i, x);
    }
  }
}

void add(int a, int b, int v, int x) {
  for(; top[a] != top[b]; ) {
    if(dep[top[a]] > dep[top[b]]) {
      //cout << a << ' ' << top[a] << ' ' << dfn[a] << ' ' << dfn[top[a]] << '\n';
      modify(dfn[top[a]], dfn[a], v, x);
      a = fa[top[a]];
    }else {
      //cout << b << ' ' << top[b] << ' ' << dfn[b] << ' ' << dfn[top[b]] << '\n';
      modify(dfn[top[b]], dfn[b], v, x);
      b = fa[top[b]];
    }
  }
  if(dep[a] > dep[b]) swap(a, b);
  modify(dfn[a], dfn[b], v, x);
}

// END DIVISION PART

struct qqq {
  int x, y, z;
  
  bool operator <(const qqq &b) const {return z < b.z;}
}qry[100010];

signed main() {
#ifndef DEBUG
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
#endif
  /*
  nodee tt;
  tt[0][0] = tt[1][1] = {0, 0};
  tt[0][1] = tt[1][0] = {-100000000, 0};
  nodee ttt = tt * tt;
  for(int i = 0; i < 2; i++) {
    for(int j = 0; j < 2; j++) cout << ttt[i][j].x << ',' << ttt[i][j].v << ' ';
    cout << '\n';
  }
  //*/
  cin >> n >> m;
  for(int i = 1; i < n; i++) {
    int u = 0, v = 0;
    cin >> u >> v;
    to[u].push_back(v);
    to[v].push_back(u);
  }
  
  build();
  DFS1(1, 0);
  DFS2(1, 0);
  
  //for(int i = 1; i <= n; i++) cout << dfn[i] << ' ';
  //cout << '\n';
  
  for(int i = 1; i <= m; i++) cin >> qry[i].x >> qry[i].y >> qry[i].z;
  sort(qry + 1, qry + m + 1);
  for(int i = 1, j = 1; i <= 100000; i++) {
    int lj = j;
    for(; j <= m && qry[j].z == i; j++) add(qry[j].x, qry[j].y, 1, qry[j].z);
    for(; lj < j; lj++) add(qry[lj].x, qry[lj].y, -1, qry[lj].z);
    //push();
    //for(int i = 1; i <= n; i++) cout << (ans[i] = tmp[dfn[i]]) << '\n';
    //if(i == 2) break;
  }
  
  push();
  for(int i = 1; i <= n; i++) cout << (ans[i] = tmp[dfn[i]]) << '\n';
  return 0;
}
```
::::
