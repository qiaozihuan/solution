并未使用线段树等高级数据结构。

考虑我显然开始是 Alice 尽量向左跳，Bob 尽量向右跳。然后你只需要对每个询问 $(a, b)$ 求出最远能跳到的 $(x, y)$。

考虑我的 $(x, y)$ 长成什么样。

如果记 $l_i$ 表示 $i$ 的出边中，编号最小的（没有就是 $l_i=i$），$r_i$ 表示最大的。

然后 $(x, y)$ 必定满足
- $\min_{x\le i < y}l_i\ge i$。
- $\max_{x<y\le i} r_i\le i$。

然后我们断言，对于 $x\le a<b\le y$ 的最紧的 $(x, y)$，就是我们要求的。

关于【最紧】的定义，可以认为是长度最小，也可以认为左端点最大右端点最小。

就是说你 $x$ 的最大值和 $y$ 的最小值是可以同时取到的。

因为如果你钦定了终态，那没有其它满足上面两条限制的区间会和她产生交而没有包含关系。

要不然就不叫终态了，就可以再跳了。（这部分比较感性？）

---

然后考虑怎么求答案。你只需要分别求出，最大的 $x$ 使得存在一个 $y$ 满足条件，和最小的 $y$ 满足存在一个 $x$ 满足条件，就是答案。

然后你记 $u_i$ 表示最大的 $j\ge i$，使得 $l_j<i$；$v_i$ 对称。这个东西可以 ST 表二分求。

然后你的限制就是
- $b\le y\le u_x$。
- $v_y\le x\le a$。

然后你对于 $x$，求出最小的候选 $b=B_x$，满足存在一个 $y\in [b, u_x]$，使得 $v_y\le x$。这个东西也可以 ST 表二分求。

对于 $y$ 同理。

求答案的时候，可以二分出来最大的 $x$ 使得 $B_x\ge b$。求 $y$ 同理。这个也可以 ST 表。

时间复杂度 $O((n+q)\log n)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define filename "acrobats" 

#define inf 0x3f3f3f3f
#define Linf 0x3f3f3f3f3f3f3f3f
#define pii pair<int, int> 
#define all(v) v.begin(), v.end()
#define upw(i, a, b) for(int i = (a); i <= (b); ++i)
#define dnw(i, a, b) for(int i = (a); i >= (b); --i)

template<class T> bool vmax(T &a, T b) { return b > a ? a = b, true : false; }
template<class T> bool vmin(T &a, T b) { return b < a ? a = b, true : false; }
template<class T> void clear(T &x) { T().swap(x); }

const int N = 2e5 + 5;

int n, m, x[N], y[N];

struct STmin {
	int f[20][N];
	void init(int *a) {
		upw(i, 0, n + 1) f[0][i] = a[i];
		upw(k, 1, 19) upw(i, 0, n + 1 - (1 << k) + 1) f[k][i] = min(f[k - 1][i], f[k - 1][i + (1 << (k - 1))]);
	}
	int qmin(int l, int r) {
		int k = __lg(r - l + 1);
		return min(f[k][l], f[k][r - (1 << k) + 1]);
	}
} sx;

struct STmax {
	int f[20][N];
	void init(int *a) {
		upw(i, 0, n + 1) f[0][i] = a[i];
		upw(k, 1, 19) upw(i, 0, n + 1 - (1 << k) + 1) f[k][i] = max(f[k - 1][i], f[k - 1][i + (1 << (k - 1))]);
	}
	int qmax(int l, int r) {
		int k = __lg(r - l + 1);
		return max(f[k][l], f[k][r - (1 << k) + 1]);
	}
} sy;

int c[N], d[N];

STmin sd;
STmax sc;
int L[N], R[N];

STmin sL;
STmax sR;

void WaterM() {
	cin >> n >> m;
	upw(i, 1, n) x[i] = y[i] = i;
	upw(i, 1, m) {
		int u, v; scanf("%d%d", &u, &v);
		vmin(x[u], v), vmax(y[u], v);
	}
	
	// upw(i, 1, n) cerr << x[i] << ' ' << y[i] << '\n'; cerr << '\n';
	
	sx.init(x), sy.init(y);
	upw(i, 1, n) {
		int L = i, R = n + 1;
		while(L < R) {
			int mid = L + R >> 1;
			if(sx.qmin(i, mid) < i) R = mid;
			else L = mid + 1;
		}
		c[i] = L;
	}
	upw(i, 1, n) {
		int L = 0, R = i;
		while(L < R) {
			int mid = L + R + 1 >> 1;
			if(sy.qmax(mid, i) > i) L = mid;
			else R = mid - 1;
		}
		d[i] = L;
	}
	// upw(i, 1, n) cerr << i << ": " << c[i] << ' ' << d[i] << '\n'; cerr << '\n';
	// upw(i, 1, 2000) cerr << i << ": " << c[i] << ' ' << d[i] << '\n'; cerr << '\n';
	
	sc.init(c), sd.init(d);
	
	upw(l, 1, n) {
		int L = l, R = c[l];
		while(L < R) {
			int mid = L + R + 1 >> 1;
			if(sd.qmin(mid, c[l]) <= l) L = mid;
			else R = mid - 1;
		}
		::R[l] = L;
	}
	upw(r, 1, n) {
		int L = d[r], R = r;
		while(L < R) {
			int mid = L + R >> 1;
			if(sc.qmax(d[r], mid) >= r) R = mid;
			else L = mid + 1;
		}
		::L[r] = L;
	}
	
	// upw(i, 1, n) {
		// cerr << i << ": " << L[i] << ' ' << R[i] << '\n';
	// } cerr << '\n';
	// upw(i, 1, 2000) {
		// cerr << i << ": " << L[i] << ' ' << R[i] << '\n';
	// } cerr << '\n';
	
	sL.init(L), sR.init(R);
	int q; cin >> q;
	upw(round, 1, q) {
		int l0, r0; scanf("%d%d", &l0, &r0);
		int l = -1, r = -1;
		{
			int L = 1, R = l0;
			while(L < R) {
				int mid = L + R + 1 >> 1;
				if(sR.qmax(mid, l0) >= r0) L = mid;
				else R = mid - 1;
			}
			l = L;
		}
		{
			int L = r0, R = n;
			while(L < R) {
				int mid = L + R >> 1;
				if(sL.qmin(r0, mid) <= l0) R = mid;
				else L = mid + 1;
			}
			r = L;
		}
		int l1, r1; scanf("%d%d", &l1, &r1);
		// upw(i, 1, l0) {
			// cerr << i << ": " << R[i] << '\n';
		// }
		// cerr << l << ' ' << r << '\n';
		puts(l <= l1 && r1 <= r ? "YES" : "NO");
	}
}

signed main() {
	// freopen(filename".in", "r", stdin), freopen(filename".out", "w", stdout);
	signed _ = 1;
	// scanf("%d", &_);
	upw(round, 1, _) WaterM();
	return 0;
}
```
:::
