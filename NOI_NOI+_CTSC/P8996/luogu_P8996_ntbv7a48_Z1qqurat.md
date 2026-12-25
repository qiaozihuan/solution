观察这个归并的过程，我们发现可以将数分段，按照前缀 $\max$ 分段，我们不妨将每个前缀 $\max$ 当作该段的代表，用它的权值代表这一段。

这时候我们就会发现，如果此时 $\frac{n}{2},\frac{n}{2}+1$ 这两项不在同一个段内，之后就不会在进行归并了，因为这些段的代表（开头的数）是满足单调递增的。于是我们考虑如果要归并，相当于分裂两个段，考虑我们直接从 $\frac{n}{2}+1$ 的位置开始，每次跳到当前位置下一个 $>$ 它的位置，就能够重构所有段了。由于段只存在分裂没有合并，并且每次在不再归并之前，每次都会至少将一个段分裂成两个。所以一共会分裂 $\le n$ 次，也就是说有效的归并只有 $\le n$ 轮。

维护段的分裂，由于归并过程中保证每个段开头的数是前缀最大值，也就是段开头的数是递增的，所以我们按照数的值维护它开头的段的长度 $a_x$，如果它不是开头则将 $a_x$ 记为 $0$。这样的话我们一开始用单调栈预处理出 $nxt_i$ 表示 $i$ 位置往后的第一个 $>p_i$ 的位置，如果不存在则记为 $n+1$。然后用树状树组维护 $a$，维护前缀和单点改，那么每次要找到 $\frac{n}{2}$ 的位置以及要询问的牌的位置的时候，相当于一个树状树组上倍增，可以做到单 $\log$。分裂的时候暴力用 $nxt$ 跳段起点，然后在树状树组上修改就好了，并且记得同时维护 $a$ 的变化。

复杂度 $O\left(n\log n\right)$。

```cpp
struct fwk {
   tp n, k;
   vector<tp> t;
   fwk(tp n) : n(n), t(n + 1, 0), k(__lg(n)) {}
   tp ask(tp x) {
      tp z = 0;
      for (tp i = x; i; i -= i & (-i)) z += t[i];
      return z;
   }
   void upd(tp x, tp v) {
      for (tp i = x; i <= n; i += i & (-i)) t[i] += v;
      return ;
   }
   pair<tp, tp> binary(tp v) {
      tp x = 0, s = 0;
      for (tp i = 17; ~i; --i)
         if ((x | (1 << i)) <= n && s + t[x | (1 << i)] < v) x |= 1 << i, s += t[x];
      return {x + 1, v - s};
   }
}; 

tp HARUTO() {
   tp n, m; cin >> n >> m;
   vector<tp> p(n + 1, 0), a(n + 1, 0), q(n + 1, 0), nxt(n + 1, n + 1);
   for (tp i = 1, x = 0; i <= n; ++i) {
      cin >> p[i], q[p[i]] = i;
      ckmax(x, p[i]), a[x]++;
   }
   fwk t(n);
   for (tp i = 1; i <= n; ++i) t.upd(i, a[i]);
   stack<tp> stk;
   for (tp i = 1; i <= n; ++i) {
      while (stk.size() && p[stk.top()] < p[i]) nxt[stk.top()] = i, stk.pop();
      stk.emplace(i);
   }
   
   vector<vector<pair<tp, tp>>> qr(n + 1);
   for (tp i = 1, t, x; i <= m; ++i)
      cin >> t >> x, qr[min(t, n)].emplace_back(x, i);
   
   vector<tp> ans(m + 1, 0);
   for (tp i = 0; i <= n; ++i) {
      for (auto [y, id] : qr[i]) {
         auto [x, s] = t.binary(y);
         ans[id] = p[q[x] + s - 1];
      }
      auto [x, s] = t.binary(n / 2);
      if (s < a[x]) {
         tp y = q[x] + s;
         s = a[x] - s, t.upd(x, -s), a[x] -= s;
         for (tp j = y; j < y + s; j = nxt[j])
            a[p[j]] = min(y + s, nxt[j]) - j, t.upd(p[j], a[p[j]]);
      }
   }
   for (tp i = 1; i <= m; ++i) cout << ans[i] << "\n";
   return 0;
}
```
