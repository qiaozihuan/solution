> 好题要点赞。
>
> 以下有好多碎碎念。

考虑没有 `*` 的情况怎么做。暴力展开是错的，因为展开完指令的长度可以轻松达到指数级。

分析一下操作的性质。因为撞墙维持不动的特性，如果仅维护坐标变化量，这个东西既没有交换律也没有结合律，看起来我们只会暴力。

> 我们甚至不知道机器人的终点在哪里！

仔细思考，发现问题就在撞墙上面。也就是说，我们对于任意的初始坐标，是不知道机器人移动完去哪里的。

于是有一个简单粗暴的想法：维护初始坐标就完事了！

我们不再维护坐标变化量，而是维护一个 $\text{初始坐标}\rightarrow \text{结束坐标}$ 的映射。可以写成一个长宽均为 $nm$ 的布尔矩阵的形式。

容易发现在这个背景下 $\mathtt{L,R,U,D}$ 都可以写成一个矩阵的形式，操作有了结合律。

好了我们知道机器人去哪里了，对于中途经过的坐标也是好维护的。具体来说，我们同时维护一个长宽均为 $nm$ 的布尔矩阵，第 $i$ 行第 $j$ 列为 $1$ 当且仅当存在一种方案使得机器人从 $i$ 对应的坐标出发，中途经过 $j$。

容易发现这个拓展不影响操作的结合律。

然后用个矩阵快速幂（慢速幂？）就做完了没有 `*` 的情况。

---

如果你注意力良好，是可以观察到 `*` 在做什么的：从起点出发，按照一定的规则一直走，求能到达的终点集合——等价于求原图传递闭包！这时一个起点的终点变成一个点集了，但是我们并不依赖这个性质所以没关系。发现此时中途经过的点集也是好维护的，因此我们做完了这道题。

当然，如果你注意力糟糕，也可以求原矩阵的 $nm$ 次「或幂」；具体来说，暴力维护终点的做法就是让当前终点每次右乘原矩阵，然后令答案或上这个矩阵；这个东西可以倍增地做，然后中途点集的维护同理。

---

代码实现：布尔矩阵乘法可以压位做，复杂度 $O(\frac{n^3m^3|S|k}{w})$ 或者 $O(\frac{n^3m^3|S|(\log n + \log m + \log k)}{w})$，其中 $k=9$。

**Code（传递闭包）**
```cpp

using lll = __int128_t;

struct Mat {
  int n;
  lll v[128], u[128];
  Mat(int _n = 0) : n(_n) { memset(v, 0, sizeof(v)); }
  Mat operator*(const Mat &rhs) const {
    // ans[i][j] |= l[i][k] & r[k][j]
    Mat ans(n);
    copy(u, u + n, ans.u);
    For(i, 0, n - 1) For(k, 0, n - 1) if ((v[i] >> k) & 1) ans.v[i] |= rhs.v[k],
        ans.u[i] |= rhs.u[k];
    return ans;
  }
};

int n, m, dx[] = {0, 0, -1, 1}, dy[] = {-1, 1, 0, 0};
string G[11];
Mat L, R, U, D;
bool ok(int u, int v) {
  return (u >= 0 && u < n && v >= 0 && v < m && G[u][v] != '#');
}
int go(int u, int v, int dir) {
  int p = u + dx[dir], q = v + dy[dir];
  return ok(p, q) ? (p * m + q) : (u * m + v);
}
void init(Mat &x) {
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) x.v[i * m + j] =
      x.u[i * m + j] = lll(1) << (i * m + j);
}
// since y < 9, we can do it brutely.
il Mat qpow(Mat x, int y) {
  assert(y);
  Mat ans = x;
  For(i, 2, y) ans = ans * x;
  return ans;
}
il Mat floyd(Mat x) {
  // rep(k) rep(i) rep(j) f[i][j] |= f[i][k] & f[k][j]
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    x.v[i * m + j] |= lll(1) << (i * m + j);
    x.u[i * m + j] |= lll(1) << (i * m + j);
  }
  For(k, 0, x.n - 1) For(i, 0, x.n - 1) if (x.v[i] >> k & 1) {
    x.v[i] |= x.v[k];
    x.u[i] |= x.u[k];
  }
  return x;
}
Mat fetch(char c) {
  switch (c) {
  case 'L':
    return L;
  case 'R':
    return R;
  case 'U':
    return U;
  case 'D':
    return D;
  default:
    assert(0);
  }
}
bool get_cur_pos(const Mat &x) {
  For(i, 0, n - 1) For(j, 0, m - 1) if (x.v[0] >> (i * m + j) & 1) return cerr
      << i << ' ' << j << '\n',
      1;
  return 0;
}

il void Main() {
  cin >> n >> m;
  For(i, 0, n - 1) cin >> G[i];
  L.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    L.v[i * m + j] |= lll(1) << go(i, j, 0);
    L.u[i * m + j] = L.v[i * m + j] | lll(1) << (i * m + j);
  }
  R.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    R.v[i * m + j] |= lll(1) << go(i, j, 1);
    R.u[i * m + j] = R.v[i * m + j] | lll(1) << (i * m + j);
  }
  U.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    U.v[i * m + j] |= lll(1) << go(i, j, 2);
    U.u[i * m + j] = U.v[i * m + j] | lll(1) << (i * m + j);
  }
  D.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    D.v[i * m + j] |= lll(1) << go(i, j, 3);
    D.u[i * m + j] = D.v[i * m + j] | lll(1) << (i * m + j);
  }

  stack<Mat> st;
  string oper;
  cin >> oper;
  st.emplace(n * m), init(st.top());

  int __id = 0;

  for (char ch : oper) {
    __id++;
    if (ch == '(') {
      st.emplace(n * m);
      init(st.top());
    } else if (ch == ')') {
      continue;
    } else if (isdigit(ch)) {
      auto u = st.top();
      st.pop(), st.top() = st.top() * qpow(u, ch - '0');
    } else if (ch == '*') {
      auto u = st.top();
      st.pop(), st.top() = st.top() * floyd(u);
    } else {
      st.top() = st.top() * fetch(ch);
    }
  }

  assert(st.size() == 1);
  For(i, 0, n - 1) For(j, 0, m - 1) {
    if (!ok(i, j))
      cout << '#';
    else if (st.top().u[0] >> (i * m + j) & 1)
      cout << '+';
    else
      cout << '.';
    if (j == m - 1)
      cout << '\n';
  }
}
```

