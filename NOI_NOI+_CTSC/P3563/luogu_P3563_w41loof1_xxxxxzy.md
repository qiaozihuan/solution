对于点对的最小值，考虑把树二分图染色，然后全部从黑点往白点连边，这样可以达到构造下界 $n-1$。

对于点对的最大值，感性理解，应该选择一个点 $u$，然后一些子树是内向子树，一些子树是外向子树。

考虑简证一下为什么这个构造是对的，假设存在两个中心 $(u,v)$，以 $u$ 为根，首先如果 $u \to v$ 不成立那么一定不优，如果 $v$ 存在子树 $w$ 使得 $w \to v$，那么调整成 $v \to w$ 一定不劣，而这样 $v$ 就不能说成为一个中心，换句话说只有一个中心。

选重心应该是最优的，构造应该是把重心的子树划分成两组，使两组的大小尽可能接近，这个用多重背包做一下，bitset 优化，时间 $O(\dfrac{n \sqrt n}{w})$，这里的根号是因为多重背包给权值去了重。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
#define pii pair<ll, ll>
#define mp make_pair
#define pb push_back
#define ld lower_bound
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define drep(i, a, b) for (int i = (a); i >= (b); i--)
#define ud upper_bound
#define mem(s, k) memset(s, k, sizeof(s))
#define fi first
#define se second
#define ull unsigned long long
#define vec vector <int>
#define fv inline void
#define fn inline static
#define cmin(x,y) (x=min(x,y))
#define cmax(x,y) (x=max(x,y))
using u16 = unsigned short; using u32 = unsigned; using u64 = unsigned ll; using u128 = __uint128_t;
using i16 = short; using i32 = ll; using i64 = ll; using i128 = __int128_t;
using db = double;
using namespace std;
const i32 N = 2.5e5 + 5;
i32 ans, n, u, v, rt, num[N], siz[N], mx[N];
vec G[N];
bitset <N> S;
fv findrt(i32 u, i32 fa) {
  siz[u] = 1, mx[u] = -1e9;
  for (i32 v : G[u]) {
    if (v == fa) continue;
    findrt(v, u);
    siz[u] += siz[v];
    mx[u] = max(mx[u], siz[v]);
  }
  mx[u] = max(mx[u], n - siz[u]);
  if (mx[rt] > mx[u]) rt = u;
}
int main() {
  cin >> n, mx[0] = 1e9;
  rep (i, 1, n - 1) cin >> u >> v, G[u].pb(v), G[v].pb(u);
  findrt(1, 0), findrt(rt, 0);
  rep (i, 1, n) ans += siz[i] - 1;
  for (i32 v : G[rt]) num[siz[v]]++;
  rep (i, 1, n) while (num[i] > 2) num[i * 2]++, num[i] -= 2;
  S[0] = 1;
  rep (i, 1, n) rep (j, 1, num[i]) S |= (S << i);
  drep (i, n / 2, 1) {
    if (S[i]) return cout << n - 1 << " " << ans + 1ll * i * (n - i - 1) << "\n", 0;
  }
}
```
