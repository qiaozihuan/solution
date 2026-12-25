下文的所有次大数均指次大不同值。

设最大数大小为 $mx$。有一个显然的构造是 $A$ 中全放 $mx$，$B$ 中放其余数，此时 $f(A)+f(B) \ge mx+1$。我们用这个来排除一下一些显然不可能成为答案的情况。

不妨设 $f(A) \ge f(B)$，则若集合 $A$、$B$ 想成为答案，那么 $f(A) \ge \lceil \frac{mx+1}{2} \rceil$。而若 $A$ 中有多种数，则 $f(A) \le \lfloor \frac{mx}{2} \rfloor < \lceil \frac{mx+1}{2} \rceil$，矛盾。所以答案的 $A$ 中一定只有一种数。

进一步地，考虑 $A$ 中的数的最小值。手玩一下发现它可以是次大数，比如 $A=\{5\}$，$B=\{3,6\}$。考虑能不能更小。设 $A$ 中所有数均为 $a$ 且 $a<mx2$，次大数为 $mx2$，$d=\gcd(mx,mx2)$，则易得 $mx2 \le mx - d$，于是 $f(A)+f(B) \le a + d < mx2 + d \le mx - d + d = mx$，矛盾。

于是 $A$ 中只可能仅有 $mx$ 或仅有 $mx2$。对于单次查询，只需要知道 $mx$、$mx2$ 和其余数的最大公约数 $g$（若没有其余数，则定义 $g=0$），然后比较 $mx+\gcd(mx2,g)$ 和 $mx2+\gcd(mx,g)$ 即可。对于修改，可能会删去或加上一种元素，所以需要动态维护数列中的最大数、次大数和值域区间 $\gcd$。这里我使用了离散化加值域线段树。时间复杂度 $\mathcal O((n+q)\log (n+q) \log V)$，其中 $V$ 是 $a_i$ 的值域。

注意 corner case：数列中仅有一种数。此时应该把这些数分到两个集合内，所以答案为这个数乘以 $2$。

```cpp
#include<iostream>
#include<algorithm>
#define ls x << 1
#define rs x << 1 | 1
using namespace std;
const int maxn = 3e5 + 5;
struct que{
	int id, v;
}q[maxn];
struct seg{
	int l, r, g, cnt;
}t[maxn << 2];
int n, m, Q, a[maxn], lsh[maxn], cnt[maxn], mx1, mx2, g;
int mp(int x){ return lower_bound(lsh + 1, lsh + m + 1, x) - lsh; }
int gcd(int x, int y){ return y ? gcd(y, x % y) : x; }
void pushup(int x){ t[x].g = gcd(t[ls].g, t[rs].g), t[x].cnt = t[ls].cnt + t[rs].cnt; }
void build(int x, int l, int r){
	t[x].l = l, t[x].r = r;
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(ls, l, mid), build(rs, mid + 1, r);
	pushup(x);
}
void update(int x, int id, int vg, int vc){
	if(t[x].l == t[x].r){
		t[x].g = vg, t[x].cnt = vc;
		return;
	}
	int mid = (t[x].l + t[x].r) >> 1;
	if(id <= mid) update(ls, id, vg, vc);
	else update(rs, id, vg, vc);
	pushup(x);
}
int query(int x, int l, int r){
	if(l <= t[x].l && t[x].r <= r) return t[x].g;
	int mid = (t[x].l + t[x].r) >> 1;
	if(r <= mid) return query(ls, l, r);
	if(l > mid) return query(rs, l, r);
	return gcd(query(ls, l, r), query(rs, l, r));
}
int erfen(int x, int k){
	if(t[x].l == t[x].r) return t[x].l;
	if(t[rs].cnt >= k) return erfen(rs, k);
	return erfen(ls, k - t[rs].cnt);
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; ++i) cin >> a[i], lsh[i] = a[i];
	cin >> Q;
	for(int i = 1; i <= Q; ++i) cin >> q[i].id >> q[i].v, lsh[i + n] = q[i].v;
	sort(lsh + 1, lsh + n + Q + 1);
	m = unique(lsh + 1, lsh + n + Q + 1) - lsh - 1;
	build(1, 1, m);
	for(int i = 1; i <= n; ++i){
		if(!cnt[mp(a[i])]) update(1, mp(a[i]), a[i], 1);
		cnt[mp(a[i])]++;
	}
	for(int i = 0; i <= Q; ++i){
		if(i){
			cnt[mp(a[q[i].id])]--;
			if(!cnt[mp(a[q[i].id])]) update(1, mp(a[q[i].id]), 0, 0);
			if(!cnt[mp(q[i].v)]) update(1, mp(q[i].v), q[i].v, 1);
			cnt[mp(q[i].v)]++;
			a[q[i].id] = q[i].v;
		}
		if(t[1].cnt == 1){
			cout << t[1].g + t[1].g << '\n';
			continue;
		}
		mx1 = erfen(1, 1), mx2 = erfen(1, 2);
		if(mx2 > 1) g = query(1, 1, mx2 - 1);
		else g = 0;
		cout << max(lsh[mx1] + gcd(lsh[mx2], g), lsh[mx2] + gcd(lsh[mx1], g)) << '\n';
	}
	return 0;
}
```
