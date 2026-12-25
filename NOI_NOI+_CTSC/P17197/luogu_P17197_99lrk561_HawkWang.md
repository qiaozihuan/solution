简单两老个做法。

容易先用双向链表求出全局每个点被删除的时间节点 $d_i$ 如果不会被删就设为 $+\infty$。

然后单调栈预处理出每个点之前第一个大于他的下标 $L_i$ 和每个点之后第一个大于他的下标 $R_i$。

对于一次查询 $(l,r,t)$，显然如果一个点在全局 $t$ 时刻以内没被删，那一定不可能被删，但反过来，如果全局被删了，他却可能不会被删。

考虑什么样的点全局被删但这次查询不会被删，就是满足在 $[l,r]$ 区间内是前缀最大值或者后缀最大值的点是不会被删的，形式化的 $L_i < l$ 或 $R_i > r$。

这是一个充分条件，但其实这也是必要的，考虑一个点，他既不是前缀最大值，也不是后缀最大值，设其为 $p$，则他满足 $L_p \ge l$ 且 $R_p \le r$，显然 $L_i$ 和 $R_i$ 一定在他之后被删除，且 $p$ 一定是被这两夹着才被删的。那么 $[L_p,R_p]$ 区间是不受这次查询 $[l,r]$ 影响的。

综上，一次查询 $(l,r,t)$ 删除的点的充要条件是 $L_i \ge l$ 且 $R_i \le r$ 且 $d_i \le t$。

三维偏序即可。

```cpp
using namespace std;
const int N = 2e5 + 5, SN = 5000, K = 20, inf = 1e12;
int n, m, q, a[N], L[N], R[N], out[N], len[N];
int pos[N];
vector <int> sar, opera[N];
int nxt[N], pre[N], head;
int d[N];
struct node{
  int a, b, c, id, ans;
  node (int a, int b, int c, int id, int ans) : a(a), b(b), c(c), id(id), ans(ans) {}
};
bool cmp1(node a, node b){
  return (a.a == b.a ? a.id < b.id : a.a < b.a);
}
bool cmp2(node a, node b){
  return (a.b < b.b);
}
vector <node> ar;
int bit[N];
void add(int p, int x){ for (; p <= n; p += p & -p) bit[p] += x; }
int query(int p){ int ret = 0; for (; p; p -= p & -p) ret += bit[p]; return ret; }
void cdq(int l, int r){
  // cerr << l << ' ' << r << endl;
  if (l == r) return;
  cdq(l, mid), cdq(mid + 1, r);
  for (int j = mid + 1, i = l; j <= r; j ++){
    while (i <= mid && ar[i].b <= ar[j].b) add(ar[i].c, ar[i].id == 0), i ++;
    if (ar[j].id) ar[j].ans += query(ar[j].c);
  }
  for (int j = mid + 1, i = l; j <= r; j ++)
    while (i <= mid && ar[i].b <= ar[j].b) add(ar[i].c, -(ar[i].id == 0)), i ++;
  sort(ar.begin() + l, ar.begin() + r + 1, cmp2);
}
void solve(){
	cin >> n >> q;
  for (int i = 1; i <= n; i ++) cin >> a[i], pos[a[i]] = i;
  for (int i = 1; i < n; i ++) nxt[a[i]] = a[i + 1], pre[a[i + 1]] = a[i];
  pre[a[1]] = 0, nxt[a[n]] = 0;
  nxt[0] = a[1], pre[0] = a[n];
  for (int i = 2; i < n; i ++) if (a[i] < a[i + 1] && a[i - 1] > a[i]) sar.pb(a[i]);
  memset(d, 0x3f, sizeof(d));
  for (int i = 1; i <= n; i ++){
    for (auto it : sar) opera[i].pb(pos[it]);
    sort(opera[i].begin(), opera[i].end());
    for (auto p : opera[i]) d[p] = i;
    vector <int> close;
    for (auto it : sar) close.pb(pre[it]), close.pb(nxt[it]);
    sort(close.begin(), close.end()), close.erase(unique(close.begin(), close.end()), close.end());
    for (auto it : sar) nxt[pre[it]] = nxt[it], pre[nxt[it]] = pre[it];
    sar.clear();
    for (auto it : close) if (it != a[1] && it != a[n] && pre[it] > it && nxt[it] > it) sar.pb(it);
  }
  {
    stack <int> st;
    for (int i = 1; i <= n; i ++){
      while (!st.empty() && a[st.top()] < a[i]) st.pop();
      L[i] = (st.empty() ? 0 : st.top());
      st.push(i);
    }
  }
  {
    stack <int> st;
    for (int i = n; i >= 1; i --){
      while (!st.empty() && a[st.top()] < a[i]) st.pop();
      R[i] = (st.empty() ? n + 1 : st.top());
      st.push(i);
    }
  }
  for (int i = 1; i <= n; i ++) ar.pb(d[i], n - L[i] + 1, R[i], 0, 0);
  for (int i = 1; i <= q; i ++){
    int l, r, t; cin >> l >> r >> t;
    len[i] = r - l + 1;
    ar.pb(t, n - l + 1, r, i, 0);
  }
  sort(ar.begin(), ar.end(), cmp1);
  cdq(0, n + q - 1);
  for (auto [a, b, c, id, ans] : ar) out[id] = ans;//, cerr << a << ' ' << b << ' ' << c << ' ' << id << ' ' << ans << endl;
  for (int i = 1; i <= q; i ++) cout << len[i] - out[i] << '\n';
}
```
