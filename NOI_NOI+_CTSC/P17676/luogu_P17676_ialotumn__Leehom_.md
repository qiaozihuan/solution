看上去就很线段树的题目。

显然可以发现旋转 $180, 270$ 度就是几次重复的旋转 $90$ 度，所以我们只需要解决旋转 $90$ 度的问题即可。

当旋转 $90$ 度时，我们可以这么看：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/yvs8qwu0.webp)

然后旋转角为一个直角，按照初中知识，我们构造三垂直模型，然后分别设垂足为 $A, B$：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/qgw6cvho.webp)

因为是旋转我们显然有 $S1$ 全等于 $S2$，于是每个点 $(x_i, y_i)$ 变化后的坐标就是 $(y_i - y, x_i - x)$。

于是旋转 $90$ 度就被我们打掉了，旋转 $180$ 度你可以直接做两遍旋转，$270$ 度同理。

实现难度比较大，介绍一个比较函数化的维护方式，你可以直接维护对线段树上每个区间维护两个函数 $x_i = ax + by + c, y_i = dx + ey + f$，表示当前区间需要变换的系数，比如区间都交换 $x, y$，就是 $b = 1, d = 1$ 其余为零。

这样的好处就是你每次只要取出两个信息只需要往合并函数里面扔即可，可能合并函数比较复杂，但是这样写显然让外面的方便了很多。

这种大 ds 题不给代码说不过去了吧。

其实代码我只写了一半，其余看上去很 bot 的部分确实是 bot 完成的。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int N = 2e5 + 3;

struct Snode {
  ll minx, maxx, miny, maxy;
  ll a, b, c, d, e, f;
  bool has;

  void apply (ll na, ll nb, ll nc, ll nd, ll ne, ll nf) {
    ll nminx, nmaxx, nminy, nmaxy;

    if (na == 0 && nb == 1) {
      nminx = miny + nc, nmaxx = maxy + nc;
    } else if (na == 0 && nb == -1) {
      nminx = -maxy + nc, nmaxx = -miny + nc;
    } else if (na == 1 && nb == 0) {
      nminx = minx + nc, nmaxx = maxx + nc;
    } else {
      nminx = -maxx + nc, nmaxx = -minx + nc;
    }

    if (nd == 0 && ne == 1) {
      nminy = miny + nf, nmaxy = maxy + nf;
    } else if (nd == 0 && ne == -1) {
      nminy = -maxy + nf, nmaxy = -miny + nf;
    } else if (nd == 1 && ne == 0) {
      nminy = minx + nf, nmaxy = maxx + nf;
    } else {
      nminy = -maxx + nf, nmaxy = -minx + nf;
    }

    minx = nminx, maxx = nmaxx;
    miny = nminy, maxy = nmaxy;

    if (!has) {
      a = na, b = nb, c = nc;
      d = nd, e = ne, f = nf;
      has = true;
    } else {
      ll ta = a, tb = b, tc = c;
      ll td = d, te = e, tf = f;
      a = na * ta + nb * td;
      b = na * tb + nb * te;
      c = na * tc + nb * tf + nc;
      d = nd * ta + ne * td;
      e = nd * tb + ne * te;
      f = nd * tc + ne * tf + nf;
    }
  }
};

int n, q;
ll px[N], py[N];

struct SegTree {
  Snode t[N << 2];

  void build (int l, int r, int p) {
    t[p].has = false;
    t[p].a = t[p].b = t[p].c = 0;
    t[p].d = t[p].e = t[p].f = 0;
    if (l == r) {
      t[p].minx = t[p].maxx = px[l];
      t[p].miny = t[p].maxy = py[l];
      return ;
    }
    int mid = l + r >> 1;
    build (l, mid, p << 1);
    build (mid + 1, r, p << 1 | 1);
    t[p].minx = min (t[p << 1].minx, t[p << 1 | 1].minx);
    t[p].maxx = max (t[p << 1].maxx, t[p << 1 | 1].maxx);
    t[p].miny = min (t[p << 1].miny, t[p << 1 | 1].miny);
    t[p].maxy = max (t[p << 1].maxy, t[p << 1 | 1].maxy);
  }

