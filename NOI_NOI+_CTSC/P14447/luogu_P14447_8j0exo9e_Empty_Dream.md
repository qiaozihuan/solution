### Azalea Garden 题解
#### 分析
不难注意到肯定是攻击力最大的人去攻击别人，再去判断哪个人能杀掉攻击力最大的，所以答案就是能被击杀的人数 $x$ 或者 $x + 1$。这个 $x$ 是好维护的，问题就在于如何才能判断是否能加 $1$。发现一定有一部分人是杀不掉的（因为攻击力最大的人都杀不掉他，肯定没有人能杀掉他）。所以，第一种情况，这部分人能杀掉攻击力最大的；第二种情况，调整击杀顺序，使得一部分能被击杀的，先去将攻击力最大的击杀了，然后再从杀不掉的里面选一个**攻击力最大**的 $A$（显然是更优的），把剩下的像一条链一样杀掉。具体的，在这可以被击杀的 $x$ 个人中选择一系列生物 $k_1,k_2,\cdots,k_m$，使得 $k_j$ 能击败 $k_j+1$，$k_m$ 能击败 $i$，并且 $A$ 能够击败 $k_1$，那么答案才为 $x+1$。

接下来考虑如何找到那一条链，我们发现形成这一条链的元素都要满足 $b_i \le a_i$ 这样才能不断往上推，但是发现到 $a_i < b_i$ 是绝对被无法击杀的，也无法参与这一条链，所以没有任何贡献，所以可以直接对 $b_i \le a_i$ 的 $[b_i, a_i]$ 区间标记一下，查询的时候判断 $[A,b_p]$ 是否可以被完全覆盖。但我们发现之间用线段树区间覆盖是错误的，因为两个区间是要严格相交的才能满足（必须要有 $a_i \ge b_{i+1}$），所以调整一下，标记 $(b_i,a_i]$，然后查询 $(A, b_p]$ 是否被完全覆盖，如果完全覆盖了，就是严格相交的。

这个其实不难维护，只需要把所有防御力离散化，值域线段树上找到最大的攻击力，区间查询无法击杀的数量和其中的攻击力最大值，然后另一颗线段树判断能否形成那一条链（区间覆盖）。用 `set` 和两颗线段树稍微维护一下即可。细节超级多。

