这也黑题吗。

我们首先考虑对原问题差分，那么问题变为一个前缀加一个后缀的形式。我们发现这两个部分的问题是相对独立的，准确来说每一边都是去掉一个数，我们考虑先求出来两边的答案最后拼到一起。

不难想到对这个东西做猫树分治，记当前分治的区间是 $[l,r]$，中点是 $M$。首先由于背包可以通过加法合并，所以我们只需要求出 $[l,M] \setminus \{i\}$ 的答案然后做一遍前缀和就可以了（右侧同理）。这个东西显然可以线段树分治做到 $O((M-l+1) \log n)$ 次插入来规避删除。也就是说，我们解决这一个分治区间的复杂度是 $O(m(r-l) \log n)$。

不过上面的做法是不完整的，因为当前区间 $[l,r]$ 的左边 $[1,l)$ 和右边 $(r,n]$ 也会对当前区间的贡献造成影响。具体来说我们在分治函数里面传入四个数组：左边的背包合并后的数组，左边的背包删一个数合并后的数组，右边的背包合并后的数组，右边的背包删一个数合并后的数组。

那么做完了，时间复杂度 $O(nm \log^2 n + qm)$，不怎么卡常。

::::info[代码]
```cpp
const i32 N = 1e4 + 5, V = 205, MAXQ = 1e6 + 5;
i32 n, m, q, a[N], b[N];
struct info {
  i32 f[V];
  info() { mem(f, 0); }
  i32& operator[](i32 x) { return f[x]; }
  fv insert(i32 a, i32 b) {
    static i32 g[V];
    U (i, 0, m) g[i] = f[i];
    U (i, 0, m) inc(g[(i + a >= m ? i + a - m : i + a)], f[i]);
    U (i, 0, m) inc(g[(i + b >= m ? i + b - m : i + b)], f[i]);
    U (i, 0, m) f[i] = g[i];
  }
  friend info operator + (info a, info b) {
    info c;
    U (i, 0, m) c[i] = madd(a[i], b[i]);
    return c;
  }
} sum[N];
info tmp[N], stk[N];
i32 ans[MAXQ], tp;
fv solve(i32 l, i32 r) {
  if (l > r) return ;
  if (l == r) return tmp[l] = stk[tp], void();
  i32 mid = (l + r) >> 1, o = tp;
  rep (i, l, mid) tp++, stk[tp] = stk[tp - 1], stk[tp].insert(a[i], b[i]);
  solve(mid + 1, r), tp = o;
  rep (i, mid + 1, r) tp++, stk[tp] = stk[tp - 1], stk[tp].insert(a[i], b[i]);
  solve(l, mid), tp = o;
}
fv Solve(i32 dep, i32 l, i32 r, info L, info R, info LL, info RR, vector <array <i32, 4> > Q) {
  if (l >= r || !Q.size()) return ;
  info _L = L, _R = R, _LL = LL, _RR = RR;
  i32 mid = (l + r) >> 1;
  stk[0] = LL, solve(l, mid), stk[0] = RR, solve(mid + 1, r), stk[0] = info();
  sum[l] = tmp[l], sum[r] = tmp[r];
  rep (i, l + 1, mid) sum[i] = sum[i - 1] + tmp[i];
  drep (i, r - 1, mid + 1) sum[i] = sum[i + 1] + tmp[i];
  info A = L, B = R;
  rep (i, l, mid) A.insert(a[i], b[i]);
  drep (i, r, mid + 1) B.insert(a[i], b[i]);
  L = A + sum[mid], R = B + sum[mid + 1];
  rep (i, l, mid) LL.insert(a[i], b[i]);
  rep (i, mid + 1, r) RR.insert(a[i], b[i]);
  vector <array <i32, 4> > Ql, Qr;
  for (auto [l, r, id, val] : Q) {
    if (r <= mid) Ql.pb({l, r, id, val});
    else if (l > mid) Qr.pb({l, r, id, val});
    else {
      if (l < 1 || r > n) continue ;
      i32 tmp = 0;
      info Ls = A + sum[l], Rs = B + sum[r];
      U (i, 0, m) inc(tmp, (u64)Ls[i] * Rs[i == 0 ? 0 : m - i] % mod);
      inc(ans[id], (u64)val * tmp % mod);
    }
  }
  Solve(dep + 1, l, mid, _L, R, _LL, RR, Ql), Solve(dep + 1, mid + 1, r, L, _R, LL, _RR, Qr);
}
int main() {
  IOS;
  cin >> n >> m >> q;
  rep (i, 1, n) cin >> a[i] >> b[i];
  vector <array <i32, 4> > Q;
  rep (i, 1, q) {
    i32 a, b, c, d; cin >> a >> b >> c >> d;
    Q.pb({b, c, i, 1}), Q.pb({a - 1, c, i, mod - 1}), Q.pb({b, d + 1, i, mod - 1}), Q.pb({a - 1, d + 1, i, 1});
  }
  info I; I[0] = 1;
  Solve(0, 1, n, info(), info(), I, I, Q);
  rep (i, 1, q) cout << ans[i] << "\n";
}
```
::::