  void push (int p) {
    if (!t[p].has) return;
    t[p << 1].apply (t[p].a, t[p].b, t[p].c, t[p].d, t[p].e, t[p].f);
    t[p << 1 | 1].apply (t[p].a, t[p].b, t[p].c, t[p].d, t[p].e, t[p].f);
    t[p].has = false;
    t[p].a = t[p].b = t[p].c = 0;
    t[p].d = t[p].e = t[p].f = 0;
  }

  void updt (int l, int r, int nl, int nr, int p,
             ll a, ll b, ll c, ll d, ll e, ll f) {
    if (nl > r || nr < l) {
      return ;
    }
    if (nl >= l && nr <= r) {
      t[p].apply (a, b, c, d, e, f);
      return ;
    }
    push (p);
    int mid = nl + nr >> 1;
    updt (l, r, nl, mid, p << 1, a, b, c, d, e, f);
    updt (l, r, mid + 1, nr, p << 1 | 1, a, b, c, d, e, f);
    t[p].minx = min (t[p << 1].minx, t[p << 1 | 1].minx);
    t[p].maxx = max (t[p << 1].maxx, t[p << 1 | 1].maxx);
    t[p].miny = min (t[p << 1].miny, t[p << 1 | 1].miny);
    t[p].maxy = max (t[p << 1].maxy, t[p << 1 | 1].maxy);
  }

  Snode qury (int l, int r, int nl, int nr, int p) {
    if (nl > r || nr < l) {
      Snode sbyyf;
      sbyyf.has = false;
      return sbyyf;
    }
    if (nl >= l && nr <= r) {
      return t[p];
    }
    push (p);
    int mid = nl + nr >> 1;
    Snode L = qury (l, r, nl, mid, p << 1);
    Snode R = qury (l, r, mid + 1, nr, p << 1 | 1);
    if (L.minx > L.maxx) return R;
    if (R.minx > R.maxx) return L;
    Snode res;
    res.minx = min (L.minx, R.minx);
    res.maxx = max (L.maxx, R.maxx);
    res.miny = min (L.miny, R.miny);
    res.maxy = max (L.maxy, R.maxy);
    res.has = false;
    return res;
  }
} T;