#### 代码
```cpp
#include <bits/stdc++.h>
// #define int long long
#define pii pair<int, int>
#define fir first
#define sec second
#define memset(a, b) memset(a, b, sizeof(a))
#define endl '\n'
using namespace std;

const int N = 4e5 + 5;
const int mod = 1e9 + 7;
const int inf = 0x3f3f3f3f3f3f3f3f;

int T, n, q;
pii a[N], tmp[N << 2];
multiset<int> st[N << 2];
multiset<pii> st1;
struct que{
	int v, x, y;
}que[N];

struct seg_tree{
	int val[N << 4], mn[N << 4], mx[N << 4], cnt[N << 4], add[N << 4];

	void push_up(int p){
		cnt[p] = cnt[p << 1] + cnt[p << 1 | 1];
		mx[p] = max(mx[p << 1], mx[p << 1 | 1]);
	}

	void build(int p, int l, int r){
		mn[p] = val[p] = cnt[p] = mx[p] = add[p] = 0;
		if (l == r) return cnt[p] = tmp[l].sec, mx[p] = tmp[l].fir, void();
		int mid = l + r >> 1;
		build(p << 1, l, mid);
		build(p << 1 | 1, mid + 1, r);
		push_up(p);
	}

	void push_up1(int p){
		mn[p] = min(mn[p << 1], mn[p << 1 | 1]);
	}

	void updadd(int p, int l, int r, int k){
		mn[p] += k, add[p] += k;
	}
	
	void push_down(int p, int l, int r){
		if (add[p] == 0) return ;
		int mid = l + r >> 1;
		updadd(p << 1, l, mid, add[p]);
		updadd(p << 1 | 1, mid + 1, r, add[p]);
		add[p] = 0;
	}

	void modify(int p, int l, int r, int x, int k, int k1){
		if (l == r) return mx[p] = k1, cnt[p] = k, void();
		int mid = l + r >> 1;
		if (x <= mid) modify(p << 1, l, mid, x, k, k1);
		else modify(p << 1 | 1, mid + 1, r, x, k, k1);
		push_up(p);
	}

	void update1(int p, int l, int r, int x, int y, int k){
		if (l > y || r < x) return ;
		if (x <= l && r <= y) return updadd(p, l, r, k), void();
		push_down(p, l, r);
		int mid = l + r >> 1;
		if (x <= mid) update1(p << 1, l, mid, x, y, k);
		if (mid < y) update1(p << 1 | 1, mid + 1, r, x, y, k);
		push_up1(p);
	}

	pii query(int p, int l, int r, int x, int y){
		if (l > r || r < x) return {0, 0};
		if (x <= l && r <= y) return {mx[p], cnt[p]};
		int mid = l + r >> 1; pii res = {0, 0};
		if (x <= mid) res = query(p << 1, l, mid, x, y);
		if (mid < y){
			pii tp = query(p << 1 | 1, mid + 1, r, x, y);
			res.fir = max(res.fir, tp.fir), res.sec += tp.sec;
		}
		return res;
	}

	int query1(int p, int l, int r, int x, int y){
		if (l > y || r < x) return inf;
		if (x <= l && r <= y) return mn[p];
		push_down(p, l, r);
		int mid = l + r >> 1, res = inf;
		if (x <= mid) res = min(res, query1(p << 1, l, mid, x, y));
		if (mid < y) res = min(res, query1(p << 1 | 1, mid + 1, r, x, y));
		return res;
	}
}tr1, tr2;

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
	cin >> n >> q;
	vector<int> vec;
	for (int i = 1; i <= n; i++) cin >> a[i].fir >> a[i].sec, vec.push_back(a[i].fir), vec.push_back(a[i].sec);
	for (int i = 1; i <= q; i++) cin >> que[i].v >> que[i].x >> que[i].y, vec.push_back(que[i].x), vec.push_back(que[i].y);
	sort(vec.begin(), vec.end());
	vec.erase(unique(vec.begin(), vec.end()), vec.end());
	int m = vec.size();
	for (int i = 1; i <= n; i++) a[i].fir = lower_bound(vec.begin(), vec.end(), a[i].fir) - vec.begin() + 1, a[i].sec = lower_bound(vec.begin(), vec.end(), a[i].sec) - vec.begin() + 1;
	for (int i = 1; i <= q; i++) que[i].x = lower_bound(vec.begin(), vec.end(), que[i].x) - vec.begin() + 1, que[i].y = lower_bound(vec.begin(), vec.end(), que[i].y) - vec.begin() + 1;
	for (int i = 1; i <= n; i++) st[a[i].sec].insert(a[i].fir), st1.insert(a[i]);
	for (int i = 1; i <= m; i++) tmp[i].fir = (st[i].size() ? *st[i].rbegin() : 0), tmp[i].sec = st[i].size();
	tr1.build(1, 1, m); tr2.build(1, 1, m);
	for (int i = 1; i <= n; i++) tr2.update1(1, 1, m, a[i].sec + 1, a[i].fir, 1);
	pii tp = tr1.query(1, 1, m, (*st1.rbegin()).fir + 1, m);
	int x = tp.sec, A = tp.fir; tp = *st1.rbegin();
	if (tp.fir < tp.sec || A >= tp.sec) cout << x << endl;
	else cout << x + (tr2.query1(1, 1, m, A + 1, tp.sec) == 0) << endl;
	for (int i = 1; i <= q; i++){
		int p = que[i].v;
		tr2.update1(1, 1, m, a[p].sec + 1, a[p].fir, -1);
		st[a[p].sec].erase(st[a[p].sec].find(a[p].fir));
		st1.erase(st1.find(a[p]));
		tr1.modify(1, 1, m, a[p].sec, st[a[p].sec].size(), (st[a[p].sec].size() ? *st[a[p].sec].rbegin() : 0));
		a[p] = {que[i].x, que[i].y};
		tr2.update1(1, 1, m, a[p].sec + 1, a[p].fir, 1);
		st[a[p].sec].insert(a[p].fir);
		st1.insert(a[p]);
		tr1.modify(1, 1, m, a[p].sec, st[a[p].sec].size(), *st[a[p].sec].rbegin());
		pii tp = tr1.query(1, 1, m, (*st1.rbegin()).fir + 1, m);
		int x = tp.sec, A = tp.fir; tp = *st1.rbegin();
		if (tp.fir < tp.sec || A >= tp.sec) cout << x << endl;
		else cout << x + (tr2.query1(1, 1, m, A + 1, tp.sec) == 0) << endl;
	}
	for (int i = 1; i <= m; i++) st[i].clear();
	st1.clear();
    return 0;
}
```
