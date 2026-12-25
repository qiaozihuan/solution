直观上显然对于一个区间 $[l,r]$，若有合法的 $L$，则其取值范围一定是一个区间，而又有区间越长，显然关于 $L$ 的限制越严格，因此我们只要有办法快速求出一个区间的 $L$ 对应的取值范围，就能用二分或双指针的办法求出答案。

考察连续的三个数 $x,y,z$，则有：

- 若 $x\leq y\leq z$ 或 $x\geq y\geq z$，则显然不论 $L$ 取何值，都存在一种构造使得这三个数满足题目要求。

- 若 $x\leq y\geq z$，则若 $L<y$，那么也一定存在一个构造，考虑 $L\geq y$ 的情况，分类讨论：

  - $x$ 或 $y$ 沿 $L$ 翻转：则有 $2L-x<y$ 或 $2L-y>x$，得到限制 $2L\neq x+y$。注意到由于取值是实数区间，因此扣掉若干个单点并不影响是否有值，不需要考虑这条限制。
  - 若 $y$ 沿 $L$ 翻转，则应满足 $2L-y < z$，那么有 $2L<y+z$。
  - 若 $x$ 翻转且 $y$ 不翻转，则有 $2L-x<y$，即 $2L<x+y$。

  那么综上有 $2L<\max (x+y,y+z)$。

- 对于 $x\geq y\leq z$ 的讨论是对称的，不做赘述。

我们用数据结构维护区间最值，注意到由于必须同时包含 $x,y,z$ 三个数才会带来对应的约束，一种解决办法是把限制挂在 $y$ 的下标上，查询时查询 $[l+1,r-1]$。

注意到实际上可能出现 $x=y=z$ 的情况，不过如果区间内某个值重复出现了超过三次，那么一定不合法，因此提前用双指针判掉某个值出现超过三次的区间即可。

综合时间复杂度 $\mathcal{O}(n\log n)$，可以运用 baka's trick 做到线性。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5 + 7, W = 21;
using i64 = long long;
const i64 inf = 0x3f3f3f3f3f3f3f3f;

int n, R[N], R2[N];
i64 a[N], mn[W][N], mx[W][N];
map<i64, int> mp;

void init () {
	for (int o = 1; o < W; o ++) {
		for (int i = 1; i + (1 << o) - 1 <= n; i ++) {
			mn[o][i] = min (mn[o - 1][i], mn[o - 1][i + (1 << (o - 1))]),
			mx[o][i] = max (mx[o - 1][i], mx[o - 1][i + (1 << (o - 1))]);
		}
	}
}

bool check (int x) {
	return ((a[x - 1] >= a[x] and a[x] <= a[x + 1]) or (a[x - 1] <= a[x] and a[x] >= a[x + 1]));
}

bool check (int l, int r) {
	l ++;
	r --;
	int k = __lg (r - l + 1);
	if (l > r) return 1;
	i64 vL = max (mx[k][l], mx[k][r - (1 << k) + 1]);
	i64 vR = min (mn[k][l], mn[k][r - (1 << k) + 1]);
	return vL < vR;
}

int main () {
	cin >> n;
	for (int i = 1; i <= n; i ++)
		cin >> a[i];
	
	for (int i = 1, r = 0, cnt = 0; i <= n; i ++) {
		for (; r < n and ! cnt; ) {
			r ++;
			mp[a[r]] ++;
			if (mp[a[r]] == 3) cnt ++;
		}
				
		if (cnt) {
			mp[a[r]] --;
			assert (mp[a[r]] == 2);
			cnt --;
			r --;
		}

		
		assert (! cnt);
		R2[i] = r;
		mp[a[i]] --;
		assert (R2[i] <= n);
	}
	
	for (int i = 1; i + 2 <= n; i ++) {
		if (check (i + 1)) {
			if (a[i] >= a[i + 1] and a[i + 1] <= a[i + 2]) mn[0][i + 1] = max (a[i] + a[i + 1], a[i + 1] + a[i + 2]);
			else mx[0][i + 1] = min (a[i] + a[i + 1], a[i + 1] + a[i + 2]);
		}
	}
	
	for (int i = 1; i <= n; i ++) {
		if (! mn[0][i]) mn[0][i] = inf;
		if (! mx[0][i]) mx[0][i] = -inf;
	}
	
	init ();
	
	for (int i = 1; i <= n; i ++) {
		i64 vL = -inf, vR = inf;
		R[i] = min (i + 1, n);
		int l = min (i + 2, R2[i]), r = R2[i], pos = i + 1;
		while (l <= r) {
			int mid = (l + r) >> 1;
			if (check (i, mid)) pos = mid, l = mid + 1;
			else r = mid - 1;
		}
		
		R[i] = pos;
	}
	
	i64 ans = 0;
	for (int i = 1; i <= n; i ++) ans = ans + (R[i] - i);
	cout << ans << "\n";
}
```
