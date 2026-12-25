这篇文章想给写矩阵做法的人一个代码参考。这道题下两篇矩阵题解只有一篇有代码，并且可读性不算强，我自认为自己写得还算清晰。

跳过非重点，这里 [这篇文章写得很好了](https://www.luogu.com.cn/blog/_post/545411)（他矩阵的行列定义和这篇用的似乎是反的）。在每个线段树节点上维护 $\begin{bmatrix} a \\ b \\ 0\end{bmatrix}$ 表示当前区间最大值为 $a$，历史最大值为 $b$。矩阵乘法定义为 $c_{i, j} = \max\{a_{i, k} + b_{k, j}\}$，则可以用

$$
\begin{bmatrix} 
-\infty & -\infty & k \\ 
-\infty & 0 & k\\
-\infty & -\infty & 0
\end{bmatrix}
\begin{bmatrix}
a \\ b \\ 0
\end{bmatrix} 
=
\begin{bmatrix}
k \\ \max\{b, k\} \\ 0
\end{bmatrix}
$$

$$
\begin{bmatrix} 
k & -\infty & -\infty \\ 
k & 0 & -\infty\\
-\infty & -\infty & 0
\end{bmatrix}
\begin{bmatrix}
a \\ b \\ 0
\end{bmatrix} 
= 
\begin{bmatrix}
a + k \\ \max\{b, a + k\} \\ 0
\end{bmatrix} 
$$

描述操作。因此可以用矩阵更新答案，这是具有结合律的，进而可以用线段树懒标记维护。

矩阵可以用于推导，但不方便于运算。只维护不是常数的位置，其实只有 $4$ 个。

封装：

- 向量与矩阵分开封装，向量维护两个值，矩阵维护四个位置。
- 重定义向量加法、矩阵乘法、矩阵乘向量。
- 初始化：主对角线为 $0$，其余位置为 $- \infty$。

注意：

- 操作是左乘，新操作要乘在旧操作左边。

一个卡了我挺久的细节是赋值矩阵的左上角是 $-\infty$ 而不是初始化时的 $0$。

到这里，就可以用区间加区间 $\max$ 的线段树维护这一套代数系统。

```cpp
#include <bits/stdc++.h>

const int M = 1e5 + 5;

using LL = long long;

const LL inf = 1e14;

struct vec {
  LL x11, x21;
  // x31 = 0
  vec() {
    x11 = x21 = -inf;
  }
  vec(LL a, LL b) { x11 = a, x21 = b; }
  vec operator + (const vec &t) const {
    return { std::max(x11, t.x11), std::max(x21, t.x21) };
  }
} s[M << 2];

struct matrix {
  LL x11, x13, x21, x23;
  // x12 = x31 = x32 = x23 = -inf, x22 = x33 = 0
  // 带 -inf 的项不参与取 max，为 0 的项已经忽略
  matrix operator * (const matrix &t) const {
    matrix ans;
    ans.x11 = x11 + t.x11;
    ans.x13 = std::max(x11 + t.x13, x13);
    ans.x21 = std::max(x21 + t.x11, t.x21);
    ans.x23 = std::max({x21 + t.x13, t.x23, x23});
    return ans;
  }
  vec operator * (const vec &t) const {
    vec ans;
    ans.x11 = std::max(x11 + t.x11, x13);
    ans.x21 = std::max({x21 + t.x11, t.x21, x23});
    return ans;
  }
  matrix() {
    x11 = 0, x13 = x21 = x23 = -inf;
  }
} laz[M << 2];

// 以下不算重要

int n, a[M];

void pushdown(int o) {
  s[o << 1] = laz[o] * s[o << 1], laz[o << 1] = laz[o] * laz[o << 1];
  s[o << 1 | 1] = laz[o] * s[o << 1 | 1], laz[o << 1 | 1] = laz[o] * laz[o << 1 | 1];
  laz[o] = matrix();
}

void build(int o, int l, int r) {
  if (l == r) {
    s[o] = {a[l], a[l]};
    return ;
  }
  int mid = l + r >> 1;
  build(o << 1, l, mid), build(o << 1 | 1, mid + 1, r);
  s[o] = s[o << 1] + s[o << 1 | 1];
}

void mdf(int o, int l, int r, int x, int y, matrix &t) {
  if (x <= l && r <= y) {
    s[o] = t * s[o], laz[o] = t * laz[o];
    return ;
  }
  int mid = l + r >> 1; pushdown(o);
  if (x <= mid) mdf(o << 1, l, mid, x, y, t);
  if (y > mid) mdf(o << 1 | 1, mid + 1, r, x, y, t);
  s[o] = s[o << 1] + s[o << 1 | 1];
}

vec qry(int o, int l, int r, int x, int y) {
  if (x <= l && r <= y) return s[o];
  int mid = l + r >> 1;
  vec ans; pushdown(o);
  if (x <= mid) ans = ans + qry(o << 1, l, mid, x, y);
  if (y > mid) ans = ans + qry(o << 1 | 1, mid + 1, r, x, y);
  return ans; 
}

int main() {
  scanf("%d", &n);
  for (int i = 1; i <= n; i++)
    scanf("%d", &a[i]);
  build(1, 1, n);
  int m, l, r; scanf("%d", &m); while (m--) {
    char op; scanf(" %c %d %d", &op, &l, &r);
    if (op == 'Q') {
      printf("%lld\n", qry(1, 1, n, l, r).x11);
    } else if (op == 'A') {
      printf("%lld\n", qry(1, 1, n, l, r).x21);
    } else if (op == 'P') {
      matrix t; int k; scanf("%d", &k);
      t.x11 = t.x21 = k;
      mdf(1, 1, n, l, r, t);
    } else if (op == 'C') {
      matrix t; int k; scanf("%d", &k);
      t.x13 = t.x23 = k;
      t.x11 = -inf;
      mdf(1, 1, n, l, r, t);
    }
  }
}
```

用矩阵描述这些操作确实很有趣。它似乎是用代数推导直接发现了更强的代数性质（结合律），进而省略了对标记互相影响的讨论。

在哪里跌倒，就在哪里站起来。NOIp2022 T4，我来了。
