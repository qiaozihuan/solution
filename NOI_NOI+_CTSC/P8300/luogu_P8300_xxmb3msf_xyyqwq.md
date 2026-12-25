### [P8300 [COCI 2012/2013 #2] INSPEKTOR](https://www.luogu.com.cn/problem/P8300)
### Solution
注意到是李超线段树的加强版，有了修改和区间查询。一开始胡了个 KTT，但是好像不怎么好做。所以考虑块块。$\\$
对于块内，考虑对直线 $y = kx + b$ 建立上凸壳，这样用斜率为 $-T$ 的直线去切这个凸包就是最优解。于是对于单点修改重构凸包，对于查询直接在凸包上二分即可。重构凸包归并可以线性。令块长为 $B$。则复杂度 $\mathcal O(mB +\frac{n}{B} \log B)$。取 $B = \sqrt {n \log n}$，则有复杂度 $\mathcal O(m \sqrt {n \log n})$。$\\$
这个做法还可以加强，可以做到区间直线平移。这样也是直接散块重构就好。这个东西似乎叫分块凸包？
```cpp
#define L(x) (x - 1) * B + 1
#define R(x) x * B
#define pos(x) (x + B - 1) / B

struct Ln {
	LL k, b;
	Ln () {}
	Ln (LL _k, LL _b) { k = _k, b = _b; }
	bool operator < (const Ln& t) const {
		if (k != t.k) return k < t.k;
		return b > t.b;
	}
} w[N]; bool st[N];

struct BL {
	Ln q[M];
	int hh, tt;
	multiset<Ln> S; 
	void ins(Ln x) { S.insert(x); }
	void del(Ln x) { S.erase(S.find(x)); }
	double slope(Ln x, Ln y) {
		return (y.b - x.b) * 1.0 / (y.k - x.k);
	}
	void rebuild() {
		hh = 1, tt = 0; 
		for (Ln it : S) {
			while (hh < tt && slope(q[tt - 1], q[tt]) < slope(q[tt], it)) tt -- ;
			q[ ++ tt] = it;
		}
	}
	LL qry(int K) {
		int l = hh, r = tt;
		while (l < r) {
			int mid = (l + r) >> 1;
			if (slope(q[mid], q[mid + 1]) <= -K) r = mid;
			else l = mid + 1;
		} return q[l].k * K + q[l].b;
	}
} b[M];
int main() {
	scanf("%d%d", &n, &m); B = sqrt(n);
	while (m -- ) {
		int op, x, y, z, p;
		scanf("%d", &op);
		if (op == 1) {
			scanf("%d%d%d%d", &p, &x, &y, &z);
			if (st[x]) b[pos(x)].del(w[x]);
			w[x] = Ln(y, z - (LL)y * p); b[pos(x)].ins(w[x]);
			b[pos(x)].rebuild(); st[x] = 1;
		} else {
			scanf("%d%d%d", &p, &x, &y);
			if (x > y) swap(x, y);
			int bl = pos(x), br = pos(y);
			if (bl != br) {
				LL res = -1e18; bool flg = 0;
				for (int i = x; i <= R(bl); i ++ )
					if (st[i]) res = max(res, w[i].k * p + w[i].b), flg = 1;
				for (int i = L(br); i <= y; i ++ )
					if (st[i]) res = max(res, w[i].k * p + w[i].b), flg = 1;
				for (int i = bl + 1; i <= br - 1; i ++ )
					if (b[i].S.size()) res = max(res, b[i].qry(p)), flg = 1;
				if (!flg) puts("nema"); else printf("%lld\n", res);
			} else {
				LL res = -1e18; bool flg = 0;
				for (int i = x; i <= y; i ++ )
					if (st[i]) res = max(res, w[i].k * p + w[i].b), flg = 1;
				if (!flg) puts("nema"); else printf("%lld\n", res);
			}
		}
	} return 0;
}
