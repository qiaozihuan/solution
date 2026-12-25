本题似乎直接记搜就行了，然而大多数人没这么强的注意力，所以考虑一些平凡一些的做法。

这里提供一种分块思路，好想好写，但不知道为什么这么做的人很少。

首先对于当前区间 $[l,r]$，我们要让他尽量扩展，只要求出他能扩展成的最大区间，就可以容易的判定答案。

具体的，预处理 $f_i$ 表示从 $i$ 出发，只能向右走或者通过跳板往左跳，且从始至终不能走到第 $i$ 格右侧的地方，能走到最靠左的地方。可以通过线段树实现，同样预处理出 $g_i$ 含义类似，但是方向相反。

对这两个数组上 ST 表，那么 $[l,r-1]$ 的区间 $f_i$ 的最小值就是他向左能一次扩展到的地方，右侧同理。

于是我们现在可以 $O(1)$ 进行扩展了，但是会被卡，因为如果数据必须要求是一次向左扩展，一次向右扩展，扩展多轮，就会超时。

如何解决？首先有性质，$[l,r]$ 扩展之后覆盖的范围一定包含 $[l+1,r],[l,r-1]$ 的覆盖范围。于是考虑分块，均匀的取 $\sqrt{n}$ 个关键点，预处理出所有关键点两两之间扩展之后的覆盖范围，从 $r-l+1$ 从大往小处理，每一次处理时，最多扩展 $O(\sqrt{n})$ 次就会覆盖到之前已经处理过的关键点对，直接让当前点对答案变成覆盖的那对点对的答案一定是最优的。

查询时同理，最多扩展 $O(\sqrt{n})$ 就会覆盖住一个包含查询区间的关键点对，直接返回这个关键点对的答案即可。

```cpp
const int N = 2e5 + 5, SN = 5000, K = 20;
int n, m, q, B, f[N], g[N];
vector <int> L[N], R[N];
pii spread[SN][SN];
struct Sgt{
#define mid ((l + r) >> 1)
#define ls(p) ((p) << 1)
#define rs(p) ((p) << 1 | 1)
  struct node{
    int mx, mn;
    node(int mx = 0, int mn = 0) : mx(mx), mn(mn) {}
    node operator + (const node& o) const{
      return {max(mx, o.mx), min(mn, o.mn)};
    }
  };
  node s[N << 2];
  inline void push_up(int p, int l, int r){
    s[p] = s[ls(p)] + s[rs(p)];
  }
  void update(int p, int l, int r, int t, const int& x){
    if (l >= t && r <= t) return s[p] = node(x, x), void();
    if (mid >= t) update(ls(p), l, mid, t, x);
    if (mid + 1 <= t) update(rs(p), mid + 1, r, t, x);
    push_up(p, l, r);
  }
	node query(int p, int l, int r, int L, int R){
		if (l >= L && r <= R) return s[p];
		if (mid < L) return query(rs(p), mid + 1, r, L, R);
		if (mid + 1 > R) return query(ls(p), l, mid, L, R);
		return query(ls(p), l, mid, L, R) + query(rs(p), mid + 1, r, L, R);
	}
}tree;
int stmx[K][N], stmn[K][N];
int qrymx(int l, int r){
	int lg = __lg(r - l + 1);
	return max(stmx[lg][l], stmx[lg][r - (1 << lg) + 1]);
}
int qrymn(int l, int r){
	int lg = __lg(r - l + 1);
	return min(stmn[lg][l], stmn[lg][r - (1 << lg) + 1]);
}
pii query(int nl, int nr){
	int liml = id(nl) - 1, limr = id(nr) + 1, flag = (liml >= 1 && limr <= id(n));
	if (id(nr) - id(nl) > 1) chkmn(nl, spread[id(nl) + 1][id(nr) - 1].first), chkmx(nr, spread[id(nl) + 1][id(nr) - 1].second);
	while (true){
		int pl = nl, pr = nr;
		chkmn(nl, qrymn(nl, nr - 1)), chkmx(nr, qrymx(nl + 1, nr));
		if (pl == nl && pr == nr) break;
		if (flag && nl <= R(liml) && nr >= L(limr)) return spread[liml + 1][limr - 1];
	}
	return {nl, nr};
}
void solve(){
	cin >> n >> m;
	B = 100;
	while (m --){
		int u, v; cin >> u >> v;
		if (v < u) L[u].pb(v);
		else R[u].pb(v);
	}
	for (int i = 1; i <= n; i ++){
		f[i] = i;
		for (auto to : L[i]) chkmn(f[i], tree.query(root, to, i - 1).mn);
		tree.update(root, i, f[i]);
		stmn[0][i] = f[i];
	}
	for (int i = n; i >= 1; i --){
		g[i] = i;
		for (auto to : R[i]) chkmx(g[i], tree.query(root, i + 1, to).mx);
		tree.update(root, i, g[i]);
		stmx[0][i] = g[i];
	}
	for (int k = 1; k < K; k ++) for (int i = 1; i + (1 << k) - 1 <= n; i ++)
		stmx[k][i] = max(stmx[k - 1][i], stmx[k - 1][i + (1 << (k - 1))]), 
		stmn[k][i] = min(stmn[k - 1][i], stmn[k - 1][i + (1 << (k - 1))]);
	for (int len = id(n); len >= 1; len --){
		for (int l = 1, r = len; r <= id(n); l ++, r ++){
			spread[l][r] = {L(l), R(r)};
			auto &[nl, nr] = spread[l][r];
			while (true){
				int pl = nl, pr = nr;
				chkmn(nl, qrymn(nl, nr - 1)), chkmx(nr, qrymx(nl + 1, nr));
				if (pl == nl && pr == nr) break;
				if (l > 1 && nl <= L(l - 1)){
					spread[l][r] = spread[l - 1][r];
					break;
				}
				if (r < id(n) && nr >= R(r + 1)){
					spread[l][r] = spread[l][r + 1];
					break;
				}
			}
		}
	}
	cin >> q;
	while (q --){
		int a, b, c, d; cin >> a >> b >> c >> d;
		auto g = query(a, b);
		cout << (g.first <= c && g.second >= d ? "YES\n" : "NO\n");
		cout << flush;
	}
}
```