int main () {
  ios :: sync_with_stdio (0), cin.tie (0);
  cin >> n >> q;
  for (int i = 1; i <= n; ++i) {
    cin >> px[i] >> py[i];
  }
  T.build (1, n, 1);
  for (int i = 0; i < q; ++i) {
    int l, r, ang;
    ll x0, y0;
    cin >> l >> r >> x0 >> y0 >> ang;
    ll a, b, d, e;
    if (ang == 90) {
      a = 0, b = 1, d = -1, e = 0;
    } else if (ang == 180) {
      a = -1, b = 0, d = 0, e = -1;
    } else {
      a = 0, b = -1, d = 1, e = 0;
    }
    ll c = x0 - (a * x0 + b * y0);
    ll f = y0 - (d * x0 + e * y0);
    T.updt (l, r, 1, n, 1, a, b, c, d, e, f);
    cout << (T.t[1].maxx - T.t[1].minx) * (T.t[1].maxy - T.t[1].miny) << '\n';
  }
  return 0 ^ 0;
}
```

但是这份代码并没有用到旋转 $180$ 和 $270$ 本质就是旋转 $90$ 这个性质，但是我实在是写不动了，所以让 ds 给补了一份似乎短一点点的实现。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int N = 2e5 + 3;

struct Snode {
  ll minx, maxx, miny, maxy;
  ll a, b, c, d, e, f;
  bool has;

  void apply (ll na, ll nb, ll nc, ll nd, ll ne, ll nf) {
    ll nminx, nmaxx, nminy, nmaxy;

    if (na == 0 && nb == 1) {
      nminx = miny + nc, nmaxx = maxy + nc;
    } else if (na == 0 && nb == -1) {
      nminx = -maxy + nc, nmaxx = -miny + nc;
    } else if (na == 1 && nb == 0) {
      nminx = minx + nc, nmaxx = maxx + nc;
    } else {
      nminx = -maxx + nc, nmaxx = -minx + nc;
    }

    if (nd == 0 && ne == 1) {
      nminy = miny + nf, nmaxy = maxy + nf;
    } else if (nd == 0 && ne == -1) {
      nminy = -maxy + nf, nmaxy = -miny + nf;
    } else if (nd == 1 && ne == 0) {
      nminy = minx + nf, nmaxy = maxx + nf;
    } else {
      nminy = -maxx + nf, nmaxy = -minx + nf;
    }

    minx = nminx, maxx = nmaxx;
    miny = nminy, maxy = nmaxy;

    if (!has) {
      a = na, b = nb, c = nc;
      d = nd, e = ne, f = nf;
      has = true;
    } else {
      ll ta = a, tb = b, tc = c;
      ll td = d, te = e, tf = f;
      a = na * ta + nb * td;
      b = na * tb + nb * te;
      c = na * tc + nb * tf + nc;
      d = nd * ta + ne * td;
      e = nd * tb + ne * te;
      f = nd * tc + ne * tf + nf;
    }
  }
};

int n, q;
ll px[N], py[N];

struct SegTree {
  Snode t[N << 2];

  void build (int l, int r, int p) {
    t[p].has = false;
    t[p].a = t[p].b = t[p].c = 0;
    t[p].d = t[p].e = t[p].f = 0;
    if (l == r) {
      t[p].minx = t[p].maxx = px[l];
      t[p].miny = t[p].maxy = py[l];
      return ;
    }
    int mid = l + r >> 1;
    build (l, mid, p << 1);
    build (mid + 1, r, p << 1 | 1);
    t[p].minx = min (t[p << 1].minx, t[p << 1 | 1].minx);
    t[p].maxx = max (t[p << 1].maxx, t[p << 1 | 1].maxx);
    t[p].miny = min (t[p << 1].miny, t[p << 1 | 1].miny);
    t[p].maxy = max (t[p << 1].maxy, t[p << 1 | 1].maxy);
  }

  void push (int p) {
    if (!t[p].has) return;
    t[p << 1].apply (t[p].a, t[p].b, t[p].c, t[p].d, t[p].e, t[p].f);
    t[p << 1 | 1].apply (t[p].a, t[p].b, t[p].c, t[p].d, t[p].e, t[p].f);
    t[p].has = false;
    t[p].a = t[p].b = t[p].c = 0;
    t[p].d = t[p].e = t[p].f = 0;
  }

  void updt (int l, int r, int nl, int nr, int p, ll a, ll b, ll c, ll d, ll e, ll f) {
    if (nl > r || nr < l) {
      return ;
    }
    if (nl >= l && nr <= r) {
      t[p].apply (a, b, c, d, e, f);
      return ;
    }
    push (p);
    int mid = nl + nr >> 1;
    updt (l, r, nl, mid, p << 1, a, b, c, d, e, f);
    updt (l, r, mid + 1, nr, p << 1 | 1, a, b, c, d, e, f);
    t[p].minx = min (t[p << 1].minx, t[p << 1 | 1].minx);
    t[p].maxx = max (t[p << 1].maxx, t[p << 1 | 1].maxx);
    t[p].miny = min (t[p << 1].miny, t[p << 1 | 1].miny);
    t[p].maxy = max (t[p << 1].maxy, t[p << 1 | 1].maxy);
  }

  void rot90 (int l, int r, ll x0, ll y0) {
    ll a = 0, b = 1, c = x0 - y0;
    ll d = -1, e = 0, f = x0 + y0;
    updt (l, r, 1, n, 1, a, b, c, d, e, f);
  }
} T;

int main () {
  ios :: sync_with_stdio (0), cin.tie (0);
  cin >> n >> q;
  for (int i = 1; i <= n; ++i) {
    cin >> px[i] >> py[i];
  }
  T.build (1, n, 1);
  for (int i = 0; i < q; ++i) {
    int l, r, ang;
    ll x0, y0;
    cin >> l >> r >> x0 >> y0 >> ang;
    for (; ang; ang -= 90) {
      T.rot90 (l, r, x0, y0);
    }
    cout << (T.t[1].maxx - T.t[1].minx) * (T.t[1].maxy - T.t[1].miny) << '\n';
  }
  return 0 ^ 0;
}
```

这种题凭什么只有蓝？
