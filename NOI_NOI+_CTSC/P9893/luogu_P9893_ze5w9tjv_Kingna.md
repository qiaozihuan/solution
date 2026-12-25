注意到枚举最大值，然后让最小值尽量接近最大值。

若当前枚举的最大值为 $x$，定义 $f_i$ 表示前 $i$ 个士兵的最大的最小值。则有 $f_i=\max\{\min\{f_{i-1},a_i\},\min\{f_{i-2},a_i+a_{i-1}\}\}$。其中若 $a_i>x$ 则将其变为 $-\infin$，若 $a_i+a_{i-1}>x$ 则将其变为 $-\infin$。

注意到我们可以将其写成 $\min-\max$ 矩阵形式：

$$
[f_{i-2},f_{i-1}]\times 
\begin{bmatrix} 
-\infin&a_i+a_{i-1}
\\\infin&a_i
\\
\end{bmatrix}
=[f_{i-1},f_i]$$

然后你发现每个点 $i$ 都存储了一个矩阵，最终答案就是这些矩阵相乘。随着我们枚举的最大值逐渐增大，矩阵中有些数会从 $-\infin$ 变成 $a_i$ 或 $a_i+a_{i-1}$。直接从小到大枚举依次加数，需要实现单点修改区间查询。

实现需要注意 $i\leq 2$ 时的边界问题。

::::info[代码]
```
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)

const int N = 2e5 + 5, INF = 1e15;

int T, n, a[N], tot;

struct gg {
  int val, op, id;
}ed[N * 2];

struct tt {
  int l, r;
  int mat[2][2];
}tree[N * 4];

void push_up(int p) {
  _for(i, 0, 1) _for(j, 0, 1) tree[p].mat[i][j] = -INF;
  _for(i, 0, 1) _for(j, 0, 1) _for(k, 0, 1) {
    tree[p].mat[i][j] = max(tree[p].mat[i][j], min(tree[p << 1].mat[i][k], tree[p << 1 | 1].mat[k][j]));
  }
}

int tmp[2][2], c[2][2], b[2][2];

void mul(auto a, auto b) {
  _for(i, 0, 1) _for(j, 0, 1) tmp[i][j] = -INF;
  _for(i, 0, 1) _for(j, 0, 1) _for(k, 0, 1) {
    tmp[i][j] = max(tmp[i][j], min(a[i][k], b[k][j]));
  }
} 

void build(int p, int l, int r) {
  if(l>r)return;
  tree[p].l = l, tree[p].r = r; 
  if (l == r) {
    tree[p].mat[0][0] = -INF; tree[p].mat[0][1] = -INF;
    tree[p].mat[1][0] = INF; tree[p].mat[1][1] = -INF;
    return;
  }
  int mid = (l + r) >> 1;
  build(p << 1, l, mid);
  build(p << 1 | 1, mid + 1, r);
  push_up(p);
}

void modify(int p, int x, int op, int val) {
  if (tree[p].l == tree[p].r) {
    if (op == 1) tree[p].mat[1][1] = val;
    else tree[p].mat[0][1] = val;
    return;
  }
  int mid = (tree[p].l + tree[p].r) >> 1;
  if (x <= mid) modify(p << 1, x, op, val);
  else modify(p << 1 | 1, x, op, val);
  push_up(p);
}

struct edge {
  int a, b, c, d;
};

edge query(int p, int l, int r) {
  if (l > r) return {-INF - 4,-1,-1,-1};
  if (l > tree[p].r || r < tree[p].l) return {-INF - 4, -1, -1, -1};
  if (l <= tree[p].l && tree[p].r <= r) return {tree[p].mat[0][0], tree[p].mat[0][1], tree[p].mat[1][0], tree[p].mat[1][1]};
  int mid = (tree[p].l + tree[p].r) >> 1;
  edge x = query(p << 1, l, r), y = query(p << 1 | 1, l, r);
  if (x.a == -INF - 4) return y;
  if (y.a == -INF - 4) return x;
  b[0][0] = x.a; b[0][1] = x.b; b[1][0] = x.c; b[1][1] = x.d;
  c[0][0] = y.a; c[0][1] = y.b; c[1][0] = y.c; c[1][1] = y.d;
  _for(i, 0, 1) _for(j, 0, 1) tmp[i][j] = -INF;
  _for(i, 0, 1) _for(j, 0, 1) _for(k, 0, 1) tmp[i][j] = max(tmp[i][j], min(b[i][k], c[k][j]));
  return {tmp[0][0], tmp[0][1], tmp[1][0], tmp[1][1]};
}

int ff[N * 2];

int calc() {
  _for(i, 0, n) ff[i] = -INF; 
  ff[0] = INF;
  ff[1] = a[1];
  _for(i, 2, n) {
    int t1 = a[i], t2 = a[i - 1] + a[i];
    if (t1 > a[1]) t1 = -INF;
    if (t2 > a[1]) t2 = -INF;
    ff[i] = max(min(ff[i - 1], t1), min(ff[i - 2], t2));
  }
  return ff[n];
}

int read() {
  char c = ' ';
  int f = 1, x = 0;
  while (c < '0' || c > '9') {
    if (c == '-') f = -1;
    c = getchar();
  } 
  while (c >= '0' && c <= '9') {
    x = x * 10 + c - '0';
    c = getchar();
  }
  return x * f;
}

signed main() {
//  freopen("3.in", "r", stdin);
//  freopen("3.out", "w", stdout);
  cin >> T;
  while (T--) {
    cin >> n;
    _for(i, 1, n) a[i] = read();
    tot = 0;
    _for(i, 2, n) ed[++tot] = {a[i], 1, i};
    _for(i, 1, n - 1) ed[++tot] = {a[i] + a[i + 1], 2, i + 1};
    build(1, 2, n);
    if (n <= 2) {
      puts("0");
      continue;
    }
    sort(ed + 1, ed + tot + 1, [](gg x, gg y) {
      return x.val < y.val;
    });
    int res = INF;
    _for(i, 1, tot) {
      modify(1, ed[i].id, ed[i].op, ed[i].val);
      if (a[1] <= ed[i].val) {
        edge yyy = query(1, 2, 2);
        modify(1, 2, 0, -INF);
        _for(j, 0, 1) _for(k, 0, 1) b[j][k] = tree[1].mat[j][k];
        c[0][0] = INF; c[0][1] = a[1]; c[1][1] = -INF; c[1][0] = -INF;
        mul(c,  b);
        modify(1, 2, 0, yyy.b);
        res = min(res, ed[i].val - tmp[0][1]); 
      }
      if (a[1] + a[2] <= ed[i].val) {
        edge yyy = query(1, 3, 3);
        modify(1, 3, 0, -INF);
        edge xx = query(1, 3, n);
        b[0][0] = xx.a; b[0][1] = xx.b; b[1][0] = xx.c; b[1][1] = xx.d;
        c[0][0] = INF; c[0][1] = a[1] + a[2]; c[1][1] = -INF; c[1][0] = -INF;
        mul(c,  b);
        res = min(res, ed[i].val - tmp[0][1]); 
        modify(1, 3, 0, yyy.b);
      }
    }
    cout << min(res, a[1] - calc()) << '\n';
  }
}
/*
2
6
1 1 4 5 1 4
6
1 9 1 9 8 10
*/
::::
