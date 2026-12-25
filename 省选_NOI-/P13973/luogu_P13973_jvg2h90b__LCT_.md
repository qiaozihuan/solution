其实这个题的难点在于意识到这个东西复杂度是对的吧。

首先根据经典 Trick，容易想到枚举 $a_i$ 作为 $\min$。至于它作为最小值的极大区间，可以单调栈，也可以 RMQ+二分，不是瓶颈，求法不重要。

接着，我们考虑枚举 $\left\lfloor\frac{\max a_i}{\min a_i}\right\rfloor$ 的值。我们枚举了这个值（设为 $x$）之后，区间的最大值就必须在 $[xa_i,(x+1)a_i-1]$ 区间之内。直接保留限制不好做，考虑差分，变成只有上界限制的形式。也就是最大值小于 $(x+1)a_i-1$ 的合法区间数量减去最大值小于 $xa_i-1$ 的合法区间数量。

所以现在问题转化为：

> 给定 $a_i$，求出同时满足 $a_i$ 为 $[l, r]$ 的最小值，以及 $[l, r]$ 的最大值小于 $v$ 的 $[l, r]$ 对数。

最大值小于 $v$ 的 $[l, r]$ 对数是好求的，是一个区间的形式，可以直接使用二分和 RMQ 来求出来。接着，这个区间和 $a_i$ 为最小值的区间有一个交，满足 $l, r$ 都在这个交里面就可以了，个数是容易统计的。

于是我们得到了一个看似暴力的做法。假如这里 $a_i$ 可以是任意的，那么很容易卡掉，我们造一堆 $1$ 加上一个 $3\times 10^5$ 时间复杂度就变为 $O(nV)$ 的了。但是这里保证 $a_i$ 互不相同！

那么最坏情况就是 $a=\{1, 2, 3, \ldots, V\}$，经典结论告诉我们这样的数组上暴力做是需要 $V\ln V$ 次判定的。于是加上二分的代价，时间复杂度 $O(V\ln V\log n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for(int i = (l); i <= (r); i ++ )
#define per(i, l, r) for(int i = (l); i >= (r); i -- )
#define frein(s) freopen(s, "r", stdin) 
#define freout(s) freopen(s, "w", stdout) 
#define endl '\n'
using namespace std;

int maxi(int x, int y) { return max(x, y); }
int mini(int x, int y) { return min(x, y); }

const int N = 3e5 + 5;
int n, a[N];
long long ans;

template<int (*f)(int, int)> 
struct ST_table {
	int st[N][22];
	void init(int a[]) {
		rep(i, 1, n) st[i][0] = a[i];
		rep(i, 1, __lg(n)) rep(j, 1, n - (1 << i) + 1)
			st[j][i] = f(st[j][i - 1], st[j + (1 << (i - 1))][i - 1]);
	}
	int query(int l, int r) {
		int k = __lg(r - l + 1);
		return f(st[l][k], st[r - (1 << k) + 1][k]);
	}
};

ST_table<maxi> mx;
ST_table<mini> mi;

long long get(int up, int x, int L, int R) {
	if(up < a[x]) return 0; 
	int LL = x, RR = x, l = 1, r = x - 1, mid;
	while(l <= r) {
		mid = l + r >> 1;
		if(mx.query(mid, x) <= up) LL = mid, r = mid - 1;
		else l = mid + 1;
	}
	l = x + 1, r = n;
	while(l <= r) {
		mid = l + r >> 1;
		if(mx.query(x, mid) <= up) RR = mid, l = mid + 1;
		else r = mid - 1;
	}
	return 1LL * (min(RR, R - 1) - x + 1) * (x - max(LL, L + 1) + 1);
}

signed main() {
//	frein("ratiosum.in"), freout("ratiosum.out");
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	rep(i, 1, n) cin >> a[i];
	mx.init(a);
	mi.init(a);
	rep(i, 1, n) {
		int L = 0, R = n + 1;
		int l = 1, r = i - 1, mid;
		while(l <= r) {
			mid = l + r >> 1;
			if(mi.query(mid, i) < a[i]) L = mid, l = mid + 1;
			else r = mid - 1;
		}
		l = i + 1, r = n;
		while(l <= r) {
			mid = l + r >> 1;
			if(mi.query(i, mid) < a[i]) R = mid, r = mid - 1;
			else l = mid + 1;
		}
		rep(j, 1, mx.query(1, n) / a[i])
			ans += 1LL * j * (get(a[i] * (j + 1) - 1, i, L, R) - get(a[i] * j - 1, i, L, R));
	}
	cout << ans << endl;
	return 0;
}
```