**Code(不用传递闭包)**
```cpp
struct Mat {
  int n;
  lll v[100], u[100];
  Mat(int _n = 0) : n(_n) { memset(v, 0, sizeof(v)); }
  Mat operator*(const Mat &rhs) const {
    // ans[i][j] |= l[i][k] & r[k][j]
    Mat ans(n);
    copy(u, u + n, ans.u);
    For(i, 0, n - 1) For(k, 0, n - 1) if ((v[i] >> k) & 1) ans.v[i] |= rhs.v[k],
        ans.u[i] |= rhs.u[k];
    return ans;
  }
  Mat &operator*=(const Mat &rhs) { return *this = *this * rhs; }
  Mat operator|(const Mat &rhs) const {
    Mat res = *this;
    For(i, 0, n - 1) res.v[i] = v[i] | rhs.v[i], res.u[i] = u[i] | rhs.u[i];
    return res;
  }
};

int n, m, dx[] = {0, 0, -1, 1}, dy[] = {-1, 1, 0, 0};
string G[11];
Mat L, R, U, D;
bool ok(int u, int v) {
  return (u >= 0 && u < n && v >= 0 && v < m && G[u][v] != '#');
}
int go(int u, int v, int dir) {
  int p = u + dx[dir], q = v + dy[dir];
  return ok(p, q) ? (p * m + q) : (u * m + v);
}
void init(Mat &x) {
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) x.v[i * m + j] =
      x.u[i * m + j] = lll(1) << (i * m + j);
}
// Since y < 9, we can do it brutely.
// However, here is the QUICK pow implementation.
il Mat qpow(Mat x, int y) {
  Mat ans(n * m);
  init(ans);
  while (y) {
    if (y & 1)
      ans *= x;
    x *= x, y >>= 1;
  }
  return ans;
}
// Furthermore, we CAN implement floyd by QPOW!
il Mat floyd(Mat x) {
  Mat ans(n * m);
  init(ans);
  int y = INT_MAX;
  while (y) {
    if (y & 1)
      ans = ans | ans * x;
    x = x | x * x, y >>= 1;
  }
  return ans;
}
Mat fetch(char c) {
  switch (c) {
  case 'L':
    return L;
  case 'R':
    return R;
  case 'U':
    return U;
  case 'D':
    return D;
  default:
    assert(0);
  }
}

il void Main() {
  cin >> n >> m;
  For(i, 0, n - 1) cin >> G[i];
  L.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    L.v[i * m + j] = lll(1) << go(i, j, 0);
    L.u[i * m + j] = L.v[i * m + j] | lll(1) << (i * m + j);
  }
  R.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    R.v[i * m + j] = lll(1) << go(i, j, 1);
    R.u[i * m + j] = R.v[i * m + j] | lll(1) << (i * m + j);
  }
  U.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    U.v[i * m + j] = lll(1) << go(i, j, 2);
    U.u[i * m + j] = U.v[i * m + j] | lll(1) << (i * m + j);
  }
  D.n = n * m;
  For(i, 0, n - 1) For(j, 0, m - 1) if (ok(i, j)) {
    D.v[i * m + j] = lll(1) << go(i, j, 3);
    D.u[i * m + j] = D.v[i * m + j] | lll(1) << (i * m + j);
  }

  stack<Mat> st;
  string oper;
  cin >> oper;
  st.emplace(n * m), init(st.top());

  int __id = 0;

  for (char ch : oper) {
    __id++;
    if (ch == '(') {
      st.emplace(n * m);
      init(st.top());
    } else if (ch == ')') {
      continue;
    } else if (isdigit(ch)) {
      auto u = st.top();
      st.pop(), st.top() *= qpow(u, ch - '0');
    } else if (ch == '*') {
      auto u = st.top();
      st.pop(), st.top() *= floyd(u);
    } else {
      st.top() *= fetch(ch);
    }
  }

  assert(st.size() == 1);
  For(i, 0, n - 1) For(j, 0, m - 1) {
    if (!ok(i, j))
      cout << '#';
    else if (st.top().u[0] >> (i * m + j) & 1)
      cout << '+';
    else
      cout << '.';
    if (j == m - 1)
      cout << '\n';
  }
}
```
