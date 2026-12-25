#### *[P9546 [湖北省选模拟 2023] 山路长环 / ring](https://www.luogu.com.cn/problem/P9546)

将权值为 $0$ 的边断开。

尝试寻找简单情况的解，推广至一般情况。

**基本性质**：若棋子在链的一端，则先手必胜当且仅当链长为奇数。

**证明**：先手移动棋子时，若不将边权清零，则后手可以反过来将边权清零，先手无法操作。因此，先手将边权清零，链长减小 $1$ 并交换先后手。当链长为 $0$ 时，先手必败，所以当链长为偶数时，先手必败；当链长为奇数时，先手必胜。$\square$

考虑先手必胜的充要条件，分类讨论：

1. 棋子在长度为奇数的链上：此时棋子某侧链长为奇数，先手向该方向移动并清空边权，使得后手面对棋子在一端且链长为偶数的局面，先手必胜。
2. 棋子在长度为偶数的链上：
   1. 棋子两侧链长均为奇数：同局面 1，先手必胜。
   2. 棋子两侧链长均为偶数：若先手选择清空边权，则后手面对局面 1；若先手选择不清空边权，则后手面对局面 2.1。无论先手如何操作，总会留给后手必胜局面。先手必败。
3. 棋子在长度为奇数的环上：先手向任意方向移动并清空边权，后手面对局面 2.2，先手必胜。
4. 棋子在长度为偶数的环上：先断开任意一条边的玩家将使得队首面对局面 1，因此首先清空边权的玩家必败。注意到玩家会选择清空边权当且仅当棋子两侧均为 $1$，因此，将所有边权减去 $1$ 之后，必胜者可以根据必胜策略让对手面对棋子两侧均为 $0$ 的局面，对应原局面即棋子两侧均为 $1$。因此，将所有边权减去 $1$ 不影响先手是否必胜：若先手在边权减去 $1$ 的局面必胜，则他可以根据必胜策略，使得后手在原局面首先清空某条边。因此，先手必胜当且仅当所有边权减去边权最小值后（对应局面 1 或 2，称为局面 4.1 和 4.2）先手必胜。

考虑计算答案：

- 对于局面 1 或 4.1，线段树维护大于最小值且长度为奇数的段的长度 $+1$ 之和。
- 对于局面 2 或 4.2，线段树维护大于最小值且长度为偶数的段的长度之和除以 $2$。
- 对于局面 3，答案显然为环长。

检查棋盘是否为奇环。若是，则答案为 $r - l + 1$。否则答案为局面 1（棋盘是若干条链）或 4.1（棋盘是偶环），和局面 2 或 4.2 的答案之和。

时间复杂度 $\mathcal{O}(n + q\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

bool Mbe;
constexpr int N = 3e5 + 5;

int n, q, a[N];

struct dat {
  int mn, len, lft, rt, odd, eve;
  /*
  mn 表示最小值;
  len 表示区间长度;
  lft 表示区间左侧非最小值段长度;
  rt 表示区间右侧非最小值段长度;
  odd 表示区间内长度为奇数的非最小值段长度 + 1 之和;
  eve 表示区间内长度为偶数的非最小值段长度之和 / 2;
  */
  void init(int v) {
    mn = v, len = 1;
    lft = rt = odd = eve = 0;
  }
  dat operator + (const dat &x) const {
    dat y;
    y.mn = min(mn, x.mn);
    y.len = len + x.len;
    y.odd = y.eve = 0;
    bool L = y.mn == mn, R = y.mn == x.mn;
    if(L) y.lft = lft, y.odd += odd, y.eve += eve;
    else y.lft = len + x.lft;
    if(R) y.rt = x.rt, y.odd += x.odd, y.eve += x.eve;
    else y.rt = rt + x.len;
    if(L && R) {
      if((rt + x.lft) & 1) y.odd += rt + x.lft + 1;
      else y.eve += rt + x.lft >> 1;
    }
    return y;
  }
} val[N << 2];
void build(int l, int r, int x) {
  if(l == r) return val[x].init(a[l]), void();
  int m = l + r >> 1;
  build(l, m, x << 1), build(m + 1, r, x << 1 | 1);
  val[x] = val[x << 1] + val[x << 1 | 1];
}
void modify(int l, int r, int x, int p) {
  if(l == r) return val[x].init(a[l]), void();
  int m = l + r >> 1;
  if(p <= m) modify(l, m, x << 1, p);
  else modify(m + 1, r, x << 1 | 1, p);
  val[x] = val[x << 1] + val[x << 1 | 1];
}
dat query(int l, int r, int ql, int qr, int x) {
  if(ql <= l && r <= qr) return val[x];
  int m = l + r >> 1;
  if(qr <= m) return query(l, m, ql, qr, x << 1);
  if(m < ql) return query(m + 1, r, ql, qr, x << 1 | 1);
  return query(l, m, ql, qr, x << 1) + query(m + 1, r, ql, qr, x << 1 | 1);
}

bool Med;
int main() {
  fprintf(stderr, "%.3lf MB\n", (&Mbe - &Med) / 1048576.0);
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);

  cin >> n >> q;
  for(int i = 1; i <= n; i++) cin >> a[i];
  build(1, n, 1);
  for(int i = 1; i <= q; i++) {
    int op, l, r;
    cin >> op >> l >> r;
    if(op == 1) a[l] = r, modify(1, n, 1, l);
    else {
      int ans = 0;
      dat v = query(1, n, l, r, 1);
      if(v.mn && ((r - l + 1) & 1)) ans = r - l + 1;
      else {
        ans = v.odd + v.eve;
        if((v.lft + v.rt) & 1) ans += v.lft + v.rt + 1;
        else ans += v.lft + v.rt >> 1;
      }
      cout << ans << "\n";
    }
  }

  cerr << 1e3 * clock() / CLOCKS_PER_SEC << " ms\n";
  return 0;
}

/*
g++ ring.cpp -o ring -std=c++14 -O2
*/
```
